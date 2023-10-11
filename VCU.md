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
  - BSE1/2 (Brake System Encoder - in our case, these are the brake pressure sensors)
  - APPS1/2 (Accelerator Pedal Position Sensor)
  - Current sensor (ours has a high current and a low current range, so 2 inputs for this)
  - Shock pots (4x) - suspension compression sensors
  - Steering angle
  - Configurable pullup resistors - none or ~100k for open circuit detection
- Digital inputs (few 10's of kHz max) - at least 10
  - Wheels speeds (4x)
  - Ready-to-drive button
  - Fault signals - Brake System Plausibility Device (BSPD), Accumulator Management System (AMS), Insulation Monitoring Device (IMD), kill switches
- Outputs
  - Relay drive output (low side driver) for shutdown circuit?
    - This function could also be handled by commanding the Body Control Module (BCM) to shut off power, but that seems over-complicated
### Internal
- Plug for telemetry module
- Plug for ESP32 module for wireless sensor shenanigans

## Communication busses
The VCU has 2x CAN busses. One is the Drive By Wire (DBW) bus, which connects only to the inverter, VCU, and telemetry module. The other connects to the VCU, telemetry module, and every other CAN device.  
The purpose of this is to isolate the critical communication pathway (VCU <-> Inverter) from the rest of the bus.

A UART serial bus connects the VCU and the ESP32 module.

It's probably also a good idea to throw in an extra I2C on a connector for other sensors in the future.


