# Panasonic Lumix DMC-GF1 - Reverse Engineering & Modding Blueprint

- **Firmware**: `GF1__122.bin` (v1.22, 8912930 bytes)
- **MD5**: `179682fb49dcabc5ea1de4ebba686c1c` (verified)
- **SHA-256**: `c100997454c731a79c22995376ef893af01c5fd562bfc15527b4bda02681b9b3`
- **SDRAM VMA**: `0x40000000`
- **Ghidra 12.2 C**: **5,522 functions** (99.95% clean, 211,857 lines, 4.91 MB)

## Partitions (1)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `raw_firmware` | `0x0` | `0x880022` (8704 KB) | `0x40000000` |

## X-Ray Scan

```text
Raw plaintext MN103S firmware image (no UPD container wrapper).
```
