# Vehicle Control Unit
The VCU for the EV car has the following functions:
- Read analog sensors (brake/accel pedal, current sensors) and command inverter
- Handle vehicle state sequencing (startup sequence)
- Perform vehicle control functions such as traction control

## Microcontroller
STM32G431

## Interfaces
### External
- Power input
  - 12V/GND input
-Power output
  - 5V sensor power
  - Sensor GND
- 0-5V sensors - at least 11 (A few extra would be good - 12 to 15?)
  - BSE1/2
  - APPS1/2
  - Current H/L
  - Shock pots (4x)
  - Steering angle
  - Configurable pullup - none or ~100k for open circuit detection
- Digital inputs (few 10's of kHz max) - at least 10
  - Wheels speeds (4x)
  - Ready-to-drive button
  - Fault signals (BSPD, AMS, IMD, kill switches)
- Outputs
  - Relay drive output (low side driver) for shutdown circuit?
    - This function could also be handled by commanding the BCM to shut off power, but that seems over-complicated
### Internal
- Plug for telemetry module
- Plug for ESP32 module for wireless sensor shenanigans

## Communication busses
The VCU has 2x CAN busses. One is the DBW bus, which connects only to the inverter, VCU, and telemetry module. The other connects to the VCU, telemetry module, and every other CAN device.  
The purpose of this is to isolate the critical communication pathway (VCU <-> Inverter) from the rest of the bus.

A UART bus connects the VCU and the ESP32 module.

It's probably also a good idea to throw in an extra I2C on a connector for other sensors in the future.


