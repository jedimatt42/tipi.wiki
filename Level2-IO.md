
# Level 2 Subroutines

TIPI generally uses the same level 2 subroutine names as the TI floppy controller.

0x12 through 0x1A

TIPI does not support >10 (sector read/write) or >11 (format) as TIPI does not 
require 'disk copying' or formatting.

It is true that reading the directory by sector IO is faster than the TI CATALOG
file method, but this is a none-standard approach that is error prone when
introducing hardware with less limitations.

TIPI supports the directory management patterns established by Myarc.

## Unit numbers:

Level 2 IO refers to files by the single digit unit number, and the 10 character
filename. Long filenames will have to use the TIPI provided shortened form.

| Device | Unit # |
| ------ | ------ |
| TIPI   | 0      |
| DSK0   | 0      |
| DSK1   | 1      |
| DSK2   | 2      |
| DSK3   | 3      |
| DSK4   | 4      |

Note, TIPI, DSK0, and DSK4 all point to the same part of the TIPI filesystem, 
although current directory path settings are maintained for each unit number.

## Supported routines

* \>12 - set file protection state
* \>13 - file rename
* \>14 - direct block input
* \>15 - direct block output
* \>16 - If crubase is >1100 (same as floppy controller) then manipulate the VDP stack
        floppy controller buffers.
* \>17 - set directory path
* \>18 - create directory
* \>19 - delete directory
* \>1A - rename directory