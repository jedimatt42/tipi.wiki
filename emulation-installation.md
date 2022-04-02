# Emulation Installation

A bundle with all the files you require is available at [jedimatt42.com/downloads](https://www.jedimatt42.com/downloads.html)

This includes a pre-configured raspbian sd-card image to use as a raw drive file with QEMU.

The download bundle contains .bat scripts to run QEMU with the emulation as well as an NFS server to serve your
`TIPI.` folder from the host pc to the emulation.

The emulation has been tested on Linux as well. However scripts are not included. But you can translate the .bat
file into a linux QEMU command line. It is a simple script just capturing the requisite arguments to qemu.

Detailed instructions are included in the bundle `README.txt`.

Notes: 
- The bundle hasn't been updated in a while. 
- The TIPI services inside the bundle should be upgraded using CALL TIPI the same as real hardware
- Latest [github emulation/README.md](https://github.com/jedimatt42/tipi/blob/main/emulation/README.md) details use on real Raspberry PI

For behind the scenes details on how emulators connect to RIPI, see the [TIPI-Protocol](TIPI-Protocol)
