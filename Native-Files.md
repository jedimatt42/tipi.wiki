# Native OS Files

TIPI typically looks for files to be in TIFILES format. However, there are features built into TIPI that allow read and sometimes write access to native os files.

## Text files

If a host os file is named ending in .txt, .TXT, .xb, .XB, .tb, .TB, .bas, .BAS, .b99, or .B99, then TIPI will allow opening and reading the file as DISPLAY VARIABLE 80.

## BASIC / XB source files

If a host os file is named ending in .xb, .XB, .tb, .TB, .bas, .BAS, .b99, or .B99, then TIPI will allow loading the file as a PROGRAM IMAGE file even though it is ascii text. It will be converted to BASIC bytecode by xbas99 and in the case of .tb or .TB files it will first be pre-processed by Tidbit.

If a program image is saved on TIPI and the name used ends in /xb, /XB, /bas, /BAS, /b99, or /B99, then the file will be saved as a ascii text file as well.

## Other

Files with none of the above name patterns will appear to the TI-99/4A as DISPLAY FIXED 128 files. The final record will be padded with 0 when read. 

## Classic99 ?W, and ?X support

Classic99 introduces an option to modify when native files are written. Some of that is supported by TIPI.

### ?W - write text

example path name:

`TIPI.?W.SOMEDIR.SOMEFILE` 

This will create a file on the `TIPI.` drive in the `SOMEDIR` directory named `SOMEFILE`. The file will not have the TIFILES header. Each record will be written as a single line to the file. This is only valid for files opened in DISPLAY mode (not INTERNAL). If the file is of FIXED record length then the lines will be padded (with spaces `0x20` in TI BASIC). 

By default, the end-of-line character used when writing files in this mode is MS Windows CR + LF format. If you want Unix end of line, see the HOST_EOL setting in [PI.CONFIG](PI.CONFIG)

### ?X - force headerless

example path name:

`TIPI.?X.SOMEDIR.SOMEFILE`

This will write the file without encapsulating in a TIFILES format FIAD. With this, records will be written as provided to the file. No end-of-line is automatically appended. It is then possible to create binary file formats for other platforms.

## References

For details on xbas99, see the xdt99 suite: https://github.com/endlos99/xdt99

For details on Tidbit, see https://github.com/dnotq/tidbit
