# File Naming Rules

TIPI strays a little bit from legacy disk controllers and Classic99 even.

TIPI presents the files on a linux based host filesystem to the 
TI-99/4A in a consistent and enabling manner.

## Rules

* '.' is device and directory separator, and is mapped to '/' on the host filesystem.
* Long file names are supported.
* Device, directory, and file names are case-sensitive.
* '/' and '\\' are mapped to '.' on the host file system.
* '#?' is a wildcard expression.

The name of the TIFILES file on the host filesystem is used by TIPI. Any embedded filename is ignored. This allows renaming files from your adjacent PC without repercussions or special tools.

Unix supports pretty much any filesystem character, except the slashes. If you have a file that needs to be named with a slash or backslash, then on the host filesystem name it with a '.' period. When the file is listed, the '.' will be translated back to a '/'. However, when requesting a file by name from the TI, the backslash will be converted to a '.' and be found.

## Long names

If the host file name is longer than 10 characters, TIPI will allow access using a shortened name. This is a composition of the first 6 characters of the original name, followed by a '`' backquote character, followed by a RADIX36 encoding of a crc15 of the original filename. The shortened name for the file can be observed when cataloging a directory from the TI, or from the webui. 

If the TI application allows it, the full name can still be used with TIPI. 

## Case sensitive

The TI-99/4(A) Floppy Disk Controller provides a case sensitive filesystem. Since the TI-99/4 did not have the means to enter lowercase letters, Texas Instruments recommended in a few addendums, that users should avoid using lowercase names. 

The TIPI host filesystem is also case sensitive. This differs from Classic99, where TIFILES are hosted on a case-insensitive windows filesystem. 

Many programmers in the past, have restricted the entry of lowercase letters when prompting for file names. You will have to rename your lowercase files to be uppercase if you need them to be compatible with those programs.

This is all true for directory names as well. 

All tipi device names are upppercase. 

## Wildcards `#?`

When TIPI matches a wildcard expression, it sorts all the items that match by name, and selects the first appropriate item. Each `#?` in the filepath expression matches any characters in the name of a directory or file. The wildcard expression does not span directory separators.

When finding a match against a directory name, it will ignore files that would otherwise match the directory wildcard expression.

If the operation using the wildcarded filename is a PROGRAM image LOAD, then TIPI will match against the first file that is a PROGRAM image, or convertable native file, ignoring directories and other types of files that might otherwise have matched by name.

The wildcard expression may be used in multiple directory portions and the filename portion of the filepath in the same filepath.

Note, when using a wildcard on an EA5 filename you must include the last letter of the filename explicitly for the EA5 loader to process multi-file memory images. EA5 loaders increment the last character in the previous filename to load the next segment of the memory image.

