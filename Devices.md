# Devices

## Drive device names:

* TIPI. - Primary device name for all file access
* DSK0. - Alias for "TIPI." 
* DSK1. - Mappable alias for any directory under "TIPI."
* DSK2. - " "
* DSK3. - " "
* DSK4. - Alias for "TIPI." compatible with DM2K level 2 IO access
* DSK.  - Volume name search device

## Web device names:

* URI1. - Can be mapped to a URL prefix, as alias for PI.HTTP
* URI2. - " " 
* URI3. - " "

## Other Devices:

* PI. - Device prefix for special file access

This device supports an extensible set of special file handlers. Currently we have the following:

* PI.CLOCK
* PI.TCP
* PI.HTTP / PI.http
* PI.CONFIG
* PI.STATUS
* PI.VARS
* PI.SHUTDOWN
* PI.REBOOT
* PI.UPGRADE