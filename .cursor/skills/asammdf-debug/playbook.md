# asammdf "missing signals" playbook — failure-mode catalog

Use together with [SKILL.md](SKILL.md) and [reference.md](reference.md). Every row has a recognizable error fingerprint, the root cause in terms of the reader pipeline, and a minimal fix.

## A. Discovery failures — the channel is not in `channels_db`

| # | Error fingerprint (in stdout) | Root cause | Fix |
|---|---|---|---|
| A1 | `MdfException: channel <name> not found` (no other error, no `channels=` argument) | Name doesn't match any key in `channels_db`. Causes: typo; user disabled display names via `use_display_names=False`; source stripping (`remove_source_from_channel_names=True`); the channel is a composition child that wasn't exploded (`_add_array_components=False`) | `print(list(mdf.channels_db.keys())[:50])`; try `mdf.search(pattern)`; reopen without the disabling flags; access composition children via parent recarray |
| A2 | `MdfException: channel <name> not found` **and** the script called `MDF(path, channels=[…])` earlier | `channels=` is a **parse-time** loader filter — only listed channels are instantiated | Remove `channels=` from `MDF()`. If memory is the concern, use `filter(...)` after loading instead |
| A3 | Very few channels discovered (`len(mdf.channels_db) < 20` for a file that should have hundreds), warnings like `... exceeds file limit` or `... is truncated` in stdout | Truncated file: `handle_incomplete_block` bailed on a critical block chain — the subtree (entire DG) is silently skipped | Reopen with `raise_on_incomplete_blocks=True` to find the exact offending block; ask the user if the original logger tool can re-export the file |
| A4 | Only raw bus names exist (`CAN_DataFrame.*`, `LIN_Frame.*`) — no DBC-decoded names | Raw CAN/LIN log with no DBC/ARXML attached; `_process_bus_logging` populated `bus_logging_map` but could not append decoded CGs | `mdf.extract_bus_logging({"CAN": [("vehicle.dbc", 0)]})` OR `mdf.get_can_signal(name, database="vehicle.dbc")` for one-off reads |
| A5 | The missing signal is actually a DBC-style display name | `use_display_names=False` was set — XML `<display>` aliases are not in `channels_db` | Reopen with `use_display_names=True` (this is the default; something explicitly disabled it) |
| A6 | `MdfException: <name> has multiple occurrences` | Ambiguous name across CGs; `raise_on_multiple_occurrences=True` blocks implicit first-match | `mdf.whereis(name)` to list candidates; then `mdf.get(name, group=g, index=i)`. Or reopen with `raise_on_multiple_occurrences=False` to take first match silently |
| A7 | `MdfException: … only supported in MDF4 files` from `get_can_signal`, `get_lin_signal`, `get_bus_signal`, `extract_bus_logging` | Script assumes MDF4; file is v3.x | `print(mdf.version)` — if v3, this file has no bus-logging API. Convert via `mdf.convert("4.11")` first |
| A8 | User expected a struct field as top-level name (e.g., `Parent.Child`) but gets "not found" | Composition child was not exploded into `channels_db`; only the struct parent exists | Read parent: `rec = mdf.get("Parent").samples; rec["Child"]`. Or reopen with `_add_array_components=True` |

## B. Loading failures — name found, samples are empty/short/wrong-length

