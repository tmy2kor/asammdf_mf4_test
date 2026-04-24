# asammdf reader architecture — reference

Distilled from `src/asammdf/` (v8 series). Every claim here is traceable to a file/line range cited in brackets.

## 1. Layer map

```
┌───────────────────────────────────────────────────────────────┐
│ User code:  mdf = MDF(path); sig = mdf.get("X")               │
├───────────────────────────────────────────────────────────────┤
│ asammdf.MDF facade                              mdf.py        │
│  - picks MDF2 / MDF3 / MDF4 from version string               │
│  - owns public API; delegates to self._mdf                    │
├───────────────────────────────────────────────────────────────┤
│ Version engine  mdf_v4.MDF4 / mdf_v3.MDF3 / mdf_v2.MDF2       │
│  - parses blocks, builds groups[], channels_db, virtual_groups│
│  - implements get, filter, select, iter_channels, save        │
│  - MDF4-only: get_can_signal, get_lin_signal, extract_bus_…   │
├───────────────────────────────────────────────────────────────┤
│ Block layer    v4_blocks.py / v2_v3_blocks.py                 │
│  - DG, CG, CN, CC, CA, DL, HL, DT, DV, DI, DZ, LD, AT, SI, …  │
│  - handle_incomplete_block on truncation                      │
├───────────────────────────────────────────────────────────────┤
│ C fast path    cutils.c  (signatures in cutils.pyi)           │
│  - sort_data_block, get_channel_raw_bytes,                    │
│    get_invalidation_bits_array, extract (VLSD)                │
└───────────────────────────────────────────────────────────────┘
```

## 2. `MDF.__init__` lifecycle [`mdf.py` 1–450]

1. Validate/resolve `name` (str/Path/BytesIO/file-like). If compressed (.zip/.bz2/.gz), decompress to `self._tempfile`.
2. Determine `file_identification` (first 8 bytes) to pick `MDF2`/`MDF3`/`MDF4`.
3. Apply global options: `use_display_names`, `remove_source_from_channel_names`, `raise_on_multiple_occurrences`, `raise_on_incomplete_blocks`, `process_bus_logging`, `copy_on_get`, `single_bit_uint_as_bool`, `integer_interpolation`, `float_interpolation`.
4. Build `self._mdf = MDF<n>(...)`. Kwargs flow into the engine's own `__init__` (e.g., `MDF4.__init__`).
5. `MDF4.__init__` → `self._read(stream, mapped, progress)`.

The critical kwargs (what they silently change):

| Kwarg | Default | Side effect relevant to "missing signals" |
|---|---|---|
| `channels` (a.k.a. `load_filter`) | `None` | **Parse-time** filter. Only channels whose names match are instantiated. Everything else is absent from `groups`, `channels_db`, `iter_channels`. |
| `use_display_names` | `True` | If False, XML `<display>` names in `CN` comment are not registered in `channels_db`. DBC/ECU-friendly aliases disappear. |
| `remove_source_from_channel_names` | `False` | If True, source path is stripped from names — full `Name\Source` alias is gone. |
| `raise_on_multiple_occurrences` | `True` | If False, ambiguous `get(name)` returns first match silently (can be wrong signal). |
| `raise_on_incomplete_blocks` | `False` | If True, truncated blocks raise instead of warn-and-skip. Use for diagnosis. |
| `process_bus_logging` | `True` | If False, `_process_bus_logging` doesn't run; `bus_logging_map` stays empty; decoded CAN/LIN names are not added. |
| `ignore_invalidation_bits` | `False` | Per-instance fallback for invalidation wipe. Same effect as passing to `get(...)` each call. |
| `password` | `None` | For encrypted attachments (DBC). |
| `use_display_names` implies | `extract_display_names` runs over every CN's MDBLOCK XML [`utils.py` 419–437] |

## 3. `MDF4._read` flow [`mdf_v4.py` 485–805]

