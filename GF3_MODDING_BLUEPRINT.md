# Panasonic Lumix DMC-GF3 - Reverse Engineering & Modding Blueprint

- **Firmware**: `GF3__V12.bin` (v1.20, 15599104 bytes)
- **MD5 (@0x040)**: `a3b958bf338888db5ef2beacd399c5ef` (verified)
- **SHA-256 roundtrip**: `5c7b235d5b55c95d8e6a6db1b24dd2f4013bc46e611aa1bf38b60ee45b875124`
- **SDRAM VMA**: `0x40000000`
- **Ghidra 12.2 C**: **6 634 functions** (99.92% clean, 265 156 lines, 6.21 MB)

## Partitions (2)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `program` | `0x600` | `0xe80000` (14848 KB) | `0x00000000` |
| `01` | `eep` | `0xe80600` | `0x60000` (384 KB) | `0x00fa0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: GF3 v1.20 ===
Partitions: 2
Program VMA (detected): 0x40000000
Free Code Cave (0xFF) : 0xe7f8c2..0xe7ffff (1.8 KB)
  DMC-          -> 0x230f68:"DMC-GF1"
  .upd          -> 0xa2f4c1:"{a:\\%s.upd", 0xa2f4cc:"a:\\%se.upd"
  .AHX          -> 0x21c6b6:"A:\\GF3.AHX", 0x21c6c2:"A:\\GF3E.AHX"
  FIRMWARE.BIN  -> 0x2406fd:"B:\\FIRMWARE.BIN", 0x24070d:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x2406df:"@B:\\ROMDATA.BIN", 0x2406ee:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x21a45f:"@B:\\SETUP.ADJ", 0x21a46d:"A:\\SETUP.ADJ"
  .RW2          -> 0x20ee74:".RW2", 0x2455ab:".RW2", 0x245a5a:".RW2"
  .RAW          -> 0x20ee7a:".RAW", 0x2455b1:".RAW", 0x245a60:".RAW"
  AVCHD         -> 0x59d124:"PRIVATE\\AVCHD\\BDMV\\STREAM\\", 0xa13451:"Lumix.AVCHD.DSC.", 0xa1365c:"{AVCHD_ROOT"
```