| # | Error fingerprint | Root cause | Fix |
|---|---|---|---|
| B1 | `sig = mdf.get(name); len(sig) == 0` — no warning, no error | Invalidation bits for this channel are always set; `_get_scalar` did `vals = vals[~invalidation_array]` and dropped every row | `mdf.get(name, ignore_invalidation_bits=True)` — or reopen `MDF(path, ignore_invalidation_bits=True)` |
| B2 | `MdfException: Wrong signal data block reference (0x…) for VLSD channel "<name>"` | VLSD offsets say there's string/byte data, but `data_block_addr == 0` or SD block truncated | Usually file-level corruption of VLSD. `_finalize` doesn't repair this — ask for a re-export from the logger. As a last resort, `mdf.get(name, ignore_invalidation_bits=True)` may produce partial results |
| B3 | Samples much shorter than expected; a partial middle section of the recording | Caller passed `record_offset` / `record_count`, or `read_fragment_size` is set so low that a sub-split was mistaken for the whole stream by the user | Pass no offsets/count; `mdf.configure(read_fragment_size=0)` |
| B4 | `print(mdf.groups[g].channel_group.cycles_nr) == 0` but the file is clearly non-empty; earlier log line `Unfinalised file …: Update of cycle counters for CG/CA blocks required` | `FLAG_UNFIN_UPDATE_CG_COUNTER` was set and `_finalize` does not recompute cycle counts — `_load_data` bails with `max_size == 0` | No clean asammdf-side fix. The correct fix is to finalize the file with the original logger tool. Dirty workaround: manually set `mdf.groups[g].channel_group.cycles_nr = large_number` in Python and try `get(..., record_count=large_number)` — YMMV |
| B5 | `Unfinalised file …: Update of length for last DT block required` in stdout; last few seconds of recording missing | `FLAG_UNFIN_UPDATE_LAST_DT_LENGTH`; `_finalize` rewrites the DT length from the next block's offset, but if there is no next block (DT at end of truncated file) the size may still be wrong | Same as B4 — re-export from the logger. `raise_on_incomplete_blocks=True` will surface exactly which blocks are bad |
| B6 | `ERROR: Error during CAN logging processing: <traceback>` in stdout; decoded names missing while `CAN_DataFrame.*` exist | `_process_can_logging` caught an exception (bad DBC attachment, encryption failure, canmatrix crash) | Inspect attachments: `for at in mdf.attachments: print(at.name, at.md5_sum, at.mime)`. If encrypted, pass `password=`. Use `get_can_signal(name, database="external.dbc")` with a known-good DB instead |
| B7 | `WARNING: address 0x… exceeds file limit 0x… for block …` | Incomplete block; entire chain dropped below that point | Reopen with `raise_on_incomplete_blocks=True` to find root. If it's a DG subtree, the associated CGs/channels are simply missing from `channels_db` — this is also how A3 presents |
| B8 | Very slow / memory-hungry read + eventual empty samples; multiple CGs with same DT address before read | Unsorted DG; `_sort` ran and either OOMed or truncated the tempfile | `import tempfile; tempfile.gettempdir()` — make sure it's writable with enough space; `mdf.configure(temporary_folder=<path>)` for a custom location; pass `use_ld_blocks=False` to bypass some paths |
| B9 | `len(sig.samples) != len(sig.timestamps)` when using `get_master` separately from `get` | User combined `get(..., ignore_invalidation_bits=True)` with their own `get_master` call — timestamps weren't filtered | Use the Signal object's own `.timestamps`; don't combine with out-of-band `get_master`. Or pass `ignore_invalidation_bits=True` consistently to both |
| B10 | String channel returns `b"\x00\x00\x00…"` or UnicodeDecodeError | Unfinalised VLSD (`FLAG_UNFIN_UPDATE_VLSD_OFFSETS` or `_BYTES`); offsets stale, reading past real data | Re-export from logger. No asammdf-side repair exists |
| B11 | `sig.samples` has `dtype=object` for what should be numeric | Channel was VLSD/ byte-array; `max_vlsd_sample_size == 0`; `cutils.extract` produced empty bytes | Check `channel.data_type`, `channel.bit_count`; verify the SD block (`channel.data_block_addr`) is non-zero |

## C. Conversion / interpretation mismatches — data loaded but "wrong"

| # | Symptom | Cause | Fix |
|---|---|---|---|
| C1 | Numeric channel comes back with strings in it | `CONVERSION_TYPE_VAL2TEXT` or value-range-to-text was applied | `mdf.get(name, raw=True)` or `ignore_value2text_conversion=True` (bus signal variants) |
| C2 | Values look scaled wrong (off by a factor, reversed sign) | Linear/algebraic/rational CC applied with correct spec but user expected raw | `raw=True` for debugging; check `channel.conversion.conversion_type` and parameters (`a`, `b`, `P1..P6`, formula) |
| C3 | Boolean-looking channel is `uint8` 0/1 | `single_bit_uint_as_bool=False` (default) | `mdf.configure(single_bit_uint_as_bool=True)` or cast in-place |
| C4 | Motorola (big-endian) channel appears byte-swapped | Non-standard writer setting `DATA_TYPE_UNSIGNED_MOTOROLA` with bit_offset = 0 but bit_count straddling a byte; `_get_scalar` applies swap only for `bit_offset != 0` in certain paths | Verify with `raw=True`; if still wrong, hand-swap or file a bug against the producer |
| C5 | Time axis starts at a strange offset or is integer 0..N | CG has no master; virtual master fallback to `arange` | Check `channel_group.master_index`; if `None`, the file legitimately has no master — use `mdf.header.start_time` for epoch |

