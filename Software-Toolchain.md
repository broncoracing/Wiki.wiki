TODO:
- CubeMX project setup for bootloader
- Bootloader flasher installation/usage

## CubeMX toolchain

Use the STM32CubeMX toolchain when the highest performance of a microcontroller is required. Includes easy to use DMA functions for all peripherals as well as far less overhead than Mbed. The graphical pin editing tool should be used during the design of any PCB with an STM32 on it (even if it is destined to use Mbed). 

## Software Requirements
* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
* [VSCode](https://code.visualstudio.com/) (Recommended for build/debugger integration, you can use any text editor though)
* [STM32 Plugin](https://marketplace.visualstudio.com/items?itemName=bmd.stm32-for-vscode) + the required dependencies


Install GCC-ARM cross compiler to allow compiling for ARM targets on a non ARM host  
  
Windows

```
> choco install gcc-arm-embedded
> choco install make
```

MacOS:
```
$ brew tap ArmMbed/homebrew-formulae
$ brew install arm-none-eabi-gcc
```

Linux:

Should be in your repos on most distros, if you're using linux I assume you can install software

after this, running `make` in a correctly configured STM32CubeMX project should yield a successful build. 

## CubeMX Project Setup


# Quick Primer on the CubeMX HAL (hardware abstraction layer)
## GPIOs (general purpose input output)
## UART/Serial (universal asynchronous receive/transmit)


## Legacy Toolchain
* [VSCode](https://code.visualstudio.com) text editor
* [Platformio](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) Extension
* For more control and faster compiles, the [Mbed Studio](https://os.mbed.com/studio/) IDE can be used instead of VSCode + PIO. The projects are not directly compatible with each other and need to be created with their respective tools to compile correctly. 
* [Segger Ozone](https://www.segger.com/products/development-tools/ozone-j-link-debugger/) debugger (optional)