```
_read(stream, mapped, progress)
├─ self.file_limit = stream_end
├─ self.identification = FileIdentificationBlock(...)
├─ self.version = identification.version_str
├─ if version >= "4.20": column_storage / use_ld_blocks kwargs
├─ if version >= "4.10":
│    flags = _check_finalised()            # line 443
│    if flags: _finalize(stream)           # line 11964  — ONLY fixes LAST_DT_LENGTH and LAST_DL
├─ self.header = HeaderBlock(0x40, ...)
├─ walk file history chain (FH → next_fh_addr)
├─ walk attachment chain (AT → next_at_addr)  — DBC/ARXML/LDF/encrypted files
├─ walk event chain (EV)
├─ dg_addr = header.first_dg_addr
   while dg_addr:
     dg = DataGroup(dg_addr, ...)
     cg_addr = dg.first_cg_addr
     while cg_addr:
       cg = ChannelGroup(cg_addr, ...)
       group = Group(channel_group=cg, data_group=dg, ...)
       _read_channels(group, cn_addr=cg.first_ch_addr, stream=...)
       group.sorted = (number of CGs in this DG == 1 or record_ids all unique)
       # populate data_blocks_info_generator from dg.data_block_addr
       group.data_blocks_info_generator = _get_data_blocks_info(...)
       self.groups.append(group)
       cg_addr = cg.next_cg_addr
     dg_addr = dg.next_dg_addr
├─ build virtual_groups (CGs linked by remote master / same virtual ID)
├─ _sort()  if any DG is unsorted  (line 12116)
└─ if process_bus_logging: _process_bus_logging()  (line 12446)
```

### `_read_channels` [`mdf_v4.py` ~700–805]

For each CN in the CG's channel chain:

- Build `Channel` object (reads 160 or 168 bytes; extra link for `attachment_addr` when `FLAG_CN_SINGLE_ATTACHMENT`).
- Apply `load_filter` — skip channels whose name doesn't match.
- Apply `remove_source_from_channel_names` to strip source.
- If `use_display_names`, parse MDBLOCK comment XML via `extract_display_names`.
- Register in `channels_db`: primary name, `Name\Source` alias, each display name.
- Recurse `component_addr`:
  - If points to `##CA` → `ChannelArrayBlock` chain → `group.channel_dependencies[ch_nr] = [CA, CA, ...]`.
  - If points to `##CN` → composition/struct → children are read recursively; with `_add_array_components=True`, children are also registered as `Parent.Child` in `channels_db` and in `group.channels`.
- Record master channels into `self.masters_db[group_index]`.

### `_check_finalised` [`mdf_v4.py` 443]

Just logs INFO messages for each `FLAG_UNFIN_*` bit set in `identification.unfinalized_standard_flags`. Returns the flag integer.

### `_finalize` [`mdf_v4.py` 11964]

Walks blocks by address and attempts to repair:

- `FLAG_UNFIN_UPDATE_LAST_DL` → rebuilds the last `##DL` by scanning for subsequent `##DZ/##DT/##DV/##DI` blocks via `all_blocks_addresses`.
- `FLAG_UNFIN_UPDATE_LAST_DT_LENGTH` → rewrites the last data block's `block_len` to extend to the next known block or file end.
- **All other flags are simply cleared by writing `b"MDF     "` into the identification block**. In particular:
  - `FLAG_UNFIN_UPDATE_CG_COUNTER` — cycle counters remain stale (can be 0).
  - `FLAG_UNFIN_UPDATE_VLSD_BYTES` / `_OFFSETS` — VLSD data is not repaired.

→ Practical impact: unfinalised logs that were cut off mid-write often yield `cycles_nr == 0` even after `_finalize`, so `_load_data` bails out producing empty fragments.

### `_sort` [`mdf_v4.py` 12116]

For any unsorted DG (multiple CGs sharing the same DT via record IDs):

- Collect all DGs whose `group.sorted == False` grouped by shared `data_block_addr`.
- Demultiplex records by `record_id`, stream per-CG bytes into `self._tempfile`, rewrite new `DataBlockInfo` per group pointing into the tempfile.
- If `compress=True` (default), compress rewritten blocks with DEFLATE/transposed DEFLATE via `cutils.sort_data_block`.

If `_sort` fails (disk, memory, corrupt record IDs), the tempfile is partially written and subsequent reads yield garbage or empty; the symptom is silent because per-group iteration falls back to `Fragment(b"", 0, 0, None)`.

## 4. `_load_data` mechanics [`mdf_v4.py` 1437]

