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
* Needs to update 8 strips of WS2812s.
  * This is done by generating an array of values and DMA'ing them into the BSRR of the GPIO port.
  * Since strips are on two separate ports, it is hard to do them all at once. So it is done in two groups of 4.
* LEDs are bright - all LEDs at full blast draws over 20W!
  * Haha artificial sun go brrr
* For performance, we overclocked the MCU to 128MHz (from default of 72MHz). This should be fine for stability, it just increases power consumption (not like that matters with 25W of LEDs)
