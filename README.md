# Panasonic Lumix DMC-GF3 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (6,634 functions / 265,156 lines of C)** for the **Panasonic Lumix DMC-GF3** (Micro Four Thirds, Venus Engine FHD (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD `encMode=2` Encryption Verified Bit-for-Bit**:
  - Block cipher: **AES-128-CBC** (per-model 128-bit key, 16-byte IV at `@0x080..0x08F`).
  - MD5 verified (`@0x040`): `a3b958bf338888db5ef2beacd399c5ef`.
  - Roundtrip verified: `SHA-256 = 5c7b235d5b55c95d8e6a6db1b24dd2f4013bc46e611aa1bf38b60ee45b875124`.
- **Full C Decompilation Included (`decompiled/gf3_program_all.c`)**:
  - `00_program.bin` mapped at exact SDRAM execution base **`0x40000000`** (`mn10300:LE:32:default`).
  - **6,634 functions** decompiled (**99.92% clean**, **265,156 lines of C**, ~6.21 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 2 Partitions Extracted (`decrypted_partitions/`)** (`00_program.bin` + `01_eep.bin`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/gf3_program_all.c` | Full Ghidra 12.2 C decompilation of `00_program.bin` (`@0x40000000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 2 extracted partitions + `partitions.json` |
| `GF3__V12.bin` / `GF3__V12_DECRYPTED.bin` | Official & decrypted v1.20 firmware images |
| `GF3_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info GF3__V12.bin
node lumix_fw_tool.mjs decrypt GF3__V12.bin GF3__V12_DECRYPTED.bin
node lumix_fw_tool.mjs scan GF3__V12_DECRYPTED.bin
node lumix_fw_tool.mjs unpack GF3__V12_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack GF3__V12_DECRYPTED.bin decrypted_partitions GF3_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt GF3_MOD_DEC.bin GF3_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/00_program.bin gf3_program.elf auto
```
