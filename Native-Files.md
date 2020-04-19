# Native OS Files

TIPI typically looks for files to be in TIFILES format. However, there are features built into TIPI that allow read and sometimes write access to native os files.

# Text files

If a host os file is named ending in .txt, .TXT, .xb, .XB, .tb, .TB, .bas, .BAS, .b99, or .B99, then TIPI will allow opening and reading the file as DISPLAY VARIABLE 80.

# BASIC / XB source files

If a host os file is named ending in .xb, .XB, .tb, .TB, .bas, .BAS, .b99, or .B99, then TIPI will allow loading the file as a PROGRAM IMAGE file even though it is ascii text. It will be converted to BASIC bytecode by xbas99 and in the case of .tb or .TB files it will first be pre-processed by Tidbit.

If a program image is saved on TIPI and the name used ends in /xb, /XB, /bas, /BAS, /b99, or /B99, then the file will be saved as a ascii text file as well.

# Other

Files with none of the above name patterns will appear to the TI-99/4A as DISPLAY FIXED 128 files. The final record will be padded with 0 when read. 
These files may not be written to.

For details on xbas99, see the xdt99 suite: https://github.com/endlos99/xdt99

For details on Tidbit, see https://github.com/dnotq/tidbit