Yields `Fragment(data: bytes|memoryview, record_offset: int, record_count: int, invalidation_data: bytes|None)`.

Pseudo-flow:

```
samples_size = cg.samples_byte_nr + cg.invalidation_bytes_nr  (or just samples for LD column storage)
max_size     = samples_size * cg.cycles_nr                    (if no record_count override)
split_size   = min( read_fragment_size // samples_size * samples_size , max_size )
                     or autotuned from CHANNEL_COUNT / CONVERT tables in CONFIG
buffer       = bytearray(split_size)

for info in group.data_blocks (then group.data_blocks_info_generator):
    address, original_size, compressed_size, block_type, param, block_limit, invalidation_block = info
    if offset + original_size < record_offset + 1:
        offset += original_size; continue          # skip blocks fully before record_offset
    seek(address); new_data = read(compressed_size)
    if block_type:       # ##DZ
        new_data = DECOMPRESS_FUNC_MAP[block_type](new_data)
        if block_type % 2 == 0:    # transposed — un-tranpose
            cols = param; lines = original_size // cols
            new_data = frombuffer(new_data[:lines*cols], uint8).reshape((cols,lines)).T.ravel().tobytes() + tail
    if block_limit: new_data = new_data[:block_limit]
    # analogous path for invalidation_info in LD column storage
    # fill buffer_view, yield full Fragments when split_size reached; carry remainder
```

Observations:

- **`cycles_nr == 0` → `max_size == 0` → inner loop yields nothing, finally `if not has_yielded: yield Fragment(b"", 0, 0, None)`**. That's the "silent empty" path for unfinalised files.
- `read_fragment_size` default picks an entry from `CONVERT[searchsorted(CHANNEL_COUNT, channels_nr) - 1]` — if you pass a tiny value, records are split artificially.
- For LD (column storage, v4.20+) `uses_ld=True`, samples and invalidation live in separate `##DV`/`##DI` streams; `invalidation_info.all_valid == True` means invalidation bytes are synthesized as zeros instead of read.

## 5. `get` decision tree [`mdf_v4.py` 7095–7644]

```
def get(name, group, index, raster, samples_only, data,
        raw, ignore_invalidation_bits, record_offset, record_count, skip_channel_validation):

    if skip_channel_validation:
        gp_nr, ch_nr = group, index          # trust caller
    else:
        gp_nr, ch_nr = _validate_channel_selection(name, group, index, source=...)

    channel = groups[gp_nr].channels[ch_nr]
    dependency = groups[gp_nr].channel_dependencies[ch_nr]

    if isinstance(dependency, list) and dependency and isinstance(dependency[0], ChannelArrayBlock):
        vals, t, inv, enc = _get_array(...)
    elif isinstance(dependency, list) and dependency:
        vals, t, inv, enc = _get_structure(...)     # composition / struct
    else:
        vals, t, inv, enc = _get_scalar(...)

    if not raw and channel.conversion is not None:
        vals = channel.conversion.convert(vals, as_bytes=...)

    if samples_only:
        return vals, inv

    return Signal(samples=vals, timestamps=t, name=..., unit=..., comment=...,
                  conversion=channel.conversion if raw else None,
                  invalidation_bits=inv, encoding=enc, ...)
```

### `_validate_channel_selection` [`mdf_common.py` 150–292]

```
if name is not None:
    if name not in channels_db: raise MdfException("channel {name} not found")
    occurrences = channels_db[name]
    if source_name or source_path or acq_name:
        occurrences = _filter_occurrences(occurrences, source_name, source_path, acq_name)
    if group is not None: occurrences = [o for o in occurrences if o[0] == group]
    if index is not None: occurrences = [o for o in occurrences if o[1] == index]
    if not occurrences: raise MdfException("... not found after filtering")
    if len(occurrences) > 1 and _raise_on_multiple_occurrences:
        raise MdfException("multiple occurrences for channel {name}: {occurrences}")
    return occurrences[0]
elif group is not None and index is not None:
    return group, index
else:
    raise MdfException("channel selection requires either name or (group, index)")
```

## 6. `_get_scalar` highlights [`mdf_v4.py` 8455–9044]

Main phases:

