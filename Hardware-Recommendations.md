### See [[Shared-Parts]] for current shared parts list.


Over the years I've found that there are a few parts that are very reliable and flexible for use in our cars. Here's a list of ones that I like and why. 

## ST Microelectronics [STM32L432KC](https://www.digikey.com/en/products/detail/stmicroelectronics/STM32L432KCU6/6132749) Microcontroller 
This is actually not the micro used on most of our boards. We use it on the BCM and the GPS module. It's in a nicely sized package for our application, cheap, supports CAN bus, and also supports all of the following frameworks: 
- Arduino
- MBed
- CubeMX
- LibOpenCM3

## Linear Technology [LTM8074](https://www.digikey.com/en/products/filter/dc-dc-converters/922?s=N4IgTCBcDaIDYBcC2AOADAdgCwgLoF8g) Buck Converter
This part allows for up to a 40v input and has an adjustable output voltage and switching frequency set with resistors. The output is 1.2A but I wouldn't spec it for an application requiring more than 600-700mA. 

## Samtec [FTSH-105-01-L-DV-K-TR](https://www.digikey.com/en/products/detail/samtec-inc/FTSH-105-01-L-DV-K-TR/2649981) SWD Connector
This is the industry standard Cortex Debug SWD connector. With this on your board it's very easy to hook up a debugger like a JLink or a BlackMagic probe. 

## TI [SN65HVD230DR](https://www.digikey.com/en/products/detail/texas-instruments/SN65HVD230DR/404367) CAN Transceiver 
Tried and tested. 
