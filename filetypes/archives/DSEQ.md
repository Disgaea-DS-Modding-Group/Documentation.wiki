**DSEQ Archive Format**  
*Specification for DSEQ (`.msnd`) archives used by Nippon Ichi Software in Disgaea DS* 
## Overview

The **DSEQ** format is a custom archive format made by Nippon Ichi Software that bundles Nintendo DS music related data into a single file. It contains exactly three sequential binary chunks:

- **[[SSEQ]]** (Sequence data)
- **[[SBNK]]** (Sound bank)
- **[[SWAR]]** (Wave archive)

The format starts with a fixed-size header, followed by the raw data of each chunk.

## File Structure

```
Offset  Size    Type        Description
------  ----    ----        -----------
0x00    4       char[4]     Magic "DSEQ"
0x04    12      uint8[12]   Reserved (always zero)
0x10    4       uint32      SSEQ offset + 0x10
0x14    4       uint32      SBNK offset
0x18    4       uint32      SWAR offset
0x1C    4       uint32      Reserved (zero)
0x20    4       uint32      SSEQ size
0x24    4       uint32      SBNK size
0x28    4       uint32      SWAR size
0x2C    4       uint32      Unknown?
```

Total header size: **0x30 (48 bytes)**

## Notes

- All offsets are relative to the beginning of the file.
- `SSEQ offset + 0x10` is used at 0x10 (not the raw offset). Subtract 0x10 to get the actual SSEQ start.
- All chunk sizes are in bytes.
- `SWAR` size is a 64-bit value split into two 32-bit little-endian values.
- Immediately after the header (at offset 0x30), the SSEQ chunk begins.

## Chunk Order

The order is fixed:

1. [[SSEQ]]
2. [[SBNK]]
3. [[SWAR]]

Each chunk is placed immediately after the previous one.