1. **Channel invalidation detection**:
   ```
   channel_invalidation_present = (not self._ignore_invalidation_bits) and channel.flags & (
       v4c.FLAG_CN_ALL_INVALID | v4c.FLAG_CN_INVALIDATION_PRESENT
   )
   ```

2. **Virtual / virtual-master channels** → samples are `arange(offset, offset + cycles, dtype)`; no record-read.

3. **Ordinary scalars**:
   - `record = _prepare_record(grp)` — list of `(dtype, itemsize, byte_offset, bit_offset)` per channel.
   - For each fragment, `get_channel_raw_bytes` slices the channel bytes out of the record (C fast path).
   - If `channel.standard_C_size == False` (non-byte-aligned or Motorola straddling): view as `uN`, `>>= bit_offset`, mask to `bit_count`, sign-extend via `as_non_byte_sized_signed_int`.
   - `CHANNEL_TYPE_VALUE` with standard layout: cache `channel.fast_path = (gp_nr, record_size, byte_offset, byte_size, pos_invalidation_bit or -1, dtype)` for ultra-fast subsequent reads.

4. **Master & invalidation**:
   ```
   if master_is_required:  timestamps = self.get_master(gp_nr, fragment, one_piece=True)
   if channel_invalidation_present:
       invalidation_array = self.get_invalidation_bits(gp_nr, channel.pos_invalidation_bit, fragment, one_piece=...)
       if invalidation_array is None:              invalidation_bits = None
       elif not ignore_invalidation_bits:
           vals      = vals[~invalidation_array]
           timestamps= timestamps[~invalidation_array]
           invalidation_bits = None
       else:
           invalidation_bits = invalidation_array      # returned to caller
   ```

5. **VLSD post-processing** when `channel_type == CHANNEL_TYPE_VLSD` and not `skip_vlsd`:
   - `signal_data = _load_signal_data(grp, ch_nr, offsets=(vals[0], vals[-1]))`.
   - `cutils.extract(signal_data, is_byte_array, vals - vals[0])` materialises `(n, max_len)` bytes.
   - If no signal_data but vals non-empty → `MdfException("Wrong signal data block reference …")`.
   - String dtype: decoded via `channel.data_type` → encoding map (`utf-8`/`utf-16-le`/`utf-16-be`/`latin-1`).

6. **CANopen types** (`DATA_TYPE_CANOPEN_DATE`, `DATA_TYPE_CANOPEN_TIME`) → view as structured dtype and extract fields (ms/min/hour/day/month/year/summer_time/day_of_week).

## 7. `_get_structure` and `_get_array`

### `_get_structure` [`mdf_v4.py` 7740]

Handles compositions (`dependency_list = [(dg_nr, ch_nr), ...]`).

Two modes:

- **Fast path**: `_dtype.itemsize == channel.bit_count // 8` **and** no child is VLSD → slice the whole struct payload with `get_channel_raw_bytes` and `frombuffer`. Result shape is `(n,)` with struct dtype.
- **Slow path**: recursively call `self.get(group=dg_nr, index=ch_nr, samples_only=True, data=fragment)` for each child; rebuild `np.rec.fromarrays` with per-field dtypes.

### `_get_array` [`mdf_v4.py` 8058]

Handles `ChannelArrayBlock` dependencies. Axes come from `dep.get_axes_information()`:

| Axis type | Meaning | Failure mode |
|---|---|---|
| `NO_AXIS` / `SCALE_AXIS` | No separate axis data; samples are consecutive | usually fine |
| `FIXED_AXIS` | Axis values stored inline in the CA block | usually fine |
| `REF_AXIS` | Axis values are another channel `(dg_nr, ch_nr)` | if that channel was filtered out or absent, axis falls back to `arange(size)` — silent wrong axis |
| `inverse_layout` | Dimensions are stored reversed | `transpose` applied; if CA block is wrong about this, rows and cols are swapped |

Shape is `tuple(axis["size"] for axis in axes) or (1,)`. The samples dtype inside a record is constructed as `[("", f"S{byte_offset}"), ("vals", channel_dtype, shape), ("", f"S{trailing}")]`.

## 8. Invalidation bits machinery [`mdf_v4.py` 2744]

