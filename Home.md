# Welcome to the pi-messaging wiki!

Sideport TIPI Rev2 PCBoard design is complete. 

Work is in progress on a PEB design. 

## TIPI is not a Floppy disk drive emulator

While TIPI allows compatibility for level 3 and most level 2 IO when a legacy floppy drive device name is mapped to 
a directory, it does not emulate the floppy controller. There may always be incompatible software. Emulating the 
floppy controller has never been the goal. 

As people experiment with writing directly to the TIFDC controller chip, bipassing DSR interfaces, even more 
incompatible software is being created. I don't care.

TIPI does not have the space limitation of a 90k floppy disk where sector level IO buys you a few extra sectors
to store data in. Other than that, there is no advantage known today to emulation of the TIFDC. TIPI implements
all the features necessary to have fun implementing new software without worrying about saving a few sectors.

## TIPI is more than a storage device

TIPI allows creation of file-system facades for Raspberry PI services, as well as low level messaging interfaces
to them. We have used this to allow loading basic programs directly from a URL, implementing a TELNET client, a
framework for network games service, access to mice, native os file access, and the future will hold more.

