# Goals

* We want to leave pins open on the Raspberry PI GPIO interface for other creative expansions. 
* We want the minimal set of pins interfacing the CPLD to reduce required package size. 
* We want to reduce overall chip count outside of the CPLD

## CPLD & Raspberry PI interface

We can get 16 bits ( 2 x 8 bit registers ) of output from the Raspberry PI by embedding 2 serial 8 bit shift registers in the CPLD. Each requires 3 lines to operate, but we can multiplex them by adding a 4th line to select each either by the HIGH or LOW state of the 4th line. 

If we do that, the CPLD requires 8 output lines to carry the data output to the TI data bus. 

The CPLD will be holding 2 registers of output from the TI to transmit to the Raspberry PI. This only needs to have a RPI interface of 9 signals. 1 register select, and 8 data.

We want a dedicated Reset Line controlled by a CRU bit, and a physical switch, to signal restarting services on the Raspberry PI. 

So, now we have 32 bits of data state interfacing the Raspberry PI, and a RESET. A total of 14 lines to the Raspberry PI.

1. TDSEL
1. TD0
1. TD1
1. TD2
1. TD3
1. TD4
1. TD5
1. TD6
1. TD7
1. RDSEL
1. RDCLK
1. RDDATA
1. RDLE
1. TIPIRESET

This could easily be carried on a 16 lead ribbon cable to keep it flexible and cheap with a small adapter to connect the the Raspberry PI GPIO port. (Including taking the 3.3v from the RPi, and ground if we want, or just a couple good grounds)

By contrast, our current designs are using all of the GPIO on a Raspberry PI 2/3 and require disabling the I2C, SPI, and Serial interface usage, using 28 GPIO pins, which appears to be the limit.

## TI & CPLD Interface

We want to do all of our CRU register bits, our TI data and control registers, and all our address decoding in the CPLD. So that requires A0-15, D0-7, MEMEN, WE, DBIN, CRUCLK. (28 signals from the TI)

We also want to control up to 4 8k banks of DSR ROM selections, and the direction and OE of a data buffer. (4 more bits) 

## Diagnostics

It would be best to have a number of LEDs available to help debug code and see what is visible on the device's registers. That would be a crap ton of LEDs. Almost doubling the IOs required on the CPLD. Maybe just the control signals are useful. Maybe we included a timer to switch between the 2 on 9 leds ( where 1 indicates the TI or RPi, and then the other 8 data )

Also the standard IO indicator and DSR Select indicator should be available. That is at least 1 LED that flashes under IO.

Aiming for 10 leds is generous. If the code is any good, and the reading and writing handshake code is in ROM, then we should only need 1 LED. 

