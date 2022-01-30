# TIPI and TI-99/4A software incompatibilities

TIPI is about getting away from DISK images. As such it doesn't support sector io, since there is no disk to layout as sectors. And I am unwilling to mock that up for the implemented TIFILES / FIAD system.

They may be other compatibility issues besides sector IO. And we should catalog them so they can be prioritized or at least avoided.

## Known Issues:

| Title | Usable | Issue, Notes or Workaround |
| --- | --- | --- |
| INFOCOM games on whtech | Yes | workaround, run EA5 PROGRAM directly, skipping the XB LOAD program. |
| PLATO | No | requires disk image support |
| TI-Forth | No | requires disk image support |
| Myarc Disk Manager 5 | No | Only designed for Myarc disk controller anyway... |
| Disk Manager II | No | Only designed for TI Disk Memory System anyway. ( TI Floppy Disk Controller ) |
| fb-Forth | Yes | TI-Forth block routines require disk image support. CAT routine requires sector io of FIAD |
| TI Artist Plus | Yes | 'Index' or directory cataloging uses Sector IO. Working with files by name works fine. |
| DM2K | Yes | Can browse directories and launch programs on TIPI. devicename, but cannot manage files. Use DSK0. or mapped drives for file management |
| Diskassembler (MDOS) | No | uses direct-input to read from file that hasn't been closed/written to filesystem yet, issue filed, it is fixable |

