Use the STM32CubeMX toolchain when the highest performance of a microcontroller is required. Includes easy to use DMA functions for all peripherals as well as far less overhead than Mbed. The graphical pin editing tool should be used during the design of any PCB with an STM32 on it (even if it is destined to use Mbed). 

## Software Requirements
* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
* [Segger Ozone](https://www.segger.com/products/development-tools/ozone-j-link-debugger/) debugger
* [VSCode](https://code.visualstudio.com) (or any other text editor)
* On Windows, install [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) in order to have an [Ubuntu](https://www.microsoft.com/en-us/p/ubuntu-2004-lts/9n6svws3rx71?rtc=1&activetab=pivot:overviewtab) environment for compilation.
* On MacOS, ensure you have [Homebrew](https://brew.sh) installed

Install GCC-ARM cross compiler to allow compiling for ARM targets on a non ARM host  
  
Windows/WSL/Ubuntu:

```
$ sudo apt-get remove binutils-arm-none-eabi gcc-arm-none-eabi
$ sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
$ sudo apt-get update
$ sudo apt-get install gcc-arm-none-eabi
```

MacOS:
```
$ brew tap ArmMbed/homebrew-formulae
$ brew install arm-none-eabi-gcc
```

after this, running `make` in a correctly configured STM32CubeMX project should yield a successful build. 

## CubeMX Project Setup

## Building
cd into your CubeMX project folder.
I like appending `-j16` to the `make` command in a cube project to speed up the compilation. So, run `make -j16` for a parallelized build. 
This should generate a .elf, .bin, and a .hex file. Use the .elf file for your debugger.   

Often times, CubeMX will generate a faulty makefile. If you get `*** missing separator.  Stop.` when you run a build, this is the cause. Go to the line in the makefile pointed to by the error and insert a backslash (\) on the line above. 

# Quick Primer on the CubeMX HAL (hardware abstraction layer)
## GPIOs (general purpose input output)
## UART/Serial (universal asynchronous receive/transmit)