## D. Post-processing pitfalls

| # | Symptom | Cause | Fix |
|---|---|---|---|
| D1 | `to_dataframe()` has NaN-heavy columns | `single_time_base=True` with `raster` too sparse; interpolation dropped intermediate steps; different CGs have mutually exclusive time ranges | Omit `raster`; or use a `raster` that matches the most-sampled channel; pass `use_interpolation=True` (default) |
| D2 | `iter_channels()` doesn't yield a composition's struct fields | Struct children aren't registered as separate Signals in `channels_db` | Iterate `mdf.groups[i].channels` manually, or use `keep_arrays=True` in `to_dataframe` |
| D3 | `filter([(name, -1, -1)])` returns nothing | `-1, -1` resolves by name and fails the same way `get(name)` would (not found / multi-occurrence) | Use explicit indices: `mdf.whereis(name)` then pass real `(group, index)` |
| D4 | `merge`/`concatenate` of multiple MDFs silently drops a channel | Channel existed only in some files; merging preserves the union, but `common_timebase=True` + different sample counts may cause misalignment | Inspect `channels_db` of each source; use `align_timestamps=True` |

## Worked examples

### Example 1 — Unfinalised cycle counters

```
>>> mdf = MDF("drive.mf4")
INFO  Unfinalised file drive.mf4: Update of cycle counters for CG/CA blocks required
>>> sig = mdf.get("VehicleSpeed")
>>> sig.samples.shape
(0,)
```

**Diagnosis**: B4. `_finalize` cleared the flag but `cycles_nr` for this CG is still 0. `_load_data` yields `Fragment(b"", 0, 0, None)` and `_get_scalar` produces an empty array.

**Fix**: the file is genuinely broken at the producer level. Asking the user to re-export from the original logger is the only clean fix.

### Example 2 — Raw bus log, no DBC

```
>>> mdf = MDF("bus.mf4")
>>> mdf.get("EngineSpeed")
MdfException: channel EngineSpeed not found
>>> list(mdf.channels_db.keys())[:10]
['t', 'CAN_DataFrame', 'CAN_DataFrame.ID', 'CAN_DataFrame.DataBytes',
 'CAN_DataFrame.BusChannel', 'CAN_DataFrame.IDE', 'CAN_DataFrame.DLC', ...]
>>> mdf.attachments
[]
>>> mdf.bus_logging_map
{'CAN': {1: {218: 0, 300: 0, ...}}, 'LIN': {}}
```

**Diagnosis**: A4. The file is a raw bus log. `bus_logging_map` was populated by `_process_can_logging` sub-path #1/#2 (no DBC attached). Decoded names don't exist.

**Fix**:

```python
mdf_decoded = MDF("bus.mf4").extract_bus_logging({"CAN": [("vehicle.dbc", 0)]})
sig = mdf_decoded.get("EngineSpeed")
# or
sig = mdf.get_can_signal("EngineSpeed", database="vehicle.dbc")
```

### Example 3 — Multi-occurrence

```
>>> sig = mdf.get("WheelSpeed_FL")
MdfException: WheelSpeed_FL has multiple occurrences: [(2, 5), (7, 3)]
```

**Diagnosis**: A6. Two CGs expose the same short name (e.g., same DBC loaded twice, or same signal on two CAN buses).

**Fix**:

```python
>>> mdf.whereis("WheelSpeed_FL")
{'WheelSpeed_FL': [
  (2, 5, 'ECU1', 'CAN1', 'Wheels'),
  (7, 3, 'ECU2', 'CAN3', 'Wheels'),
]}
>>> sig = mdf.get("WheelSpeed_FL", group=2, index=5)
# Or:
>>> sig = mdf.get("CAN1.Wheels.WheelSpeed_FL")     # full qualification
```

### Example 4 — Invalidation wipe

```
>>> sig = mdf.get("StatusByte")
>>> sig.samples.shape
(0,)
>>> master = mdf.get_master(group_index)
>>> master.shape
(12045,)
```

