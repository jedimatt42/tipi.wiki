# PI.CLOCK - Level 3 special file

Open "PI.CLOCK" as DISPLAY, FIXED, 24 and each record read will return the current timestamp (date + time) in string form.

```
90 CALL CLEAR
100 OPEN #1:"PI.CLOCK",DISPLAY,INPUT,FIXED 24
200 INPUT #1:T$
300 DISPLAY AT(2,3) SIZE(24):T$
400 CALL SOUND(900,110,30)
500 GOTO 200
```

