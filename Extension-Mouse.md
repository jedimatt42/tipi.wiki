# Mouse Extension

The mouse extension can be accessed by sending the TIPI a single byte message containing the mouse extension token: 0x20.
The response message will be a 3 byte message, containing the x delta, y delta, and button state.

## Compatible Software

* TI Artist Plus - [downloads](http://ti994a.cwfk.net/Downloads.html) - A mouse driver for TI Artist Plus, binary and readme to describe installation. 

## Example software

gcc mousedemo - [github/tipi/examples/mouse](https://github.com/jedimatt42/tipi/tree/master/examples/mouse)

asm ti artist - [github/tipi/examples/tiartist](https://github.com/jedimatt42/tipi/tree/master/examples/tiartist)

