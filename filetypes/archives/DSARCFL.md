**DSARC FL Archive Format**  
*Specification for DSARC FL `.dat` archives used by Nippon Ichi Software in Disgaea DS*  
## Overview  
The **DSARC FL** archive is a custom container format designed to bundle multiple audio, music, and sound effect files into a single `.dat` archive.

- **Magic**: ASCII string `DSARC FL` (8 bytes)
- **Version**: 32-bit unsigned integer (little-endian)
- **Entry Count**: 32-bit unsigned integer (little-endian)
- **Header Size**: 16 bytes (magic + count + version)
- **Name Field Size**: 40 bytes per entry (UTF-8, null-padded)
- **Entry Info Size**: 8 bytes per entry (size + offset)

---

## File Layout  
```
+----------------------+   <-- offset 0
| Magic (8 bytes)      |       "DSARC FL"
+----------------------+   <-- offset 8
| Count (4 bytes)      |       Number of entries (uint32 LE)
+----------------------+   <-- offset 12
| Version (4 bytes)    |       Format version (uint32 LE)
+----------------------+   <-- offset 16 (HEADER_SIZE)
| Entry Table ...      |       count * (40 + 8) bytes
+----------------------+   <-- data start
| File Data Section... |
+----------------------+   <-- EOF
```

## Header  
| Offset | Length | Type    | Description                                |
| ------ | ------ | ------- | ------------------------------------------ |
| 0x00   | 8      | char[8] | Magic identifier                            |
| 0x08   | 4      | u32     | Number of entries (little-endian)          |
| 0x0C   | 4      | u32     | Archive version (little-endian), currently 1|

## Entry Table  
Each entry consists of:  
1. **Name** — UTF-8 file path (POSIX style), null-terminated/padded (40 bytes).  
2. **File Size** — Size of the file in bytes (4 bytes, little-endian).  
3. **Data Offset** — Absolute offset of file data from start of archive (4 bytes, little-endian).  

| Field       | Length | Type    | Description                                       |
| ----------- | ------ | ------- | ------------------------------------------------- |
| Name        | 40     | char[40]| Null-padded UTF-8 relative file path              |
| File Size   | 4      | u32     | Data length in bytes                              |
| Data Offset | 4      | u32     | Byte offset to file data (from start of archive) |

## Data Section  
File data is concatenated immediately after the entry table, in the same order as table entries.  