**Diagnosis**: B1. The channel has `FLAG_CN_INVALIDATION_PRESENT` set and every invalidation bit is 1. `_get_scalar` silently filtered all samples.

Confirm:

```python
>>> mdf.groups[g].channels[i].flags & 0x3
3  # or 2
>>> mdf.groups[g].channels[i].pos_invalidation_bit
17
```

**Fix**:

```python
>>> sig = mdf.get("StatusByte", ignore_invalidation_bits=True)
>>> sig.samples.shape
(12045,)
>>> sig.invalidation_bits.sum()  # how many are actually invalid
12045   # writer set all-invalid — classic producer bug
```

### Example 5 — Loader filter pitfall

```
>>> mdf = MDF("log.mf4", channels=["Speed", "RPM"])
>>> mdf.get("Coolant")
MdfException: channel Coolant not found
```

**Diagnosis**: A2. `channels=[…]` is a parse-time filter; `Coolant` was never instantiated.

**Fix**:

```python
>>> mdf = MDF("log.mf4")
>>> sig = mdf.get("Coolant")
```

### Example 6 — Composition child

```
>>> mdf.get("CAN_DataFrame.ID")
MdfException: channel CAN_DataFrame.ID not found
>>> rec = mdf.get("CAN_DataFrame")
>>> rec.samples.dtype.names
('BusChannel', 'ID', 'DataBytes', 'IDE', 'DLC', 'DataLength', 'Dir', 'SRR', 'EDL', 'BRS', 'ESI')
>>> ids = rec.samples["ID"]
```

**Diagnosis**: A8. Struct child wasn't exploded into `channels_db`.

**Fix**: access via parent recarray; or reopen with a build that has `_add_array_components=True` (default in most `asammdf` 8.x paths, so this being needed may indicate an older version or an explicit False).

### Example 7 — Encrypted DBC attachment

```
>>> mdf = MDF("secure.mf4")
ERROR  Error during CAN logging processing: cannot decrypt attachment: no password
>>> mdf.attachments[0].flags, mdf.attachments[0].mime
(24, 'application/x-dbc;encryption=AES-128-CBC;ssl=...')
```

**Diagnosis**: B6 + encrypted attachment. `extract_encryption_information` found an encryption header but no password was provided.

**Fix**:

```python
>>> mdf = MDF("secure.mf4", password="s3cret!")
>>> mdf.extract_bus_logging({"CAN": [(attachment_dbc, 0)]})
```

## Cheat-sheet — questions to ask the user when stuck

1. **Version**: `print(mdf.version)`.
2. **Attachments**: `print([(a.name, a.mime, a.flags) for a in mdf.attachments])`.
3. **Bus map**: `print(mdf.bus_logging_map)`.
4. **Identification flags**: `print(mdf.identification.unfinalized_standard_flags)`.
5. **CG for the suspect channel**: `print(mdf.info()["group <g>"]["cycles_nr"])`.
6. **Channel flags**: `ch = mdf.groups[g].channels[i]; print(ch.flags, ch.pos_invalidation_bit, ch.channel_type, ch.data_type, ch.bit_count, ch.bit_offset)`.
7. **How many names in db**: `print(len(mdf.channels_db))`.
8. **Relevant log lines**: grep stdout for `Unfinalised`, `exceeds file limit`, `truncated`, `Error during`, `Wrong signal data block reference`.
9. **Did they pass `channels=` on `MDF(...)`?** Reread the script.
10. **Is `process_bus_logging` True?** It's default True but users sometimes disable it for speed.

## Fix-suggestion escalation order

Always suggest fixes from cheapest to most invasive:

1. `ignore_invalidation_bits=True` on `get(...)` — 1-line, covers B1.
2. `mdf.whereis(name)` + explicit `group=`/`index=` — covers A6.
3. `raw=True` — covers C1/C2.
4. `extract_bus_logging(...)` or `get_can_signal(..., database=…)` — covers A4.
5. Remove `channels=` from `MDF(...)` — covers A2.
6. Reopen with `use_display_names=True`, `remove_source_from_channel_names=False` — covers A5.
7. Reopen with `raise_on_incomplete_blocks=True` — diagnostic for A3/B7 (not a runtime fix).
8. Ask user to re-export from the logger — covers B2/B4/B5/B10 (unfinalised/truncated).
