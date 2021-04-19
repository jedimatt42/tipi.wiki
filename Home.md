
# TIPI Wiki

## What is TIPI?

TIPI is a storage, network, and device solution expansion for the TI-99/4A home computer. 

There is some community driven support for the Myarc Geneve 9640 Family Computer. I do not own one, and so my ability and interest in contributing is limited.

## Models:

* J-Data's combined TIPI/32K - specific info: [https://github.com/jgparker/tipi/wiki](https://github.com/jgparker/tipi/wiki)
* sideport model is available requiring a Jedimatt42 style 32k adapter, or something with equivalent header connector such as the sideport SAMS memory adapter
* Peripheral Expansion Box board is available, called TipiPEB
* Emulation support is available : [Emulation Installation](emulation-installation)

# Getting Started (Start Here!!!)

[TipiPEB Installation](tipipeb-installation)

[TIPI Sideport Installation](tipi-installation)

## Info Links

[Source code](https://github.com/jedimatt42/tipi) - Jump in! Or just browse to understand.

[Atariage Support Thread](https://atariage.com/forums/topic/277635-tipi-usage-and-support/)

[Atariage Development Thread](https://atariage.com/forums/topic/265136-tipi-ti-994a-to-raspberry-pi-interface-development/)

## Where to buy

Buy assembled at [ArcadeShopper](https://www.arcadeshopper.com/wp/)

You must still provide your own Raspberry PI 3/3+ or Zero W, micro-sd card, and 2.5amp or greater power supply to the Raspberry PI.

## To build it yourself

Requires a Xilinx CPLD programming cable, eprom programmer, a place to prinnt pcboards, and sourcing parts. The design files are in github under the hardware folder for the project. They are in KiCad format. You should install KiCad, so you can produce gerbers, and review the schematic and pcboard layout as well as the parts mapping for the BOM. I source most parts from DigiKey, Jameco, and ebay.

