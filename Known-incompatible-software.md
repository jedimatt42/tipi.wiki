# TIPI and TI-99/4A software incompatibilities

TIPI is about getting away from DISK images. As such it doesn't support sector io, since there is no disk to layout as sectors. And I am unwilling to mock that up for the implemented TIFILES / FIAD system.

They may be other compatibility issues besides sector IO. And we should catalog them so they can be prioritized or at least avoided.

## Known Issues:

### No Sector IO

* INFOCOM games on whtech : workaround, run EA5 PROGRAM directly, skipping the XB LOAD program.
* PLATO : requires disk image support
* TI-Forth : requires disk image support
* fb-Forth : TI-Forth block routines require disk image support. CAT routine requires sector io of FIAD
* Myarc Disk Manager 5 : Only designed for Myarc disk controller anyway...
* Disk Manager II : Only designed for TI Disk Memory System anyway. ( TI Floppy Disk Controller )

### Other? 