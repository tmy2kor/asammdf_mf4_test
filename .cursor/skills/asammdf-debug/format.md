# MDF4 binary layout reference

All constants taken from `src/asammdf/blocks/v4_constants.py` and `v4_blocks.py`. Use this file to interpret `mdf.info()` output, log messages, and block addresses in stack traces.

## Block identifiers

Every 64-bit block starts with an 8-byte ASCII identifier followed by 4 reserved bytes, 8-byte length, 8-byte link count.

| ID | Meaning |
|---|---|
| `##IDBLOCK` | File identification (first 64 bytes; not COMMON layout) |
| `##HDBLOCK` | Header — attachments, events, file history, first DG |
| `##FHBLOCK` | File history entry (linked list) |
| `##ATBLOCK` | Attachment (embedded file: DBC, ARXML, LDF, binary) |
| `##EVBLOCK` | Event |
| `##DGBLOCK` | Data group (owns one DT block chain) |
| `##CGBLOCK` | Channel group (record definition, one or more per DG) |
| `##CNBLOCK` | Channel |
| `##CCBLOCK` | Conversion |
| `##CABLOCK` | Channel array (axes, sizes, ref channels) |
| `##SIBLOCK` | Source information |
| `##TXBLOCK` | Plain text |
| `##MDBLOCK` | Metadata (XML) |
| `##DTBLOCK` | Data — records, row-major |
| `##DVBLOCK` | Data values (column storage, ≥4.20) |
| `##DIBLOCK` | Data invalidation (column storage) |
| `##SDBLOCK` | Signal data (VLSD payload) |
| `##DLBLOCK` | Data list (chain of DT/DV/DI/SD blocks) |
| `##HLBLOCK` | Header list (wraps compressed DL) |
| `##LDBLOCK` | List data (column storage, ≥4.20) |
| `##DZBLOCK` | Compressed block (DEFLATE or transposed DEFLATE) |
| `##SRBLOCK` | Sample reduction |
| `##GDBLOCK` | Guard block (padding) |

## Channel type codes (`CN.channel_type`)

```python
CHANNEL_TYPE_VALUE           = 0   # ordinary scalar
CHANNEL_TYPE_VLSD            = 1   # variable-length; offsets into ##SD
CHANNEL_TYPE_MASTER          = 2   # time/angle/distance master
CHANNEL_TYPE_VIRTUAL_MASTER  = 3   # virtual master (arange)
CHANNEL_TYPE_SYNC            = 4
CHANNEL_TYPE_MLSD            = 5   # max-length-sample-data (rare)
CHANNEL_TYPE_VIRTUAL         = 6   # virtual scalar

VIRTUAL_TYPES = {3, 6}
```

## Data type codes (`CN.data_type`)

```python
DATA_TYPE_UNSIGNED_INTEL     = 0
DATA_TYPE_UNSIGNED_MOTOROLA  = 1
DATA_TYPE_SIGNED_INTEL       = 2
DATA_TYPE_SIGNED_MOTOROLA    = 3
DATA_TYPE_REAL_INTEL         = 4
DATA_TYPE_REAL_MOTOROLA      = 5
DATA_TYPE_STRING_LATIN_1     = 6
DATA_TYPE_STRING_UTF_8       = 7
DATA_TYPE_STRING_UTF_16_LE   = 8
DATA_TYPE_STRING_UTF_16_BE   = 9
DATA_TYPE_BYTEARRAY          = 10
DATA_TYPE_MIME_SAMPLE        = 11
DATA_TYPE_MIME_STREAM        = 12
DATA_TYPE_CANOPEN_DATE       = 13
DATA_TYPE_CANOPEN_TIME       = 14
DATA_TYPE_COMPLEX_INTEL      = 15
DATA_TYPE_COMPLEX_MOTOROLA   = 16

SIGNED_INT = {DATA_TYPE_SIGNED_INTEL, DATA_TYPE_SIGNED_MOTOROLA}
FLOATS     = {DATA_TYPE_REAL_INTEL, DATA_TYPE_REAL_MOTOROLA,
              DATA_TYPE_COMPLEX_INTEL, DATA_TYPE_COMPLEX_MOTOROLA}
STRING_TYPES = {6, 7, 8, 9}
```

## Conversion type codes (`CC.conversion_type`)

```python
CONVERSION_TYPE_NON         = 0
CONVERSION_TYPE_LIN         = 1    # linear y = a + b*x
CONVERSION_TYPE_RAT         = 2    # rational (a + b*x + c*x^2) / (d + e*x + f*x^2)
CONVERSION_TYPE_ALG         = 3    # algebraic formula (text)
CONVERSION_TYPE_TABI        = 4    # tabular, interpolated
CONVERSION_TYPE_TAB         = 5    # tabular, lookup
CONVERSION_TYPE_RTAB        = 6    # range tabular
CONVERSION_TYPE_TABX        = 7    # value to text
CONVERSION_TYPE_RTABX       = 8    # value range to text
CONVERSION_TYPE_TTAB        = 9    # text to value
CONVERSION_TYPE_TRANS       = 10   # text translation (text to text)
CONVERSION_TYPE_BITFIELD    = 11
```

