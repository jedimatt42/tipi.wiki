# Emulation Installation

A bundle with all the files you require is available at [jedimatt42.com/downloads](https://www.jedimatt42.com/downloads.html)

This includes a pre-configured raspbian sd-card image to use as a raw drive file with QEMU.

The download bundle contains .bat scripts to run QEMU with the emulation as well as an NFS server to serve your
`TIPI.` folder from the host pc to the emulation.

The emulation has been tested on Linux as well. However scripts are not included. But you can translate the .bat
file into a linux QEMU command line. It is a simple script just capturing the requisite arguments to qemu.

Detailed instructions are included in the bundle `README.txt`.

For further details on how emulation works, see the [TIPI-Protocol](TIPI-Protocol)
