# PI.CONFIG special file

A map of configuration values that can be written from the TI-99/4A as a DISPLAY VARIABLE 254 file.

Generally, just manage this from TIPI.TIPICFG (CALL TIPI w/no args)


## Map Entries

* DSK1_DIR
* DSK2_DIR
* DSK3_DIR
* URI1
* URI2
* URI3
* WPA_SSID
* WPA_PSK
* TIPI_NAME

## Floppy PATH aliasing

DSK1_DIR, DSK2_DIR, DSK3_DIR may be set to a path in TI syntax ('.' separaters not '/') underneath the TIPI. base folder to allow
some compatibility with programs that require Level 3 and some Level 2 IO. To disable this aliasing clear the value.

When the value is set, the volume name for the aliased disk will be reported as the name of the directory it is mapped to. 

Directories may be nested. 

The mapping should not end in a '.' 

Examples:

* DSK1_DIR=TIARTIST.INSCEBOT



