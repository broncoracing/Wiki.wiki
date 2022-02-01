## mbed toolchain


### Environment setup
You will need to configure your dependencies before being able to do any development for the STM32 devices we use.

TODO
- docker
    - docker compose
- venv
- gcc_arm
- clion
- debug config



## CubeMX toolchain

Use the STM32CubeMX toolchain when the highest performance of a microcontroller is required. Includes easy to use DMA functions for all peripherals as well as far less overhead than Mbed. The graphical pin editing tool should be used during the design of any PCB with an STM32 on it (even if it is destined to use Mbed). 

## Software Requirements
* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
* [Segger Ozone](https://www.segger.com/products/development-tools/ozone-j-link-debugger/) debugger
* [Jetbrains CLion](https://www.jetbrains.com/clion/) (Recommended for Jlink integration, you can use any text editor though)
* On Windows, install [Chocolatey](https://chocolatey.org/install) for compilation.
* On MacOS, ensure you have [Homebrew](https://brew.sh) installed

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

## CLion build/debug Setup

## Building
cd into your CubeMX project folder.
I like appending `-j16` to the `make` command in a cube project to speed up the compilation. So, run `make -j16` for a parallelized build. 
This should generate a .elf, .bin, and a .hex file. Use the .elf file for your debugger.   

Often times, CubeMX will generate a faulty makefile. If you get `*** missing separator.  Stop.` when you run a build, this is the cause. Go to the line in the makefile pointed to by the error and insert a backslash (\) on the line above. 

# Quick Primer on the CubeMX HAL (hardware abstraction layer)
## GPIOs (general purpose input output)
## UART/Serial (universal asynchronous receive/transmit)


## Legacy Toolchain
* [VSCode](https://code.visualstudio.com) text editor
* [Platformio](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) Extension
* For more control and faster compiles, the [Mbed Studio](https://os.mbed.com/studio/) IDE can be used instead of VSCode + PIO. The projects are not directly compatible with each other and need to be created with their respective tools to compile correctly. 
* [Segger Ozone](https://www.segger.com/products/development-tools/ozone-j-link-debugger/) debugger (optional)
