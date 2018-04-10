# TIPI FAQ

## Q: What is the config tool and how do I run it? 

A: TIPICFG, located at TIPI.TIPICFG on your TIPI. drive. Run it from TI BASIC with:

```
CALL TIPI
```

## Q: What is CALL TIPI?

A: A DSR extension to TI BASIC that runs EA5 program image files. It can only see files on devices hosted by TIPI. 

```
CALL TIPI("TIPI.GAMES.AMBULANCE")
```

## Q: What disk managers are compatible with TIPI?

A: Disk Manager 2000 (DM2K) by Fred Kaal. For best results, use "DSK4." to reference the base directory of "TIPI." There are features in DM2k that work with "DSK4." but not "TIPI."

No other disk manager has been tested or is expected to work. 

## Q: Is TIPI compatible with all old software?

A: No. See the [Compatibility] page for known problems.

## Q: How do I upgrade the software?

A: Normally, if there is an update it shows up in TIPICFG 

## Q: Is TIPI's CLOCK compatible with X?

A: Nope... just a proof of concept.

## Q: The TI is looking for a file name GAME/S but I get an error. What should I do?

A: TIPI looks at the host filesystem name of your files. It does not look inside the TIFILES header. A TI file named with '/' or '\' should use a '.' instead. TIPI will transform requested slashes, to host filesystem dots.

## Q: What is the TI directory separater character?

A: '.' dot. The device name terminator is also used as the directory separater. TIPI.GAMES.EA5.AMBULANCE will look for AMBULANCE in a directory named EA5 under a directory named GAMES.

## Q: Are volume name searches supported?

A: Yes!  The volume name of anything using the "TIPI." or "DSK4." device name is "TIPI". However, the volume name of "DSK1." if it is mapped to "GAMES.EA5" would be "EA5"


