# BR23 Dashboard PCB
Replaces the [[Steering Wheel (Old)]]
## Hardware
* STM32F103C8T6 Mcu
* 8x lines of WS2812 LEDs 
  * left status lights (4) & shift lights (12)
  * Tachometer (12) + right status lights (4)
  * 6x digits (15 each)
  * 122 LEDs total
* 10 analog inputs (0-3.3v, not 5v tolerant)
* 6 digital inputs (5v tolerant)
* External 5v2A, 3.3v, and analog 3.3v power supplies
* CAN interface
* 3d printed diffuser over top of LEDs

## Firmware
* Needs to update 8 strips of WS2812s at once.
  * Should be able to do a tight loop and bit-bang all 8 strips out at once in a few microseconds
  * If all 8 at once is not doable, two sets of 4 should be
  * This is critical to do fast, because interrupts will be disabled for tight timing when LEDs are updated.
* Reads buttons & analog inputs and outputs to CAN
* Dim LEDs a lot - all LEDs at full blast would draw over 20W!
  * Do we need to dither them?