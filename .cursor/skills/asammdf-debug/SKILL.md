---
name: asammdf-debug
description: Diagnose why a Python script using asammdf reads fewer signals than expected from an MDF/MF4 file, based only on the script and its console output. Use whenever a user pastes an asammdf script with an error like "channel not found", "multiple occurrences", "Message … not found in the measurement", empty/short samples, unfinalised-file warnings, VLSD/invalidation/bus-logging symptoms, or asks to debug missing signals, missing CAN/LIN signals, or unexpected results from MDF.get, MDF.filter, MDF.select, MDF.to_dataframe, MDF.get_can_signal, MDF.get_lin_signal, or MDF.extract_bus_logging.
---

# asammdf "missing signals" debugger

This skill is the entry point for diagnosing signal-reading issues in the `asammdf` Python library. It is distilled from a full trace of the reader pipeline in `src/asammdf/blocks/mdf_v4.py`, `mdf_v3.py`, `mdf_common.py`, `v4_blocks.py`, `v4_constants.py`, and `utils.py`.

**Use this skill when** the user shows:

- An `asammdf` script + console output and asks why signals are missing, empty, or truncated.
- Errors: `channel … not found`, `multiple occurrences`, `Message … not found in the measurement`, `Unfinalised file …`, `exceeds file limit`, `Error during CAN logging processing`, `Wrong signal data block reference … for VLSD channel`.
- Unexpectedly short samples (`sig.samples.shape == (0,)` or much smaller than master).

## Core mental model (memorize these 5 facts)

1. **`MDF` is a facade**; everything happens in `self._mdf` which is `MDF2`/`MDF3`/`MDF4`. `get_can_signal`, `get_lin_signal`, `extract_bus_logging` only work on MDF4.
2. Name resolution goes through **`ChannelsDB`** (populated during `_read_channels`) → **`_validate_channel_selection`** (in `mdf_common.py`) → raises either `not found` or `multiple occurrences`. `use_display_names`, `remove_source_from_channel_names`, and `raise_on_multiple_occurrences` directly change this step.
3. The data path is **`.get → _get_scalar|_get_structure|_get_array → _load_data → cutils`**. `_load_data` walks `DataBlockInfo` (DT/DV/DI/DZ, DL/HL, LD), decompresses DZ, and yields `Fragment`s.
4. **Invalidation bits are destructive by default**: in `_get_scalar`, `vals = vals[~invalidation_array]` — a signal whose invalidation bit is always 1 comes back with **zero samples** and no error. The escape hatch is `ignore_invalidation_bits=True`.
5. **Bus signals (CAN/LIN) are not in `channels_db` unless a DBC/ARXML is attached to the `CAN_DataFrame` channel's `##AT`**. Without an attachment, only `CAN_DataFrame.*` raw channels exist until the user calls `extract_bus_logging(...)` or `get_can_signal(name, database=…)`.

## Diagnostic workflow (use in order)

When a user shares a failing script + output, follow this:

```
Diagnostic checklist (copy into your scratch):
- [ ] 1. File version → mdf.version  (v3 vs v4 — rules out get_can_signal on v3)
- [ ] 2. Is there a loader filter? (channels=[...] on MDF())  → see playbook "A2"
- [ ] 3. Scan stdout for: "Unfinalised", "exceeds file limit", "is truncated",
       "Error during CAN logging"   → playbook "B4/B5/A3/B6"
- [ ] 4. What's the error class?
        - "channel X not found"           → playbook §A
        - "multiple occurrences"          → playbook A6
        - "Message … not found"           → playbook A4 (bus logging)
        - "Wrong signal data block ref"   → playbook B2 (VLSD)
        - no error, len(samples)==0       → playbook B1 (invalidation)
- [ ] 5. Confirm hypothesis by asking user to print:
        - mdf.version, mdf.channels_db.keys() (subset), mdf.attachments,
          mdf.bus_logging_map, mdf.info() for the suspect group
- [ ] 6. Prescribe the smallest-change fix (see "Escalation knobs" below).
```

Then cross-reference:

- **Architecture / read-pipeline details** → read [reference.md](reference.md)
- **Failure-mode catalog (A/B/C/D table, worked examples)** → read [playbook.md](playbook.md)
- **Block IDs, flags, struct sizes for reading logs** → read [format.md](format.md)

## Escalation knobs (suggest in this order)

