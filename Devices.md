# Devices

## Drive device names:

* TIPI. - Primary device name for all file access
* DSK0. - Alias for "TIPI." 
* DSK1. - Mappable alias for any directory under "TIPI."
* DSK2. - " "
* DSK3. - " "
* DSK4. - " "
* DSK5. - " "
* DSK6. - " "
* DSK7. - " "
* DSK8. - " "
* DSK9. - " "
* DSK.  - Volume name search device

## Cassette device name:

* CS1 - Mappable to a file to override console CS1 device

Manage DSK1-4 mappings in [PI.CONFIG](PI.CONFIG) or with [TIPICFG](TIPICFG) program.

## Web device names:

* URI1. - Can be mapped to a URL prefix, as alias for PI.HTTP
* URI2. - " " 
* URI3. - " "

Manage these mappings in [PI.CONFIG](PI.CONFIG) or with [TIPICFG](TIPICFG) program.

## Other Devices:

* PI. - Device prefix for special file access

This device supports an extensible set of special file handlers. Currently we have the following:

* PI.PIO - print to PDF
* PI.CLOCK - fetches a timestamp whenever a record is read
* PI.TCP - read/write access to sockets
* PI.HTTP / PI.http - read access to web hosted files
* PI.CONFIG - read/write access to TIPI's configuration map
* PI.STATUS - read access to TIPI status values
* PI.VARS - read/write distributed variables hosted by myti99.com
* PI.SHUTDOWN - write a record, shutdown your PI
* PI.REBOOT - write a record, reboot your PI
* PI.UPGRADE - write a record, triggers update of TIPI PI software.

[Home](Home)