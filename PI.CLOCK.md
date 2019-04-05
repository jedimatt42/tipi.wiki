# PI.CLOCK - Level 3 special file

Open "PI.CLOCK" in INPUT or UPDATE mode, as DISPLAY type file. FIXED or VARIABLE doesn't matter. 

The record length will be 19, but for best results specify 0 when opening to let the controller fill in the record length for you.

Reading will return a record composed of the string pattern:

w,mm/dd/yy,HH:MM:SS

For example, Wednesday January 2nd 2019 at 3:30pm (and 5 seconds):

```
0,01/02/19,15:30:05
```

Reading from TI BASIC

```
110 OPEN #1:"PI.CLOCK"
120 INPUT #1:A$,B$,C$
150 PRINT A$,B$,C$
160 CLOSE #1
```

This is intended to be compatible with how the Corcomp clocks were read through the DSR "CLOCK", except the name is "PI.CLOCK"

No support is provided for setting the date/time, or the legacy habit of reading the Corcomp clocks hardware registers. They don't exist on TIPI.