# PI.UDP Special file prefix for UDP socket access

TIPI supports UDP socket access through DSR file access. 

It supports the following operations:

* open
* close
* read
* write

## Client UDP socket connections

```"PI.UDP=" <address> ":" <port>```

Follow the `PI.UDP=` with the address, a colon and the port number you want to connect to. In TI BASIC this looks like:

```
10 OPEN #1:"PI.UDP=www.google.com:80"
```

The device should be opened in `VARIABLE` mode. The record length will determine the amount of data that can be returned per read. If no length is specified when opened, then the default record length will be 80.

Reading from the socket:

```
20 INPUT #1:A$
```

BASIC will parse input into variables, so if you can use LINPUT in XB you will be less astonished.

Write the same as you would to other devices:

```
30 PRINT #1:"Hello World"
```

Record writes do not add any unspecified characters to the stream.

Finally close the socket:

```
40 CLOSE #1
```