## Source type codes (`SI.source_type`)

```python
SOURCE_OTHER     = 0
SOURCE_ECU       = 1
SOURCE_BUS       = 2
SOURCE_IO        = 3
SOURCE_TOOL      = 4
SOURCE_USER      = 5
```

## Bus type codes (`SI.bus_type`)

```python
BUS_TYPE_NONE       = 0
BUS_TYPE_OTHER      = 1
BUS_TYPE_CAN        = 2
BUS_TYPE_LIN        = 3
BUS_TYPE_MOST       = 4
BUS_TYPE_FLEXRAY    = 5
BUS_TYPE_K_LINE     = 6
BUS_TYPE_ETHERNET   = 7
BUS_TYPE_USB        = 8
BUS_TYPE_CAN_FD     = 9
```

## Critical flags

### `CN.flags` — channel flags

```python
FLAG_CN_ALL_INVALID            = 0x001
FLAG_CN_INVALIDATION_PRESENT   = 0x002
FLAG_CN_PRECISION              = 0x004
FLAG_CN_VAL_RANGE_OK           = 0x008
FLAG_CN_LIMIT_RANGE_OK         = 0x010
FLAG_CN_EXTENDED_LIMIT_RANGE_OK= 0x020
FLAG_CN_DISCRETE               = 0x040
FLAG_CN_CALIBRATION            = 0x080
FLAG_CN_CALCULATED             = 0x100
FLAG_CN_VIRTUAL                = 0x200
FLAG_CN_BUS_EVENT              = 0x400
FLAG_CN_MONOTONIC              = 0x800
FLAG_CN_DEFAULT_X              = 0x1000
FLAG_CN_EVENT_SIGNAL           = 0x2000
FLAG_CN_VLSD                   = 0x4000
```

Decoding `channel_invalidation_present`:

```python
channel_invalidation_present = (not self._ignore_invalidation_bits) and channel.flags & (
    FLAG_CN_ALL_INVALID | FLAG_CN_INVALIDATION_PRESENT
)   # i.e., flags & 0x03
```

### `CG.flags` — channel group flags

```python
FLAG_CG_VLSD             = 0x01   # this CG holds VLSD payload records
FLAG_CG_BUS_EVENT        = 0x02   # bus-logged CG (CAN_DataFrame / LIN_Frame)
FLAG_CG_PLAIN_BUS_EVENT  = 0x04   # plain bus event (one CG per message, pre-decoded)
FLAG_CG_REMOTE_MASTER    = 0x08   # uses master from another CG (v4.20+)
FLAG_CG_EVENT_SIGNAL     = 0x10
```

### `DL.flags` — data list flags

```python
FLAG_DL_EQUAL_LENGTH     = 0x01   # (canon. spelled EQUAL_LENGHT in code)
FLAG_DL_TIME_VALUES      = 0x02
FLAG_DL_ANGLE_VALUES     = 0x04
FLAG_DL_DISTANCE_VALUES  = 0x08
```

### `AT.flags` — attachment flags

```python
FLAG_AT_EMBEDDED         = 0x01
FLAG_AT_COMPRESSED       = 0x02
FLAG_AT_MD5_VALID        = 0x04
```

If `FLAG_AT_COMPRESSED` is set, the payload is DEFLATE-compressed; `extract_attachment` decompresses. Encryption is orthogonal and lives in the `mime` string, not in flags — see `extract_encryption_information`.

### `ID.unfinalized_standard_flags` — file-level unfinalised flags

```python
FLAG_UNFIN_UPDATE_CG_COUNTER        = 0x01  # cycle_nr of CG/CA blocks stale
FLAG_UNFIN_UPDATE_SR_COUNTER        = 0x02  # cycle_nr of SR blocks stale
FLAG_UNFIN_UPDATE_LAST_DT_LENGTH    = 0x04  # block_len of last DT block stale
FLAG_UNFIN_UPDATE_LAST_RD_LENGTH    = 0x08  # block_len of last RD block stale
FLAG_UNFIN_UPDATE_LAST_DL           = 0x10  # last DL block links stale
FLAG_UNFIN_UPDATE_VLSD_BYTES        = 0x20  # cg_data_bytes / cg_inval_bytes of VLSD CG stale
FLAG_UNFIN_UPDATE_VLSD_OFFSETS      = 0x40  # VLSD offset channel values stale
```

`_finalize` only repairs `0x10` and `0x04`. The others are cleared in the ID block tag (`b"MDF     "`) without actual repair.

### `DZ.zip_type` — compression type

```python
DZ_BLOCK_DEFLATE             = 0
DZ_BLOCK_TRANSPOSED_DEFLATE  = 1
# (asammdf also supports non-standard types internally: zstd, lz4)
```

For transposed DEFLATE, `param` is the column count; asammdf un-transposes after decompression.

## Block sizes (bytes, COMMON-layout blocks)

