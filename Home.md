Welcome to the pi-messaging wiki!

The long term goal of this project is to bridge a TI-99/4A to a Raspberry PI 2/3 with the following hardware features:
* Bi-directional 8-bit data path (8 in and 8 out)
* Bi-directional 8-bit control signalling between 4A and RPi (8 in and 8 out)
* CRU base address selection
* 32k DSR ROM ( 4 x 8k banks )

The intent is to then be able to develop hardware resources as python scripts running in the RPi to leverage the WiFi, Disk IO, USB, and any other resources imaginable on the Raspberry PI. 

### Road to Success:

#### Milestone 1: bidirectional 8-bit data path

This has been achieved, but needs a piece of demo software to showcase it. So far, we have the 'comm' program that has a python script on the RPi side, listening for data from a BASIC program on the 4A side that transmits characters as they are typed in on the 4A console.

See the /comm package in our source tree. 

Before marking this complete, we want to extend to support control signalling, and make an example program that
is bi-directional. 



