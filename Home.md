Welcome to the pi-messaging wiki!

The long term goal of this project is to bridge a TI-99/4A to a Raspberry PI 2/3 with the following hardware features:
* Bi-directional 8-bit data path (8 in and 8 out)
* Bi-directional 8-bit control signalling between 4A and RPi (8 in and 8 out)
* CRU base address selection
* 32k DSR ROM ( 4 x 8k banks )

The intent is to then be able to develop hardware resources as python scripts running in the RPi to leverage the WiFi, Disk IO, USB, and any other resources imaginable on the Raspberry PI. 

# Road to Success:

This is a long ways off from being a consumable product, but here is the roadmap we are following:

## Milestone 1: bidirectional 8-bit data path

This has been achieved, but needs a piece of demo software to showcase it. So far, we have the 'comm' program that has a python script on the RPi side, listening for data from a BASIC program on the 4A side that transmits characters as they are typed in on the 4A console.

See the /comm package in our source tree. 

Before marking this complete, we want to extend to support control signalling, and make an example program that
is bi-directional. 

**Complete!**

## Milestone 2: CRU Enable

The TI-99/4A architecture requires that peripherals share the >4000 to >5FFF address space, only mapping themselves in when their CRU BASE bit 0 is set. 

For TIPI, we are defaulting to CRU BASE >1000. The CRU BASE can be configured from >1000 to >1F00 in increments of >0100 per the TI OS, that scans for DSR roms by polling CRU BASE addresses in that range. TIPI is configured with 4 input pins on pull down resisters. Pulling those pins up will alter the CRU BASE for the card to the binary encoding of the digit to fill in for x in the pattern >1x00.

The memory mapped I/O is mapped into the following addresses, only when the CRU_DSR_ENABLE bit is set.

* >5FFF : TD
* >5FFD : TC
* >5FFB : RD
* >5FF9 : RC

**Complete!**

## Milestone 3: DSR ROM (level 3)

Build a rom, that enables TI File Management System level 3 I/O routines. This includes disk catalog.

**Proven** 

This has been proven to work. Partnering with python scripts on the Raspberry PI. The general mechanism is that the DSR copies the Peripheral Access Block and DeviceName out of VDP over the data path to the python server. The python server then validates the request and responds with an error, or proceed code, and the data necessary if it proceeds. 

This has been implemented for OPEN, CLOSE, READ, LOAD, WRITE

SAVE is not implemented, neither is STATUS, and WRITE is only used by special file handlers, but not generally... Avoiding write operations for now, until we achieve more reliable hardware. 

## Milestone 4: Special file handling

**Proven**

We have special file handling that elevates TCP and HTTP and some configuration mechanisms to level 3 file system extensions. 

One could build a telnet client in TI BASIC if they so desired. 

The mechanism for adding special files is to implement a special file handler script, that defines the device name prefix it responds to, and then registering that script in a special file handler. When requests come in that match the prefix, then the pab and devicename are sent to the script for it to handle the level 3 I/O opcode. 

This becomes easily extinsible, and ends up accessible from just about everywhere in a TI. 

For instance, we can load Program Image files from an http url directly, or we can change the DSK1 folder mapping from TI BASIC by just writing a record to TIPI.DSKMAP

## Milestone 5: Optimize Raspberry PI pin usage

Initially we used parallel sets of GPIO pins on the Raspberry PI, consuming all pins. This worked, but left us backed into a corner. Instead, we can free up pins by using shift register style IO between the glue logic and the Raspberry PI. 

This has been proven for input from the RPi, but doesn't work yet for output from the TI to the RPi.

**Status** : In trying to make the output shift register work, I've found it time to rewrite all the verilog in a modular format so I can more readily refactory it to a different CPLD later. The current verilog is for a Mojo dev board (Spartan 6/Xilinx) and suffers from me clearly learning verilog as I went. 

## Milestone 6: PCBoard Design

Once the previous milestone is achieved, we can confidently build a pcboard around a Xilinx XC9572XL-QF64 CPLD. 