```
def get_invalidation_bits(group_index, pos_invalidation_bit, fragment, one_piece):
    key = (group_index, offset, count, pos_invalidation_bit)
    if key not in self._invalidation_cache:
        inv_bytes = fragment.invalidation_data or get_channel_raw_bytes(
            fragment.data, record_size, samples_byte_nr, invalidation_bytes_nr)
        arr = cutils.get_invalidation_bits_array(inv_bytes, inv_bytes_nr, pos_invalidation_bit, count, one_piece)
        self._invalidation_cache[key] = InvalidationArray(arr, (group_index, pos_invalidation_bit)) if arr is not None else None
    return self._invalidation_cache[key]
```

- `arr is None` → all bits are 0 (all samples valid) — no filtering needed.
- Otherwise `arr` is a `bool` array, `True == invalid`.
- Cache key is per-fragment; reopening the same fragment reuses the cached array.

## 9. VLSD signal data [`mdf_v4.py` `_load_signal_data`]

- Offsets array is the CN's sample stream (stored like an ordinary scalar channel).
- Signal data lives in `##SD`, or a chain of `##SD` referenced by `##DL`/`##HL`, or compressed `##DZ` with type indicating SD.
- `cutils.extract(signal_data, is_byte_array, offsets_relative_to_first)` returns either `(n, max_len)` uint8 arrays (for byte arrays) or `(n,) Smax_len` strings (after encoding fixup).

**Common failure**: unfinalised VLSD (flags `0x20`/`0x40`) — `_finalize` does NOT repair these; the SD block may be truncated or the offsets stale, producing `MdfException("Wrong signal data block reference 0x…")` or garbage strings.

## 10. Bus logging [`mdf_v4.py` 12446–12905]

### `_process_bus_logging`

Walks all groups and, for each CG with `FLAG_CG_BUS_EVENT`:

- If source is CAN/OTHER and `"CAN_DataFrame"` is a channel → `_process_can_logging(i, group)` (logs and absorbs exceptions).
- If source is LIN/OTHER and `"LIN_Frame"` is a channel → `_process_lin_logging(i, group)`.

### `_process_can_logging` three sub-paths

1. **`FLAG_CG_PLAIN_BUS_EVENT` is set** → the group is already a "plain" bus event group (a CG per message). Only builds `bus_logging_map[bus][msg_id] = group_index`. Decoded signal names are the channel names themselves (already inside the CG). DBC decoding is deferred to `get_can_signal`.

2. **No `PLAIN_BUS_EVENT` flag and no DBC attached** → same — just populate `bus_logging_map` by reading `CAN_DataFrame.BusChannel` and `CAN_DataFrame.ID`. The decoded-by-name lookups will fail until user provides a DBC.

3. **DBC attached to `CAN_DataFrame` channel** (`channel.attachment` is an index into `self.attachments`) → the meat:
   - Extract DBC bytes via `extract_attachment` (handles encryption via `extract_encryption_information` + password).
   - `canmatrix.CanMatrix` via `load_can_database`.
   - For each fragment: read `BusChannel`, `ID`, `DataBytes`; group by `(bus, msg_id)`; `extract_mux(payload, frame, msg_id, bus, t)` → decoded signals.
   - `self.append(sigs, ...)` creates a **new CG** per (bus, message) with all extracted signals.
   - Register four aliases per decoded signal in `channels_db`:
     - `{frame.name}.{signal.name}`
     - `CAN{bus}.{frame.name}.{signal.name}`
     - `CAN_DataFrame_{msg_id}.{signal.name}`
     - `CAN{bus}.CAN_DataFrame_{msg_id}.{signal.name}`

### `_process_lin_logging` — same pattern with `LIN_Frame.*` and `LIN.*` aliases. Accepts `.dbc`, `.arxml`, `.ldf` attachments.

### `get_can_signal(name, database=…)` [`mdf_v4.py` 9859]

Name parser:

```
CAN<id>.<MessageName>.<SignalName>                → exact bus + message
CAN<id>.CAN_DataFrame_<MsgIdDec>.<SignalName>     → exact bus + raw message id
<MessageName>.<SignalName>                        → first bus match
CAN_DataFrame_<MsgIdDec>.<SignalName>             → first bus match by id
<SignalName>                                      → scan all frames in DB; first match wins
```

