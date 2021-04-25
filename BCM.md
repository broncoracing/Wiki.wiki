## Hardware
* STM32L4232KC Dev board soldered on PCB
* PCB with MOSFET drivers and fusing for each output stage
* TE enclosure with waterproofing
* ETC shutdown circuit with AND gate for ensuring both the STM32 and the BSPD agree that the car is safe to enable. 
* Power stage for PID fuel control (controlled externally by link ECU.

## Software
* Mbed framework with PlatformIO with RTOS enabled
* State machine for cooling
* ETC safety monitoring (we monitor if APPS and TPS are in agreement over CAN)

## Module Responsibilities
* Cooling control
* ETC power enable
* Shifting control
* Neutral switch monitoring