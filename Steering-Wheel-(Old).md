The steering wheel runs on a single PCB which connects to the vehicle CAN bus. This allows for shifting, 2 auxiliary buttons, an RGB tachometer, and 6 general purpose RGB LEDs. 

## Hardware
[Altium Design](https://github.com/broncoracing/FSAESteeringWheelBoard)    
Since the electronics are based on an old design, the hardware is based on a Teensy 3.2 microcontroller. The PCB exposes 6 identical button inputs. Each channel has a pull up resistor and a capacitor across the pins to minimize bouncing. Each button/paddle shifter just needs to be terminated with a two pin JST-PH connector to work with this board. For power input, anywhere from 9-40 volts will work as it is powered by an [LTM8074](https://www.analog.com/media/en/technical-documentation/data-sheets/LTM8074.pdf) buck converter

## Software
[Arduino Code](https://github.com/broncoracing/FSAESteeringWheel) (PlatformIO)

The main CAN messages from [main.cpp](https://github.com/broncoracing/FSAESteeringWheel/blob/4d57569928487fc3f828582d66e10c0941bcefae/src/main.cpp#L35) 

```c
CAN_message_t inMsg;
CAN_message_t downShiftMsg;
CAN_message_t upShiftMsg;
CAN_message_t halfShiftMsg;
CAN_message_t launchMsg;
```

inMsg is used as a temporary buffer when reading in all messages from the bus. The rest of the frames are fired off when their respective action is triggered. Each of the messages is initialized at boot time to simplify the code: 

```c
  // ----- FRAME DEFINITIONS -----
  inMsg.ext = true;
  downShiftMsg.ext = true;
  upShiftMsg.ext = true;
  halfShiftMsg.ext = true;
  launchMsg.ext = true;

  upShiftMsg.id = 0;
  downShiftMsg.id = 0;
  halfShiftMsg.id = 0;
  launchMsg.id = 1;

  upShiftMsg.len = 8;
  downShiftMsg.len = 8;
  halfShiftMsg.len = 8;
  launchMsg.len = 8;

  upShiftMsg.buf[0] = 10;   // 0x0A
  downShiftMsg.buf[0] = 11; // 0x0B
  halfShiftMsg.buf[0] = 14; // 0x0E
  launchMsg.buf[0] = 1;
```

For example, here is what happens when the upshift button is pressed: 

```c
void upShift() {
  Serial.println("UpShift");
  if (Can0.write(upShiftMsg)) {
    Serial.println("UpShift successful");
  }
}
```
Normally you would want to disable any debug prints like the `UpShift successful` message here but I was lazy apparently. Printf/Serial.println are very taxing on an MCU as it usually involves an ASCII table lookup (not this time because we aren't stringifying a float/int on the fly, just printing a pre baked string) for every character. In this case we also have the added latency of Arduino's blocking UART implementation. This means that the println() function call will block code execution until the entire message is transmitted on the UART lines. The solution to this is DMA but we are talking Arduino here so that's not really possible. 

### Software Debouncing
We need to be very wary of noise and button bounce. So, in addition to the hardware debouncing measures, we do a very dumb software debounce with the checkPin function. This function checks the pin 20 times, one millisecond apart each time. If at any time the pin state changes from asserted to not asserted, the action is cancelled. If a spike of high frequency noise for example drives the upshift pin high for 2ms, it will not actually trigger an upshift. 

```c
// Pass pin and wanted/active state as params
// True if clean press, false if not
bool checkPin(int pin, int activeState) {
  delay(5); // Allow pin to settle
  bool success = true;
  for (int i = 0; i < 20; i++) {
    if (digitalRead(pin) != activeState) {
      success = false;
    }
    delay(1);
  }
  return success;
}
```

In this specific application this implementation of a low pass is fine. **In reality, it is _complete_ garbage** due to the use of the delay() function. Any time we see even a small spike, we just waste milliseconds when we could be processing incoming CAN messages or reacting to real button presses. If you aren't writing this code in a rush, you should use the mills() function and build a non blocking alternative. 

### Interrupts
This is a good opportunity to talk about the basic implementation of an ISR, or an Interrupt Service Routine. On an embedded system, we generally want our ISRs to be very minimal and non blocking. For this specific project, we are interrupting on a button press, but are only setting a boolean flag in the ISR instead of actually performing an action. Here's the flow for the upshift pin. This isn't going to explain how to setup the whole ISR from hardware to software, but is a general explanation of how to build a lean ISR for Arduino/MBed/CubeMX/any other framework.    

First, the microcontroller will interrupt on any short or long spike on the upshift pin, and trigger this ISR via the hardware NVIC (nested vector interrupt controller). [More info on the ARM NVIC](https://developer.arm.com/documentation/ddi0337/h/nested-vectored-interrupt-controller).

```c
void upTrig() { shouldUpShift = true; }
```

See? We do basically nothing in this function, it's a one liner that literally just sets a variable to true. Next, we check in the superloop if `shouldUpShift` is asserted, and then perform the debounce with the low pass filter discussed above: 

```c
// I cut down the superloop for illustrative purposes. There's more junk in here in the real file.
void loop() {
  if (shouldUpShift == true) {
    if (checkPin(upShiftPin, 0)) {
      upShift();
      delay(150);
    }
    shouldUpShift = false;
  }
}
```
 
