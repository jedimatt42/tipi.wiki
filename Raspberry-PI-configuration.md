# Raspberry PI setup

## Raspberry PI 

We provide an SD-Card image that can be flashed to your own sd-card, with all of these steps pre-configured. This is compatible with the following models of PI:

* PI Zero W
* PI 3 B
* PI 3 B Plus

The INSTALL.md file in the source repository contains a guide for creating an sd-card image from scratch. NO NEED TO GO THERE.

### Design

The PI side of TIPI are several services written in python. 

The following services run as the user 'tipi':

* tipi.service - The PI side of the DSR.
* tipiweb.service - The flask based Web-UI
* tipiwatchdog.service - Monitors GPIO pin controlled by the TI-99/4A to trigger killing and restarting the tipi.service.

The remaining service runs as 'root':

* tipisuper.service - monitors special files that tipi.service and tipiweb.service may place in /tmp for special operations.

