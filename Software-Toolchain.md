TODO:
- CubeMX project setup for bootloader
- Bootloader flasher installation/usage

## CubeMX toolchain

Use the STM32CubeMX toolchain when the highest performance of a microcontroller is required. Includes easy to use DMA functions for all peripherals as well as far less overhead than Mbed. The graphical pin editing tool should be used during the design of any PCB with an STM32 on it (even if it is destined to use Mbed). 

## Software Requirements
* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
* [VSCode](https://code.visualstudio.com/) (Recommended for build/debugger integration, you can use any text editor though)
* [STM32 Plugin](https://marketplace.visualstudio.com/items?itemName=bmd.stm32-for-vscode) + the required dependencies

## CubeMX Project Setup
* Create a new project from the firmware template: https://github.com/broncoracing/firmware-template
* Open `firmware.ioc` in CubeMX
* Set up I/O Pins appropriately. You shouldn't have to touch CAN as it should already be set up.
* 

# Quick Primer on the CubeMX HAL (hardware abstraction layer)
## GPIOs (general purpose input output)
```c
// Read a pin
GPIO_PinState state = HAL_GPIO_ReadPin(PIN_GPIO_Port, PIN_Pin);
if(state == GPIO_PIN_SET) { // Pin value was high/true
  ...

//Write a pin
HAL_GPIO_WritePin(PIN_GPIO_Port, PIN_Pin, GPIO_PIN_RESET); // Set to low/false
```
## UART/Serial (universal asynchronous receive/transmit)
```c
// Todo
```

## Legacy Toolchain
* [VSCode](https://code.visualstudio.com) text editor
* [Platformio](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) Extension
* For more control and faster compiles, the [Mbed Studio](https://os.mbed.com/studio/) IDE can be used instead of VSCode + PIO. The projects are not directly compatible with each other and need to be created with their respective tools to compile correctly. 
* [Segger Ozone](https://www.segger.com/products/development-tools/ozone-j-link-debugger/) debugger (optional)