```
COMMON prefix                     24  (id 4 + reserved 4 + length 8 + links_nr 8)

ID_BLOCK_SIZE                     64  (not COMMON layout — fixed 64 bytes)
HD_BLOCK_SIZE                    104
FH_BLOCK_SIZE                     56
AT_BLOCK_SIZE                     96
EV_BLOCK_SIZE                    120
DG_BLOCK_SIZE                     64
CG_BLOCK_SIZE                    104
CG_RM_BLOCK_SIZE                 112  (with FLAG_CG_REMOTE_MASTER → +1 link)
CN_BLOCK_SIZE                    160
CN_SINGLE_ATTACHMENT_BLOCK_SIZE  168  (with FLAG_CN_SINGLE_ATTACHMENT → +1 link)
CC_BLOCK_SIZE                     88  (+ parameter bytes)
CA_BLOCK_SIZE                     48  (+ axes)
SI_BLOCK_SIZE                     56
DT_BLOCK_SIZE                     24  (header only; payload follows)
DV_BLOCK_SIZE                     24
DI_BLOCK_SIZE                     24
SD_BLOCK_SIZE                     24
DL_BLOCK_SIZE                     variable (depends on links_nr and flags)
HL_BLOCK_SIZE                     40
LD_BLOCK_SIZE                     variable
DZ_BLOCK_SIZE (header only)       48
DZ_COMMON_SIZE                    48
TX_BLOCK_SIZE                     24  (+ utf-8 text)
MD_BLOCK_SIZE                     24  (+ utf-8 XML)
```

## Record layout

A record in a row-major (`##DT`) data stream has this layout when `CG.invalidation_bytes_nr > 0`:

```
+-------------------- CG.samples_byte_nr + CG.invalidation_bytes_nr ---------------------+
| sample bytes                                    | invalidation bytes                   |
| byte_offset 0 …                                 | sample_bytes_nr … +inv_bytes_nr      |
+--------------------------------------------------+--------------------------------------+
```

A channel is located by `CN.byte_offset` (within the sample region) and `CN.bit_offset` + `CN.bit_count`.

For column storage (v4.20+ with `LD` block), sample bytes are in `##DV` and invalidation bits are in `##DI` — separate streams. `group.uses_ld == True` in that case.

## Invalidation bit extraction (C-level)

`cutils.get_invalidation_bits_array(inv_bytes, inv_bytes_nr, pos, count, one_piece)`:

- `inv_bytes` is the concatenation of `invalidation_bytes_nr` bytes per record.
- `pos` is the bit position across all invalidation bits (not within a single byte).
- Returns a `bool` array, `True == invalid`, or `None` if all zero (optimisation).

Byte containing bit `pos`: `pos // 8`. Bit within that byte: `pos % 8`, LSB-first.

## Text-field parsing

`MDBLOCK` XML for a `CN` may contain:

```xml
<CNcomment>
  <TX>Free-form description</TX>
  <names>
    <display>DBC_Name_1</display>
    <display>DBC_Name_2</display>
  </names>
  <linker_address>…</linker_address>
  <address_byte_count>…</address_byte_count>
</CNcomment>
```

`extract_display_names` (in `utils.py`) picks out `<display>` elements and returns a dict mapping display name → default kind. These names go into `channels_db` when `use_display_names=True`.

`extract_encryption_information` parses the `mime` string of an attachment for `encryption=<algo>` and related parameters; it's used to decide whether a password is needed.

## Read logs — substrings to grep for

| Substring | Meaning |
|---|---|
| `Unfinalised file` | `_check_finalised` found any `FLAG_UNFIN_*` |
| `Update of cycle counters for CG/CA blocks required` | 0x01 |
| `Update of cycle counters for SR blocks required` | 0x02 |
| `Update of length for last DT block required` | 0x04 |
| `Update of length for last RD block required` | 0x08 |
| `Update of last DL block in each chained list of DL blocks required` | 0x10 |
| `Update of cg_data_bytes and cg_inval_bytes in VLSD CG block required` | 0x20 |
| `Update of offset values for VLSD channel required` | 0x40 |
| `Attempting finalization of <path>` | `_finalize` starting |
| `exceeds file limit` | `handle_incomplete_block`: block claims to go past EOF |
| `is truncated` | `handle_incomplete_block`: payload shorter than declared length |
| `Error during CAN logging processing` | `_process_can_logging` caught an exception |
| `Error during LIN logging processing` | `_process_lin_logging` caught an exception |
| `Wrong signal data block reference` | VLSD SD block missing or wrong |
| `failed to load database` | canmatrix rejected the DBC/ARXML |
| `Expected .dbc or .arxml file as CAN channel attachment` | wrong suffix on attached DBC |

## `info()` structure

```python
mdf.info() → dict with keys:
  "name", "version", "groups" (int),
  "group <i>" → {
      "cycles_nr", "samples_byte_nr", "invalidation_bytes_nr",
      "flags" (CG flags), "data_location", "record_id",
      "channels_count",
      "channel <j>" → {
          "name", "type" (channel_type), "data_type",
          "bit_count", "bit_offset", "byte_offset",
          "flags" (CN flags), "pos_invalidation_bit",
          "unit", "comment",
          "conversion", "source" (if present)
      }
  }
```

Inspect this for any CG suspected of trouble — `cycles_nr == 0` with non-empty data location screams unfinalised.
