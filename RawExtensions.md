# Raw Extensions

TIPI provides an extensible model for extending PI services to the TI-99/4A.

These don't have to be wrapped up in a Level 3 file interface, and they don't
have to have additional Assembly language DSR ROM support.

They can be extended through the existing messaging interface.

There are currently 3 such extensions:

| Type | Extension         | Description                            |
| ---- | ----              | ----                                   | 
| 0x20 | Mouse             | Read usb mouse data                    |
| 0x21 | Network Variables | High level data sharing for myti99.com |
| 0x22 | TCP               | Client socket connections              |

To aid in this, the python side of reading and writing messages is encapsulated in TipiMessage.py.
And the TI assembly routines are in the DSR ROM and indexed at well known locations in the ROM:

```
; TIPI routine list - well known addresses for some custom exposure
	DATA	recvmsg		; MOV @>4010,R3   BL *R3   to invoke recvmsg.
	DATA	sendmsg		; MOV @>4012,R3   BL *R3   to invoke sendmsg. 
	DATA	vrecvmsg	; MOV @>4014,R3   BL *R3   to invoke recvmsg.
	DATA	vsendmsg	; MOV @>4016,R3   BL *R3   to invoke sendmsg. 
	DATA	>0000
```

To access these routines, see examples/telnet/tipi_msg.c

TODO - break this down.