Flow:

1. Resolve the `frame` in the DB.
2. Walk `self.bus_logging_map["CAN"]` to find the group index that logs this message.
3. `get("CAN_DataFrame.ID", group=index, ...)` and `.DataBytes` → indices of matching records.
4. `extract_mux` over filtered records → final `Signal` for the requested signal name.

Failure messages:

- `'Could not find signal {name} in {database}'` — DB mismatch.
- `'Signal "{x}" not found in message "{frame}" of "{database}"'` — DB mismatch.
- `'Message "{frame}" (ID=0x…) not found in the measurement'` — the recording never saw this message ID on the required bus (or bus_logging_map wasn't populated — e.g., unsorted DG, early truncation).
- `'No logging from "{signal}" was found in the measurement'` — message was seen but all samples dropped (invalidation, empty mux).

## 11. Masters, virtual groups, `included_channels`

- `masters_db[i]` = channel index of the master within `groups[i]`.
- `virtual_groups[i]` groups CGs that share a master via `cg_master_index` (remote master in v4.20+).
- `get_master(group_index, fragment, record_offset, record_count, one_piece)` returns the timestamps for a fragment. Virtual master returns `arange(...)`.
- `included_channels(...)` [`mdf_v4.py` 9193] resolves what channels to materialize when the caller asks for a whole group / virtual group: it handles array-vs-component de-duplication (if parent array requested, drop component leaves), composition expansion, and master inclusion.

## 12. `iter_channels`, `filter`, `select`, `to_dataframe`

- `iter_channels(skip_master=True, copy_master=True, raw=False)` iterates every `(group, channel)` except masters; returns Signals.
- `filter([(name, group, index)|name], version=None)` creates a new MDF with only the listed channels. Passing `-1, -1` for `(group, index)` means "resolve by name" → same multi-occurrence pitfalls as `get(name)`.
- `select([(name, group, index)|name], record_offset=0, record_count=None, raw=False, ignore_value2text_conversions=False, copy_master=True, validate=False, raise_on_multiple_occurrences=None)` returns a list of Signals in one pass (more efficient than many `get` calls).
- `to_dataframe(channels=None, raster=None, time_from_zero=False, time_as_date=False, reduce_memory_usage=False, raw=False, ignore_value2text_conversions=False, use_interpolation=True, only_basenames=False, keep_arrays=False, empty_channels="skip", ...)` internally uses `select` + interpolation.

## 13. C fast path surface [`cutils.pyi`]

- `get_channel_raw_bytes(bytes data, int record_size, int byte_offset, int byte_size) -> bytes` — slices per-channel bytes out of concatenated records.
- `get_invalidation_bits_array(bytes inv_bytes, int inv_bytes_nr, int pos, int count, bool one_piece) -> NDArray[bool] | None` — extracts a specific bit across all records.
- `extract(bytes signal_data, bool is_byte_array, NDArray offsets) -> NDArray` — VLSD materialisation.
- `sort_data_block(...)` — used by `_sort` to demultiplex unsorted DGs.
- `lengths`, `data_block_from_arrays`, `positions`, etc.

When any of these segfault/raise, the whole read aborts — but that's rare in production. More common is they succeed on garbage from an unfinalised file and produce empty / zero arrays.

## 14. Global options [`blocks/options.py`]

```
GLOBAL_OPTIONS = {
    "read_fragment_size": 0,
    "write_fragment_size": 4 * 2**20,
    "use_display_names": True,
    "single_bit_uint_as_bool": False,
    "integer_interpolation": 0,
    "float_interpolation": 1,
    "copy_on_get": True,
    "temporary_folder": None,
    "raise_on_multiple_occurrences": True,
    "raise_on_incomplete_blocks": False,
    "fill_0_for_missing_computation_channels": False,
}
```

`MDF.configure(**opts)` writes into these. `set_global_option`/`get_global_option` are the programmatic access.

## 15. Cross-references to playbook

For error-fingerprint → diagnosis mapping, see [playbook.md](playbook.md).

For block IDs / flag bitmasks / sizes used in `info()` output, see [format.md](format.md).
