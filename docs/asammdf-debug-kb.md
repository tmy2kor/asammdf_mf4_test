# asammdf debug knowledge base

A single-file reference for diagnosing "missing signals" problems when reading MDF / MF4 files with [`asammdf`](https://github.com/danielhrisca/asammdf). Distilled from a deep read of this repository's source.

> **Companion material**: the same content, split for progressive disclosure and auto-loaded in Cursor, lives under `.cursor/skills/asammdf-debug/`:
>
> - `SKILL.md` — entry point with the 5-fact mental model and triage checklist
> - `reference.md` — full architecture & read pipeline
> - `playbook.md` — A/B/C/D failure-mode catalog with worked examples
> - `format.md` — MDF4 binary layout, flags, block IDs, sizes
>
> This file duplicates that content in one place for easy browsing, printing, or importing into other tooling. No existing project files are modified.

---

## Table of contents

1. [Mental model](#1-mental-model-5-facts-to-memorize)
2. [Full read pipeline](#2-full-read-pipeline)
3. [Name resolution rules (`ChannelsDB`)](#3-name-resolution-rules-channelsdb)
4. [Kwargs and global options](#4-kwargs-and-global-options)
5. [Loader filter (`channels=…`)](#5-loader-filter-channels)
6. [Finalization and sorting](#6-finalization-and-sorting)
7. [Invalidation bits](#7-invalidation-bits)
8. [VLSD channels](#8-vlsd-channels-strings-and-byte-arrays)
9. [Bus logging (CAN / LIN)](#9-bus-logging-can--lin)
10. [Compositions and arrays](#10-compositions-and-arrays)
11. [Masters and virtual groups](#11-masters-and-virtual-groups)
12. [Failure-mode catalog](#12-failure-mode-catalog)
13. [Worked examples](#13-worked-examples)
14. [Diagnostic cheat-sheet](#14-diagnostic-cheat-sheet)
15. [Binary format reference](#15-binary-format-reference)
16. [Code anchors](#16-code-anchors)

---

## 1. Mental model (5 facts to memorize)

1. **`MDF` is a facade.** Everything happens in `self._mdf` which is `MDF2` / `MDF3` / `MDF4`. `get_can_signal`, `get_lin_signal`, `extract_bus_logging` are MDF4-only.
2. **Name resolution** goes through `ChannelsDB` (populated during `_read_channels`) → `_validate_channel_selection` (in `mdf_common.py`). It raises either `channel not found` or `multiple occurrences`. `use_display_names`, `remove_source_from_channel_names`, `raise_on_multiple_occurrences` change this step.
3. **Data path** is `.get → _get_scalar | _get_structure | _get_array → _load_data → cutils`. `_load_data` walks `DataBlockInfo` (DT/DV/DI/DZ, DL/HL, LD), decompresses DZ, yields `Fragment`s.
4. **Invalidation bits are destructive by default.** In `_get_scalar`, `vals = vals[~invalidation_array]` — a signal whose invalidation bit is always 1 comes back with **zero samples and no error**. Escape: `ignore_invalidation_bits=True`.
5. **Bus signals (CAN/LIN) are not in `channels_db`** unless a DBC/ARXML is attached to the `CAN_DataFrame` channel's `##AT`. Without an attachment, only `CAN_DataFrame.*` raw channels exist until `extract_bus_logging(...)` or `get_can_signal(name, database=…)` is called.

---

## 2. Full read pipeline

```
┌───────────────────────────────────────────────────────────────┐
│ User code:  mdf = MDF(path); sig = mdf.get("X")               │
├───────────────────────────────────────────────────────────────┤
│ MDF facade             src/asammdf/mdf.py                     │
│  - picks MDF2 / MDF3 / MDF4 from ID block                     │
│  - owns public API; delegates to self._mdf                    │
├───────────────────────────────────────────────────────────────┤
│ Version engine         mdf_v4.MDF4 / mdf_v3.MDF3 / mdf_v2.MDF2│
│  - parses blocks, builds groups[], channels_db, virtual_groups│
│  - get, filter, select, iter_channels, save                   │
├───────────────────────────────────────────────────────────────┤
│ Block layer            v4_blocks.py / v2_v3_blocks.py         │
│  - DG, CG, CN, CC, CA, DL, HL, DT, DV, DI, DZ, LD, AT, SI, …  │
│  - handle_incomplete_block on truncation                      │
├───────────────────────────────────────────────────────────────┤
│ C fast path            cutils.c / cutils.pyi                  │
│  - sort_data_block, get_channel_raw_bytes,                    │
│    get_invalidation_bits_array, extract (VLSD)                │
└───────────────────────────────────────────────────────────────┘
```

### `MDF4._read` (simplified)

```
_read(stream):
  file_limit = end of stream
  identification = FileIdentificationBlock()
  version = identification.version_str
  if version >= "4.10":
    flags = _check_finalised()    # logs each FLAG_UNFIN_* message
    if flags: _finalize(stream)   # repairs ONLY last DT/DL — not cycle counters/VLSD
  header = HeaderBlock(0x40)
  walk file history / attachments / events
  dg_addr = header.first_dg_addr
  while dg_addr:
    dg = DataGroup(dg_addr)
    cg_addr = dg.first_cg_addr
    while cg_addr:
      cg = ChannelGroup(cg_addr)
      group = Group(cg, dg)
      _read_channels(group, cn_addr=cg.first_ch_addr)
      group.data_blocks_info_generator = _get_data_blocks_info(dg.data_block_addr)
      groups.append(group)
      cg_addr = cg.next_cg_addr
    dg_addr = dg.next_dg_addr
  build virtual_groups (linked CGs with same master)
  _sort() any unsorted DG                 # demux by record_id into tempfile
  if process_bus_logging: _process_bus_logging()
```

### `.get(name)` decision tree

```
MDF.get(...) → MDF4.get(...)
  gp_nr, ch_nr = _validate_channel_selection(name, group, index, source=...)
  channel   = groups[gp_nr].channels[ch_nr]
  deps      = groups[gp_nr].channel_dependencies[ch_nr]
  if deps and isinstance(deps[0], ChannelArrayBlock):   _get_array(...)
  elif deps:                                            _get_structure(...)
  else:                                                 _get_scalar(...)
  if not raw and channel.conversion: vals = channel.conversion.convert(vals)
  return Signal(...)
```

---

## 3. Name resolution rules (`ChannelsDB`)

Populated in `_read_channels`. For every `CN`:

1. Primary entry under its **canonical name**.
2. If source info is present **and** `remove_source_from_channel_names=False` (default): an alias under `Name\Source`.
3. If `use_display_names=True` (default): every `<display>` name inside the CN's comment XML is also registered (via `extract_display_names`).
4. For bus-logged frames after `_process_bus_logging`, four aliases per extracted signal:
   - `MessageName.SignalName`
   - `CAN<bus>.MessageName.SignalName`
   - `CAN_DataFrame_<MsgIdDec>.SignalName`
   - `CAN<bus>.CAN_DataFrame_<MsgIdDec>.SignalName`
   (`LIN.*` and `LIN_Frame_*` for LIN.)
5. For compositions/arrays with `_add_array_components=True`, leaf children are registered as `Parent.Child`.

Lookup via `_validate_channel_selection`:

```
if name not in channels_db:                      raise MdfException("channel X not found")
occurrences = channels_db[name]
if group is not None:  filter by group
if index is not None:  filter by index
if source_name/source_path/acq_name:             _filter_occurrences(...)
if not occurrences:                              raise MdfException("... not found after filtering")
if len(occurrences) > 1 and _raise_on_multiple_occurrences:
                                                 raise MdfException("multiple occurrences ...")
return occurrences[0]
```

---

## 4. Kwargs and global options

Everything passable to `MDF(...)` or via `mdf.configure(...)` that changes what you see:

| Kwarg | Default | Effect on "signal missing" |
|---|---|---|
| `channels` (alias `load_filter`) | `None` | **Parse-time** filter — anything not listed is absent from `groups`, `channels_db`, `iter_channels` |
| `use_display_names` | `True` | Off → XML `<display>` aliases are not in `channels_db` |
| `remove_source_from_channel_names` | `False` | On → strips `\Source` aliases |
| `raise_on_multiple_occurrences` | `True` | Off → first match wins silently |
| `raise_on_incomplete_blocks` | `False` | On → loud errors instead of silent skips |
| `process_bus_logging` | `True` | Off → no CAN/LIN decoding, `bus_logging_map` stays empty |
| `ignore_invalidation_bits` | `False` | On → never apply invalidation filtering in `get` |
| `password` | `None` | Needed for encrypted DBC attachments |
| `read_fragment_size` | `0` (auto) | Tiny value → record splits; huge value → high RAM but faster |
| `integer_interpolation` | `0` | Affects `.resample()`, `.interp()` |
| `float_interpolation` | `1` | Same |
| `single_bit_uint_as_bool` | `False` | On → 1-bit channels come back as `bool` |
| `copy_on_get` | `True` | Safety toggle for returned arrays |
| `temporary_folder` | `None` | Where `_sort` and compressed-input tempfiles live |

---

## 5. Loader filter (`channels=…`)

When the user writes:

```python
mdf = MDF("file.mf4", channels=["EngineSpeed"])
```

the call stores a regex/whitelist used during `_read_channels`. Any CN whose name doesn't match is **not instantiated as a Channel object**: it doesn't appear in `groups[i].channels`, doesn't enter `channels_db`, and `iter_channels()` will never yield it.

Fingerprint: `print(len(mdf.channels_db))` returns a tiny number even though the file is large; subsequent `get()` calls for other signals raise `not found`.

Fix: load without the filter; or load everything and use `filter(...)` afterwards.

---

## 6. Finalization and sorting

### Unfinalised flags (`ID.unfinalized_standard_flags`)

```
FLAG_UNFIN_UPDATE_CG_COUNTER       0x01  cycle counters stale
FLAG_UNFIN_UPDATE_SR_COUNTER       0x02  SR counters stale
FLAG_UNFIN_UPDATE_LAST_DT_LENGTH   0x04  last DT length missing
FLAG_UNFIN_UPDATE_LAST_RD_LENGTH   0x08
FLAG_UNFIN_UPDATE_LAST_DL          0x10  last DL links missing
FLAG_UNFIN_UPDATE_VLSD_BYTES       0x20  VLSD CG sizes stale
FLAG_UNFIN_UPDATE_VLSD_OFFSETS     0x40  VLSD offset values stale
```

`_check_finalised` only **logs** these:

```
INFO  Unfinalised file <path>: Update of cycle counters for CG/CA blocks required
```

`_finalize(stream)`:

- **Repairs** `0x10` (last DL links, by scanning subsequent DZ/DT/DV/DI blocks) and `0x04` (last DT length from next block's offset).
- **Does NOT repair** `0x01`, `0x02`, `0x08`, `0x20`, `0x40`. They are simply cleared from the ID block header.

Consequence: if a recording was cut off mid-write (`FLAG_UNFIN_UPDATE_CG_COUNTER`), `cycles_nr` can remain 0 → `_load_data` computes `max_size = 0` → empty fragment, empty signal, no error. Only the logger tool that produced the file can truly finalize it.

### Unsorted DGs (`_sort`)

A DG is "unsorted" if a single `##DT` chain multiplexes records from multiple CGs (identified by `record_id`). `_sort`:

1. Groups such DGs by shared `data_block_addr`.
2. Demultiplexes records into separate per-CG streams in `self._tempfile`.
3. Recompresses (`cutils.sort_data_block`) if `compress=True`.
4. Rewrites `DataBlockInfo` for each group to point into the tempfile.

If `_sort` fails (disk full, memory, corrupt record IDs), the tempfile ends up incomplete. Subsequent reads yield garbage or `Fragment(b"", 0, 0, None)` — silent empty signal.

---

## 7. Invalidation bits

Each `CN` has `pos_invalidation_bit` and `flags`. `CG` has `invalidation_bytes_nr`. Invalidation bytes follow sample bytes in each record, or live in `##DI` for column storage.

Relevant code in `_get_scalar`:

```python
channel_invalidation_present = (not self._ignore_invalidation_bits) and channel.flags & (
    FLAG_CN_ALL_INVALID | FLAG_CN_INVALIDATION_PRESENT
)   # flags & 0x03

if channel_invalidation_present:
    invalidation_array = get_invalidation_bits(group_index, pos_invalidation_bit, fragment, one_piece)
    if invalidation_array is None:
        invalidation_bits = None            # all zero → all valid
    elif not ignore_invalidation_bits:
        vals       = vals[~invalidation_array]
        timestamps = timestamps[~invalidation_array]
        invalidation_bits = None            # dropped, not returned
    else:
        invalidation_bits = invalidation_array   # kept on the Signal
```

**Key consequence**: a producer that forgets to clear the invalidation bit ships a file where every sample is marked invalid — `get()` returns `samples.shape == (0,)` with no warning.

Fix:

```python
sig = mdf.get(name, ignore_invalidation_bits=True)
# sig.samples is now full; sig.invalidation_bits carries the flags for later filtering
```

---

## 8. VLSD channels (strings and byte arrays)

A `CHANNEL_TYPE_VLSD` channel's record stores **offsets into a signal data block** (`##SD`, a `##DL` of SDs, or a `##DZ` of SD).

Flow in `_get_scalar` after reading offsets:

```python
signal_data = _load_signal_data(group=grp, index=ch_nr, offsets=(vals[0], vals[-1]))
vals        = cutils.extract(signal_data, is_byte_array, vals - vals[0])
```

- `(n, max_len)` uint8 array for byte arrays, MIME, BYTEARRAY types.
- `(n,) S<max_len>` string array for `DATA_TYPE_STRING_*`, with encoding derived from data_type.
- If `signal_data == b""` but offsets imply non-empty → `MdfException("Wrong signal data block reference 0x… for VLSD channel …")`.
- `FLAG_UNFIN_UPDATE_VLSD_OFFSETS` / `_BYTES` will produce garbage or truncated strings — `_finalize` cannot repair these.

---

## 9. Bus logging (CAN / LIN)

### Lifecycle

```
MDF.__init__
  └─ MDF4.__init__ kwargs include process_bus_logging=True
     └─ MDF4._read
        └─ _process_bus_logging (last step of _read)
           for each CG with FLAG_CG_BUS_EVENT:
             if source.bus_type in (CAN, OTHER) and "CAN_DataFrame" in channels:
               _process_can_logging(i, group)
             if source.bus_type in (LIN, OTHER) and "LIN_Frame" in channels:
               _process_lin_logging(i, group)
```

### `_process_can_logging` sub-paths

1. **`FLAG_CG_PLAIN_BUS_EVENT` set**: group is already pre-decoded (one CG per message). Only builds `bus_logging_map[bus][msg_id] = group_index`.
2. **No `PLAIN_BUS_EVENT` flag, no attached DBC**: builds `bus_logging_map` by reading `CAN_DataFrame.BusChannel` + `.ID`. Decoded signals are **not** appended; `channels_db` gets no new names.
3. **DBC attached via `CN.attachment`**: extract DBC (handles encryption via `extract_encryption_information` + password), `canmatrix.load_can_database`, per-fragment loop:
   - Read `BusChannel`, `ID`, `DataBytes`.
   - Group by `(bus, msg_id)`.
   - `bus_logging_utils.extract_mux(payload, frame, msg_id, bus, t)` → decoded signals per multiplex/frame.
   - `self.append(sigs)` creates a new CG per `(bus, message)`.
   - Register the four aliases (see §3) in `channels_db`.

### `get_can_signal(name, database=…)` name forms

```
CAN<id>.<MessageName>.<SignalName>                 exact bus + message
CAN<id>.CAN_DataFrame_<MsgIdDec>.<SignalName>      exact bus + raw msg id
<MessageName>.<SignalName>                         first bus match
CAN_DataFrame_<MsgIdDec>.<SignalName>              first bus match by id
<SignalName>                                       scan all frames; first match wins
```

Failure messages:

- `Could not find signal X in <db>` — DBC doesn't contain it.
- `Signal "X" not found in message "M" of "<db>"` — DBC structure mismatch.
- `Message "M" (ID=0x…) not found in the measurement` — `bus_logging_map` has no entry (recording never observed that ID, or log was truncated before it, or unsorted DG couldn't be sorted).
- `No logging from "X" was found in the measurement` — message seen but `extract_mux` produced zero samples (all invalid, or mux never toggled).

---

## 10. Compositions and arrays

### Composition (struct)

A `CN` with `component_addr → ##CN` chain. Children become `group.channel_dependencies[ch_nr] = [(dg_nr, ch_nr), ...]`. With `_add_array_components=True` (default in 8.x most paths), children are also in `groups[i].channels` and `channels_db` as `Parent.Child`.

Without that, only the parent name exists; `get("Parent")` returns a `np.recarray` with dtype fields named after children:

```python
rec = mdf.get("CAN_DataFrame")
rec.samples.dtype.names   # ('BusChannel', 'ID', 'DataBytes', ...)
ids = rec.samples["ID"]
```

### Array (`##CA`)

A `CN` with `component_addr → ##CA` chain. `group.channel_dependencies[ch_nr] = [ChannelArrayBlock, ...]`. Routed through `_get_array`:

- Shape = product of `axis["size"]` for each axis.
- Axis types:
  - `NO_AXIS` / `SCALE_AXIS` — no separate axis data.
  - `FIXED_AXIS` — axis values inline in the CA block.
  - `REF_AXIS` — axis values come from another channel `(dg_nr, ch_nr)`. **If that channel was filtered out, axis falls back to `arange(size)` — silently wrong axis.**
- `inverse_layout` axes → `transpose` applied.
- Structured dtype `[("", f"S{byte_off}"), ("vals", ch_dtype, shape), ("", f"S{trail}")]` is used to lift the array payload out of each record.

Arrays have no per-axis/per-cell name in `channels_db`; `get(parent_name).samples.shape` gives the full array.

---

## 11. Masters and virtual groups

- `masters_db[i]` = channel index of master within `groups[i]`.
- `CHANNEL_TYPE_MASTER` is a real master stored in the record; `CHANNEL_TYPE_VIRTUAL_MASTER` is synthesized as `arange(offset, offset+cycles)` typed by `np.min_scalar_type(cycles_nr)`.
- `virtual_groups[i]` groups CGs that share a master (v4.20+ remote master via `FLAG_CG_REMOTE_MASTER`).
- `get_master(group_index, fragment, ...)` returns timestamps for a given fragment.
- A CG without a master still reads fine, but `to_dataframe(single_time_base=True)` falls back to synthetic 0..N indices → misaligned rows.

---

## 12. Failure-mode catalog

### A. Discovery failures (name not in `channels_db`)

| # | Fingerprint | Cause | Fix |
|---|---|---|---|
| A1 | `channel <name> not found`, no `channels=` arg | Typo; `use_display_names=False`; `remove_source_from_channel_names=True`; composition child not exploded | `mdf.search(...)`; reopen w/ defaults |
| A2 | Same + script passed `channels=[...]` to `MDF()` | Loader filter excluded it | Drop `channels=`; filter after loading |
| A3 | `len(channels_db)` tiny; warnings `exceeds file limit` / `truncated` | `handle_incomplete_block` bailed | `raise_on_incomplete_blocks=True` to diagnose |
| A4 | Only `CAN_DataFrame.*` / `LIN_Frame.*` exist | Raw bus log, no DBC attached | `extract_bus_logging({...})` or `get_can_signal(..., database=…)` |
| A5 | Missing name is a DBC-style display name | `use_display_names=False` | Reopen with default True |
| A6 | `<name> has multiple occurrences` | Ambiguous name | `whereis`; explicit `group=/index=`; or `raise_on_multiple_occurrences=False` |
| A7 | `… only supported in MDF4 files` | Script calls `get_can_signal` on a v3 file | Convert: `mdf.convert("4.11")` |
| A8 | Expected struct field as top-level | Composition child not exploded | Access via parent recarray |

### B. Loading failures (empty/short samples)

| # | Fingerprint | Cause | Fix |
|---|---|---|---|
| B1 | `len(sig) == 0`, no error | Invalidation wipe | `ignore_invalidation_bits=True` |
| B2 | `Wrong signal data block reference … for VLSD channel …` | VLSD SD block missing/bad; often unfinalised | Re-export from logger |
| B3 | Partial samples in a fixed window | `record_offset`/`record_count`, low `read_fragment_size` | Remove offsets; reset fragment size |
| B4 | `cycles_nr == 0` + `Unfinalised ...cycle counters…` | `FLAG_UNFIN_UPDATE_CG_COUNTER` unrepaired | Re-export from logger |
| B5 | `Unfinalised ...last DT block...`; last seconds missing | `_finalize` couldn't extend DT (truncated tail) | Re-export from logger |
| B6 | `Error during CAN logging processing: ...` | DBC decode crashed | Use external DB via `get_can_signal(database=…)` |
| B7 | `address 0x… exceeds file limit 0x…` | Truncated file; subtree dropped | Reopen `raise_on_incomplete_blocks=True` |
| B8 | Huge RAM/time then empty samples | Unsorted DG; `_sort` failed silently | Ensure temp space; `configure(temporary_folder=…)` |
| B9 | `len(samples) != len(timestamps)` | Mixed `ignore_invalidation_bits` + external `get_master` | Use Signal.timestamps |
| B10 | Garbage strings / UnicodeDecodeError | Unfinalised VLSD | Re-export from logger |
| B11 | `dtype=object` where numeric expected | `max_vlsd_sample_size == 0` | Check SD block address |

### C. Conversion mismatches

| # | Symptom | Cause | Fix |
|---|---|---|---|
| C1 | Strings in a numeric channel | `CC_VAL2TEXT`/`RTABX` applied | `raw=True` |
| C2 | Values scaled wrong | Linear/rational/algebraic CC | Inspect `channel.conversion`; use `raw=True` |
| C3 | Boolean → uint8 | `single_bit_uint_as_bool=False` | `configure(single_bit_uint_as_bool=True)` |
| C4 | Motorola byte-swapped | Producer quirk | `raw=True` to verify |
| C5 | Time axis integer 0..N | CG has no master | Use `mdf.header.start_time` |

### D. Post-processing pitfalls

| # | Symptom | Cause | Fix |
|---|---|---|---|
| D1 | NaN-heavy DataFrame | `single_time_base` + bad `raster` | Drop `raster` or match to primary channel |
| D2 | Struct children absent from `iter_channels` | Not registered as Signals | Iterate `groups[i].channels` manually |
| D3 | `filter([(name, -1, -1)])` returns nothing | Same pitfalls as `get(name)` | Use real `(group, index)` |
| D4 | Merge drops a channel | Union across files, misalignment | `align_timestamps=True` |

---

## 13. Worked examples

### 13.1 Unfinalised cycle counters

```
>>> mdf = MDF("drive.mf4")
INFO  Unfinalised file drive.mf4: Update of cycle counters for CG/CA blocks required
>>> mdf.get("VehicleSpeed").samples.shape
(0,)
```

Diagnosis: B4. `_finalize` cleared the flag but `cycles_nr=0`. No clean asammdf fix.

### 13.2 Raw bus log, no DBC

```
>>> mdf = MDF("bus.mf4")
>>> mdf.get("EngineSpeed")
MdfException: channel EngineSpeed not found
>>> mdf.bus_logging_map
{'CAN': {1: {218: 0, 300: 0}}, 'LIN': {}}
>>> mdf.attachments
[]
```

Diagnosis: A4. Fix:

```python
mdf2 = MDF("bus.mf4").extract_bus_logging({"CAN": [("vehicle.dbc", 0)]})
sig = mdf2.get("EngineSpeed")
# or
sig = mdf.get_can_signal("EngineSpeed", database="vehicle.dbc")
```

### 13.3 Multi-occurrence

```
>>> mdf.get("WheelSpeed_FL")
MdfException: WheelSpeed_FL has multiple occurrences: [(2, 5), (7, 3)]
>>> mdf.whereis("WheelSpeed_FL")
{'WheelSpeed_FL': [(2, 5, 'ECU1', 'CAN1', 'Wheels'),
                   (7, 3, 'ECU2', 'CAN3', 'Wheels')]}
>>> sig = mdf.get("WheelSpeed_FL", group=2, index=5)
```

### 13.4 Invalidation wipe

```
>>> mdf.get("StatusByte").samples.shape
(0,)
>>> mdf.groups[g].channels[i].flags & 0x3
3
>>> mdf.get("StatusByte", ignore_invalidation_bits=True).samples.shape
(12045,)
```

### 13.5 Loader filter

```
>>> mdf = MDF("log.mf4", channels=["Speed", "RPM"])
>>> mdf.get("Coolant")
MdfException: channel Coolant not found
>>> mdf = MDF("log.mf4")
>>> mdf.get("Coolant")  # works
```

### 13.6 Composition child

```
>>> mdf.get("CAN_DataFrame.ID")
MdfException: channel CAN_DataFrame.ID not found
>>> rec = mdf.get("CAN_DataFrame")
>>> rec.samples.dtype.names
('BusChannel', 'ID', 'DataBytes', ...)
>>> ids = rec.samples["ID"]
```

### 13.7 Encrypted DBC

```
>>> mdf = MDF("secure.mf4")
ERROR  Error during CAN logging processing: cannot decrypt attachment: no password
>>> mdf = MDF("secure.mf4", password="s3cret!")
>>> mdf2 = mdf.extract_bus_logging({"CAN": [(attachment_dbc, 0)]})
```

---

## 14. Diagnostic cheat-sheet

When you see a failing script + output, ask in this order:

1. **Version**: `print(mdf.version)`.
2. **Version kwargs**: re-read the `MDF(...)` call — any of `channels=`, `use_display_names=`, `remove_source_from_channel_names=`, `raise_on_multiple_occurrences=`, `process_bus_logging=False`?
3. **Unfinalised?** grep stdout for `Unfinalised file`, `Update of`.
4. **Truncated?** grep stdout for `exceeds file limit`, `is truncated`.
5. **Error class**:
   - `channel … not found` → §A
   - `multiple occurrences` → A6
   - `Message … not found in the measurement` → A4
   - `Wrong signal data block reference` → B2
   - no error, empty samples → B1 (invalidation)
6. **Attachments**: `print([(a.name, a.mime) for a in mdf.attachments])`.
7. **Bus map**: `print(mdf.bus_logging_map)`.
8. **Identification flags**: `print(mdf.identification.unfinalized_standard_flags)`.
9. **Target channel metadata**:
   ```python
   ch = mdf.groups[g].channels[i]
   print(ch.channel_type, ch.data_type, ch.bit_count, ch.bit_offset,
         ch.flags, ch.pos_invalidation_bit, ch.attachment)
   ```
10. **`info()` for the CG**: `cycles_nr`, `flags`, `invalidation_bytes_nr`, `samples_byte_nr`.

### Escalation order of fixes (cheapest first)

1. `ignore_invalidation_bits=True` on `get(...)` — B1.
2. `whereis` + explicit `group=`/`index=` — A6.
3. `raw=True` — C1/C2.
4. `extract_bus_logging(...)` or `get_can_signal(..., database=…)` — A4.
5. Remove `channels=` from `MDF()` — A2.
6. Reopen with `use_display_names=True`, `remove_source_from_channel_names=False` — A5.
7. `raise_on_incomplete_blocks=True` — diagnostic only for A3/B7.
8. Ask the user to re-export from the logger — B2/B4/B5/B10.

---

## 15. Binary format reference

### Block IDs

```
##IDBLOCK ##HDBLOCK ##FHBLOCK ##ATBLOCK ##EVBLOCK ##DGBLOCK ##CGBLOCK
##CNBLOCK ##CCBLOCK ##CABLOCK ##SIBLOCK ##TXBLOCK ##MDBLOCK
##DTBLOCK ##DVBLOCK ##DIBLOCK ##SDBLOCK ##DLBLOCK ##HLBLOCK ##LDBLOCK
##DZBLOCK ##SRBLOCK ##GDBLOCK
```

### Channel types

```
CHANNEL_TYPE_VALUE           = 0
CHANNEL_TYPE_VLSD            = 1
CHANNEL_TYPE_MASTER          = 2
CHANNEL_TYPE_VIRTUAL_MASTER  = 3
CHANNEL_TYPE_SYNC            = 4
CHANNEL_TYPE_MLSD            = 5
CHANNEL_TYPE_VIRTUAL         = 6
```

### Data types

```
0  UNSIGNED_INTEL        7  STRING_UTF_8          13 CANOPEN_DATE
1  UNSIGNED_MOTOROLA     8  STRING_UTF_16_LE      14 CANOPEN_TIME
2  SIGNED_INTEL          9  STRING_UTF_16_BE      15 COMPLEX_INTEL
3  SIGNED_MOTOROLA       10 BYTEARRAY             16 COMPLEX_MOTOROLA
4  REAL_INTEL            11 MIME_SAMPLE
5  REAL_MOTOROLA         12 MIME_STREAM
6  STRING_LATIN_1
```

### Conversion types

```
0  NON              4  TABI (interpolated)       8  RTABX (range → text)
1  LIN              5  TAB  (lookup)             9  TTAB  (text → value)
2  RAT              6  RTAB (range)              10 TRANS (text → text)
3  ALG (formula)    7  TABX (value → text)       11 BITFIELD
```

### Flags

```
# CN
FLAG_CN_ALL_INVALID             0x001
FLAG_CN_INVALIDATION_PRESENT    0x002
FLAG_CN_PRECISION               0x004
FLAG_CN_VAL_RANGE_OK            0x008
FLAG_CN_LIMIT_RANGE_OK          0x010
FLAG_CN_DISCRETE                0x040
FLAG_CN_CALIBRATION             0x080
FLAG_CN_CALCULATED              0x100
FLAG_CN_VIRTUAL                 0x200
FLAG_CN_BUS_EVENT               0x400
FLAG_CN_MONOTONIC               0x800
FLAG_CN_DEFAULT_X               0x1000

# CG
FLAG_CG_VLSD                    0x01
FLAG_CG_BUS_EVENT               0x02
FLAG_CG_PLAIN_BUS_EVENT         0x04
FLAG_CG_REMOTE_MASTER           0x08

# DL
FLAG_DL_EQUAL_LENGHT            0x01
FLAG_DL_TIME_VALUES             0x02
FLAG_DL_ANGLE_VALUES            0x04
FLAG_DL_DISTANCE_VALUES         0x08

# AT
FLAG_AT_EMBEDDED                0x01
FLAG_AT_COMPRESSED              0x02
FLAG_AT_MD5_VALID               0x04

# ID.unfinalized_standard_flags
FLAG_UNFIN_UPDATE_CG_COUNTER    0x01  # NOT repaired by _finalize
FLAG_UNFIN_UPDATE_SR_COUNTER    0x02  # NOT repaired
FLAG_UNFIN_UPDATE_LAST_DT_LENGTH 0x04 # repaired
FLAG_UNFIN_UPDATE_LAST_RD_LENGTH 0x08 # NOT repaired
FLAG_UNFIN_UPDATE_LAST_DL       0x10  # repaired
FLAG_UNFIN_UPDATE_VLSD_BYTES    0x20  # NOT repaired
FLAG_UNFIN_UPDATE_VLSD_OFFSETS  0x40  # NOT repaired

# DZ
DZ_BLOCK_DEFLATE                0
DZ_BLOCK_TRANSPOSED_DEFLATE     1
```

### Block sizes (bytes)

```
COMMON header                     24
ID_BLOCK_SIZE                     64
HD_BLOCK_SIZE                    104
FH_BLOCK_SIZE                     56
AT_BLOCK_SIZE                     96
EV_BLOCK_SIZE                    120
DG_BLOCK_SIZE                     64
CG_BLOCK_SIZE                    104 (or 112 with remote master)
CN_BLOCK_SIZE                    160 (or 168 with single attachment)
CC_BLOCK_SIZE                     88 (+ parameters)
CA_BLOCK_SIZE                     48 (+ axes)
SI_BLOCK_SIZE                     56
DT_BLOCK_SIZE (header only)       24
DV/DI/SD_BLOCK_SIZE (header only) 24
HL_BLOCK_SIZE                     40
DZ_COMMON_SIZE                    48
TX/MD_BLOCK_SIZE (header only)    24
```

### Log-line fingerprints

| Substring | Meaning |
|---|---|
| `Unfinalised file` | Some `FLAG_UNFIN_*` is set |
| `Update of cycle counters for CG/CA blocks required` | 0x01 |
| `Update of length for last DT block required` | 0x04 |
| `Update of last DL block in each chained list of DL blocks required` | 0x10 |
| `Attempting finalization of <path>` | `_finalize` started |
| `exceeds file limit` | Block goes past EOF |
| `is truncated` | Block payload shorter than declared |
| `Error during CAN logging processing` | `_process_can_logging` exception |
| `Wrong signal data block reference` | VLSD SD block missing |
| `failed to load database` | canmatrix rejected DBC/ARXML |

---

## 16. Code anchors

Files and the key entry points inside them:

- `src/asammdf/mdf.py`
  - `MDF.__init__` (1–450), `configure` (450–809)
  - `whereis`/`search` (6274–6523)
  - `extract_bus_logging` (6000–6117)
  - `get_can_signal`/`get_lin_signal`/`get_bus_signal` delegation (1776–1840)
- `src/asammdf/blocks/mdf_common.py`
  - `_validate_channel_selection` (150–292) — **the** name→index resolver
- `src/asammdf/blocks/mdf_v4.py`
  - `_check_finalised` (443), `_read` (485–805), `_read_channels`
  - `_load_data` (1437), `_get_data_blocks_info` (1968)
  - `get_invalidation_bits` (2744), `_filter_occurrences` (2706)
  - `get` overloads + impl (7095–7644)
  - `_get_structure` (7740), `_get_array` (8058), `_get_scalar` (8455)
  - `included_channels` (9193)
  - `get_bus_signal`/`get_can_signal`/`get_lin_signal` (9793/9859/10132)
  - `_finalize` (11964), `_sort` (12116)
  - `_process_bus_logging`/`_process_can_logging`/`_process_lin_logging` (12446/12475/12734)
- `src/asammdf/blocks/v4_constants.py` — all flags/types/sizes
- `src/asammdf/blocks/v4_blocks.py` — `Channel`, `ChannelGroup`, `FileIdentificationBlock`, `HeaderBlock`, `DataBlock`, `DataList`, `HeaderList`, `DataZippedBlock`, `GuardBlock`, `handle_incomplete_block`
- `src/asammdf/blocks/utils.py`
  - `ChannelsDB` (~1069), `UniqueDB` (~1146)
  - `extract_display_names` (~419), `extract_encryption_information` (~447)
  - `handle_incomplete_block` (~1941)
- `src/asammdf/blocks/bus_logging_utils.py` — `extract_mux`, J1939 / multiplex
- `src/asammdf/blocks/options.py` — `GLOBAL_OPTIONS`, `set_global_option`, `get_global_option`
- `src/asammdf/blocks/cutils.pyi` — C fast-path signatures
