A toolchain set of software tools used to develop software of which there are [several types](https://crosstool-ng.github.io/docs/toolchain-types/).

## Git/Github
### Cloning a project
`git clone [ssh url from github repository page]`


## CubeMX toolchain

Use the STM32CubeMX toolchain when the highest performance of a microcontroller is required. Includes easy to use DMA functions for all peripherals as well as far less overhead than Mbed. The graphical pin editing tool should be used during the design of any PCB with an STM32 on it (even if it is destined to use Mbed). 

## Software Requirements
* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
* [VSCode](https://code.visualstudio.com/) (Recommended for build/debugger integration, you can use any text editor though)
* [STM32 Plugin](https://marketplace.visualstudio.com/items?itemName=bmd.stm32-for-vscode) + the required dependencies

[Guide for Installation on Windows 11](https://github.com/broncoracing/Wiki/wiki/Software-Installation-Guide-(Windows))

## CubeMX Project Setup
* Create a new project from the firmware template: https://github.com/broncoracing/firmware-template
* Open `firmware.ioc` in CubeMX
* Set up I/O Pins appropriately. You shouldn't have to touch CAN as it should already be set up.
* Make sure you're using FW Version 1.8.3, because 1.8.4 breaks CAN initialization.
![image](https://user-images.githubusercontent.com/16071058/217002881-207abdf3-375a-4dc2-b28f-f1bb39b22a72.png)
* If you're doing anything complicated, use the "Generate a pair of .c/.h files per peripheral" option in CubeMX, and don't put your code all in `main.c`.
* Click "Generate Code" when you're done making changes in CubeMX.

# Quick Primer on the CubeMX HAL (hardware abstraction layer)
Reference manual: https://www.st.com/resource/en/user_manual/dm00154093-description-of-stm32f1-hal-and-lowlayer-drivers-stmicroelectronics.pdf
## Variable types
```c
// Unsigned
uint8_t var1 = 7; // 8-bit/1 byte
uint16_t var2; // 16 bit
uint32_t var3; //etc
uint64_t var4;

// Signed
int8_t var5 = -3; // Signed byte (-128 to 127)
int16_t var6;
int32_t var7;
int64_t var8;

// Floating point (use as little as possible, as these are slow to perform math on)
float var9 = 3.14; // 32-bit floating point(decimal) number
double var10; // 64 bit floating point number
```

## GPIOs (general purpose input output)
```c
// Read a pin
GPIO_PinState state = HAL_GPIO_ReadPin(PIN_GPIO_Port, PIN_Pin);
if(state == GPIO_PIN_SET) { // Pin value was high/true
  ...

//Write a pin
HAL_GPIO_WritePin(PIN_GPIO_Port, PIN_Pin, GPIO_PIN_RESET); // Set to low/false
```

## Delays/timing
Delay:
```c
HAL_Delay(500); // Delay 500 ms
```
Get time since startup:
```c
uint32_t time_ms = HAL_GetTick();
```
#### Systick (Function called every 1ms):
Add your code to one of the user code sections in `SysTick_Handler` (Found in stm32f1xx_it.c)
```c
void SysTick_Handler(void)
{
  /* USER CODE BEGIN SysTick_IRQn 0 */
  // Code to run every 1ms goes here
  /* USER CODE END SysTick_IRQn 0 */
  HAL_IncTick();
  /* USER CODE BEGIN SysTick_IRQn 1 */
  // or here
  /* USER CODE END SysTick_IRQn 1 */
}
```
#### Watchdog timer
The watchdog timer will reset the microcontroller if it isn't fed frequently enough.
This is useful to prevent code getting stuck in loops or the microcontroller locking up for any other reason.
Set up `IWDG` in STM32CubeMX to use it, then call the following in your main loop:
```c
// Feed the watchdog timer
HAL_IWDG_Refresh(&hiwdg);
```
If `HAL_IWDG_Refresh` doesn't get called for a while and the watchdog times out, the microcontroller will reset.

## CAN
#### Initialization code: (Goes in `USER CODE BEGIN CAN_Init 2` section)
```c
/* USER CODE BEGIN CAN_Init 2 */
  // Set up filter to accept all CAN messages
  CAN_FilterTypeDef sf;
  sf.FilterMaskIdHigh = 0x0000;
  sf.FilterMaskIdLow = 0x0000;
  sf.FilterFIFOAssignment = CAN_FILTER_FIFO0;
  sf.FilterBank = 0;
  sf.FilterMode = CAN_FILTERMODE_IDMASK;
  sf.FilterScale = CAN_FILTERSCALE_32BIT;
  sf.FilterActivation = CAN_FILTER_ENABLE;

  if (HAL_CAN_ConfigFilter(&hcan, &sf) != HAL_OK) {
    Error_Handler();
  }
  
  // Sets up a callback to can_irq(...) which will be called each time a CAN message is received.
  if (HAL_CAN_RegisterCallback(&hcan, HAL_CAN_RX_FIFO0_MSG_PENDING_CB_ID, can_irq)) {
    Error_Handler();
  }

  if (HAL_CAN_Start(&hcan) != HAL_OK) {
    Error_Handler();
  }

  // Enables interrupts
  if (HAL_CAN_ActivateNotification(&hcan, CAN_IT_RX_FIFO0_MSG_PENDING) != HAL_OK) {
    Error_Handler();
  }

  /* USER CODE END CAN_Init 2 */
```
#### Receiving messages:
```c
// CAN Interrupt handler. Called whenever a new CAN frame is received.
void can_irq(CAN_HandleTypeDef *pcan) {
  // Message header
  CAN_RxHeaderTypeDef msg;
  // Message data. Only filled with as much data as the message contained, the rest is garbage.
  uint8_t data[8];

  // Read the next CAN frame
  HAL_CAN_GetRxMessage(pcan, CAN_RX_FIFO0, &msg, data);

  // Only accept standard CAN IDs, we don't use extended IDs.
  if(msg.IDE == CAN_ID_STD) { 
    switch (msg.StdId)
      {
      // Add cases for each CAN ID you want to handle

      // ID 0xB0 is a bootloader command, so reset the mcu when received.
      case 0xB0:
        __NVIC_SystemReset(); // Reset to bootloader
        break;
      
      default:
        // Default behavior for unrecognized CAN IDs. Probably just ignore.
        break;
      }
  }
  
}
```

#### Sending messages
```c
  // Message header
  CAN_TxHeaderTypeDef m;
  // Use standard ID
  m.IDE = CAN_ID_STD;
  // Set message ID
  m.StdId = 0x12;
  // Use CAN_RTR_DATA to transmit data
  // We may use CAN_RTR_REMOTE to request things to send data in the future
  m.RTR = CAN_RTR_DATA;
  // Amount of data
  m.DLC = 3;
  // Data to send
  uint8_t data[3];
  data[0] = 0x1;
  data[1] = 0x2;
  data[2] = 0x3;

  // Send a message
  uint32_t mailbox;
  HAL_CAN_AddTxMessage(&hcan, &m, data, &mailbox);
  // Wait for message to be sent. This is usually not needed.
  while (HAL_CAN_IsTxMessagePending(&hcan, mailbox));
}
```

## UART/Serial (universal asynchronous receive/transmit)
```c
// Todo
```

## Bootloader/Flasher setup
We use a CAN bootloader to flash firmware onto boards without having to hook up a debugging probe.
### Flashing the bootloader:
* Download/clone https://github.com/broncoracing/CAN_Bootloader/
* You can now build/flash the project to a microcontroller the same way as any other firmware/

### Using the bootloader
* The flasher script for the bootloader is in the `can_flash` directory.
* You will need python 3 installed
* Install the dependencies for the flasher script: `pip install -r requirements.txt`
* Run the flasher script to change board IDs/flash firmware:
```
commands:
  {flash,change_id,list}
    flash               Flash a board
    change_id           Change the ID of a board
    list                List connected boards

usage: can_flash.py flash [-h] -b BOARD [filepath]

positional arguments:
  filepath              Path to the .bin file to be flashed

options:
  -h, --help            show this help message and exit
  -b BOARD, --board BOARD
                        Integer input for board ID

usage: can_flash.py change_id [-h] -b BOARD -i ID

options:
  -h, --help            show this help message and exit
  -b BOARD, --board BOARD
                        Integer input for board ID
  -i ID, --id ID        new ID for the board
```

## Legacy Toolchain
* [VSCode](https://code.visualstudio.com) text editor
* [Platformio](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) Extension
* For more control and faster compiles, the [Mbed Studio](https://os.mbed.com/studio/) IDE can be used instead of VSCode + PIO. The projects are not directly compatible with each other and need to be created with their respective tools to compile correctly. 
* [Segger Ozone](https://www.segger.com/products/development-tools/ozone-j-link-debugger/) debugger (optional)
