## STM32CubeMX
Use the STM32CubeMX toolchain when the highest performance of a microcontroller is required. Includes easy to use DMA functions for all peripherals as well as far less overhead than Mbed. The graphical pin editing tool should be used during the design of any PCB with an STM32 on it (even if it is destined to use Mbed). 

## Software Requirements
* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
* [Segger Ozone](https://www.segger.com/products/development-tools/ozone-j-link-debugger/) debugger
* [VSCode](https://code.visualstudio.com) (or any other text editor)
* On Windows, install [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) in order to have an Ubuntu environment for compilation.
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
$ brew tap PX4/homebrew-px4
$ brew update
$ brew install gcc-arm-none-eabi-49
$ arm-none-eabi-gcc --version
```