```python
from asammdf import MDF

mdf = MDF(path)
# 1. Baseline — what's the actual error?
sig = mdf.get(name)

# 2. Invalidation wipe? (most common silent-empty cause)
sig = mdf.get(name, ignore_invalidation_bits=True)

# 3. Ambiguous name?
mdf = MDF(path, raise_on_multiple_occurrences=False)
# or
print(mdf.whereis(name))   # {name: [(group, index, source_name, source_path, acq_name), ...]}
sig = mdf.get(name, group=<group>, index=<index>)

# 4. DBC-decoded CAN/LIN name missing?
mdf = MDF(path).extract_bus_logging({"CAN": [("vehicle.dbc", 0)]})
# or on-the-fly:
sig = mdf.get_can_signal(name, database="vehicle.dbc")

# 5. Conversion hiding the real values?
sig = mdf.get(name, raw=True)

# 6. Discovery filter excluded it?
# Ensure MDF() was NOT called with channels=[…] — that's a loader filter.

# 7. Truncated file — fail loudly instead of silent skip
mdf = MDF(path, raise_on_incomplete_blocks=True)
```

## Key code anchors (in this repo)

When in doubt, read these exact regions — the reference files point to them:

- `src/asammdf/mdf.py` → `MDF.__init__` (1–450), `configure` (450–809), `whereis`/`search` (6274–6523), `extract_bus_logging` (6000–6117), `get_can_signal`/`get_lin_signal`/`get_bus_signal` delegation (1776–1840)
- `src/asammdf/blocks/mdf_common.py` → `_validate_channel_selection` (150–292) — THE name→index resolver
- `src/asammdf/blocks/mdf_v4.py` → `_check_finalised` (443), `_read_channels` (~700–805), `_load_data` (1437), `_get_data_blocks_info` (1968), `get_invalidation_bits` (2744), `_filter_occurrences` (2706), `get` overloads + impl (7095–7644), `_get_structure` (7740), `_get_array` (8058), `_get_scalar` (8455), `included_channels` (9193), `get_bus_signal`/`get_can_signal`/`get_lin_signal` (9793/9859/10132), `_finalize` (11964), `_sort` (12116), `_process_bus_logging`/`_process_can_logging`/`_process_lin_logging` (12446/12475/12734)
- `src/asammdf/blocks/v4_constants.py` → all flags (`FLAG_CN_*`, `FLAG_CG_*`, `FLAG_UNFIN_*`, `FLAG_DL_*`, `DZ_BLOCK_*`) and channel/conversion/bus/event type ints
- `src/asammdf/blocks/v4_blocks.py` → `Channel` (~2190), `ChannelGroup`, `FileIdentificationBlock`, `HeaderBlock`, `DataBlock`, `DataList`, `HeaderList`, `DataZippedBlock`, `GuardBlock`, `handle_incomplete_block`
- `src/asammdf/blocks/utils.py` → `ChannelsDB` (~1069), `UniqueDB` (~1146), `extract_display_names` (~419), `extract_encryption_information` (~447), `handle_incomplete_block` (~1941)
- `src/asammdf/blocks/bus_logging_utils.py` → `extract_mux`, J1939 / multiplex decoding
- `src/asammdf/blocks/options.py` → `GLOBAL_OPTIONS`, `set_global_option`, `get_global_option`
- `src/asammdf/blocks/cutils.pyi` → C fast-path signatures: `extract`, `get_channel_raw_bytes`, `get_invalidation_bits_array`, `sort_data_block`

## When the user asks for a specific artifact

- "Why is `get('X')` empty?" → playbook §B (B1 for invalidation, B2 for VLSD, B3 for fragment slicing, B4 for cycles_nr=0, B7 for truncation).
- "Why can't I find my CAN signal?" → playbook §A4 + the bus-logging section in reference.md.
- "What does `Unfinalised file …` mean?" → reference.md §Finalization & sorting; playbook B4/B5.
- "Why do I get `multiple occurrences`?" → playbook A6.
- "What is a VLSD channel and why is the string empty?" → reference.md §VLSD + playbook B2/B10.

## Do not

- Do not assume the file is corrupt just because samples are empty — invalidation is 10× more common than corruption.
- Do not suggest re-saving with `compression=…` as a fix for missing signals — compression affects writing, not reading.
- Do not recommend `raise_on_incomplete_blocks=True` as a permanent setting in production; it's a diagnostic tool.
- Do not tell the user to edit the MF4 manually; finalization / VLSD repair belongs to the logger tool that produced the file.

## Additional resources

- [reference.md](reference.md) — full architecture, read pipeline, kwargs semantics, bus logging lifecycle, arrays, compositions, masters.
- [playbook.md](playbook.md) — complete A/B/C/D failure-mode catalog with error fingerprints and worked examples.
- [format.md](format.md) — MDF4 binary block IDs, flag bitmasks, struct sizes — everything needed to read `info()` output and log messages.
