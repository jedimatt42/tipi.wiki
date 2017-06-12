# FPGA Prototype

## Parts

* Mojo FPGA dev board
* 4x 74lvc245 logic level shifters
* 1x 74hct245 tri-state data bus buffer/shifter
* LD33v 3.3v voltage regulator
* 100uf capactor
* 5x 0.1uf decoupling capactors
* 5x 10k pull resistors
* ~90 jumper wires

## TI-99/4A Signals

TI_A0-15 - Address bus ( A0 is MSb )
TI_D0-7  - Data bus ( D0 is MSb )
TI_MEMEN* - Memory Enable, Active LOW
TI_WE*    - Write Enable, Active LOW
TI_PH3*   - Phase 3 clock, Active LOW
TI_CRUCLK - CRU Clock, Active LOW
TI_CRUIN  - CRU Data In ( into to TMS9900 )

TI_A0-15 connect to 2 74LVC245 logic level converter ICs with VCC of 3.3v. The outputs of that are 3.3v and then route to the FPGA dev board.





