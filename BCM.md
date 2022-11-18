# Rev 5 (2023)
## Hardware
* STM32F103C8T6 MCU directly on PCB
* 12 output channels
  * 6  with low side N-MOSFETs and fuses (Si4162DY or equivalent mosfets)
    * Low-side channels are capable of fast PWM
  * 6 with smart high-side switch ICs (BTS7004-1EPP)
    * Built-in overcurrent/temperature/short circuit protection
    * Current sensing capabilities
  * Limited by PCB trace width/thickness to ~7A RMS on a single channel, ~20A RMS total for each bank of six channels
* TE waterproof enclosure
* ETC shutdown circuit no longer interacts with BCM (But the BCM could drive a relay in the shutdown circuit if needed)
* Three digital I/O pins (For UART output, digital switch/sensor inputs, etc.)

## Module Responsibilities
* High-power I/O expansion for Link ECU (IC only)
  * Cooling
  * Shifting
  * Brake light
* Primary vehicle controller (EV only)
  * APPS sensor checks (EV only)
  * Cooling control
  * Brake light
  * Controlling inverter over CAN

## Software
* TODO

# Revision 1.3 / Rev 4 (2021/22 BCM)
## Hardware
* (2021) STM32L4232KC Dev board soldered on PCB
* (2022) STM32F412CG MCU directly on PCB
* PCB with MOSFET drivers and fusing for each output stage
* TE enclosure with waterproofing
* ETC shutdown circuit with AND gate for ensuring both the STM32 and the BSPD agree that the car is safe to enable. 
* Power stage for PID fuel control (controlled externally by link ECU).

## Software
* Mbed framework with PlatformIO with RTOS enabled
* State machine for cooling
* ETC safety monitoring (we monitor if APPS and TPS are in agreement over CAN)

## Module Responsibilities
* Cooling control
* ETC power enable
* Shifting control
* Neutral switch monitoring
* All relevant status data is transmitted to CAN

## ETC Logic
In order to meet rules requirements, the BCM handles some of the shutdown safety responsibilities in tandem with the BSPD. The BCM monitors for the following: 

* BCM Firmware
    * All values are easily changeable in the [main.h](https://github.com/broncoracing/FSAEBCMFirmware/blob/77eaca466b92c17a305122a6884d308a2d09062f/src/main.h#L41) file of the [BCM Firmware](https://github.com/broncoracing/FSAEBCMFirmware)
    * CAN bus down 
    * APPS1 vs APPS2 error out of range (the two sensors are not correctly tracking)
    * TPS1 vs TPS2 error out of range (the two sensors are not correctly tracking)
    * TPS1 vs APPS1 error out of range. This specifically has a slightly larger threshold due to error in the throttle body PID and physical constraints. 
    * Transmit `BCM ETC FAULT` status on CAN to allow for quick debugging in the event of a fault causing the car to not start. This frame should be received and displayed by the steering wheel (quick to implement, not done yet). 
* BCM Hardware
    * Shutdown circuit - provides the trigger power to allow the fuel injectors, fuel pump, spark plugs, and throttle body to power on. Any error or implausibility will cause this rail to go low and shut down the relevant components. 
    * Logic combination - a physical "AND" gate is used to combine the fault outputs of the BCM microcontroller (STM32) and the BSPD. This means that both the BCM micro AND the BSPD must agree that it is safe to power the vehicle on. Only then will the shutdown circuit allow the `ETC SAFE` 14V rail to be active. 
