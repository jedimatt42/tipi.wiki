# TIPICFG

TIPICFG is a management tool to configure key attributes of the Raspberry PI software.

TIPICFG is installed by default at "TIPI.TIPICFG", and is a 2 file EA5 program

It can also be easily launched by going into TI BASIC and running the command:

```
CALL TIPI
```

## Features

A typical view is something like:

```
TIPICFG v6   PI-Version: 1.0betav016
CRUBASE: 1100        IP: 192.168.1.48
DSR Build: 2018-04-19T21:37:02-07:00
----------------------------------------

----------------------------------------
Drive Mappings
  1) DSK1=DISKS.INFOCOM.DEADLINE
  2) DSK2=
  3) DSK3=
  J) URI1=
  K) URI2=
  L) URI3=HTTP://www.cwfk.net/4afiles/
----------------------------------------
WiFi Settings
  S) SSID=sillyname
  P)  PSK=secret
----------------------------------------
Emulation Mode
  T)I DSK    - active
  M)yarc WSD
----------------------------------------
CFG: Q)uit, R)eload
 PI: H)alt, re(B)oot
```

The top of the display provides various pieces of information including:

* your Raspberry PI's first ip-address.
* version of TIPICFG
* version of TIPI's raspberry pi software
* version of the DSR Eprom (as a date)

Next we have the drive/device mappings that allow using DSK1-3, and URI1-3 as shortcuts.

Press the number or letter next to the mapping to begin editing. Editing features arrow keys, F1, F3 (both have bugs). Spaces are not allowed. A quick way to truncate is to insert a space.

The WiFi settings allow configuring for a WPA2 secured WiFi network. Enter the SSID (or your wifi network name), and the preshared secret key (customarily your wifi password).

You'll notice after changing any of the mappings or WiFi settings, the bottom section will gain the W)rite option which will save your changes.

A warning: Get your Wifi name and password correct before writing. The Raspberry is rebooted as part of persisting those two settings.

The Emulation mode is not persisted beyond poweroff of the TIPI board. It is a feature that allows switching to a DSR ROM image that does not have DSK0-4 devices, but instead has a WSD1 device. Along with that the level 2 IO routines are named >4x instead of >1x.

The menu options at the bottom perform the following functions:

* Quit - exists TIPICFG back to TI Title screen. Abandons any unwritten changes.
* Reload - allows reading config and refreshing status. Undo for unwritten changes.
* Halt - The Raspberry PI cannot actually be turned off via software. It can be put into a safe state via halt. This is what 'shutdown' does.
* Reboot - Reboots the Raspberry PI

Note: Halt and Reboot can also be performed from the TIPI Webui running on port 9900: http://tipi:9900

It takes a little bit of time for halt to shutdown all processes, flush all disk buffers, and be in a safe state. Some Raspberry PI's have an sd-card activity light... Wait for that to have stopped flashing for a healthy 10 seconds before yanking the power.

# Auto 

Described in [Auto-mapping]
