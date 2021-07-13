## A2C / C2A IO Expander
I've designed this project to help get new EE/CS members up to speed on the FSAE electronics system. I would encourage all EE and CS members to work on all parts of this project, as it is critical for hardware people to understand software, and software people to understand hardware. Unfortunately, we will probably not have the budget to actually build these things but we will perform in depth design reviews on the project organization, hardware design, and software design. You and your team of 2-3 people (don't go larger than this, it's realistically a 1 person project). 

## The Project
Your job is to make a combo A2C C2A board. This will perform analog to CAN functionality, as well as CAN to analog functionality. Let's make it 4 channels. 2 C2A, and 2 A2C. The idea is that the board will be given a specific CAN ID, and parse out the first two bytes of the frame and write that analog value to the output pin. For simplicity, let's say that the first byte and second byte map to outputs 0 and 1. Also, let's just use a single byte/8 bit resolution and map 0-255 from 0-5v on the outputs. For example, if the CAN frame has a value of 100 in byte 0, we will write a value of (100/256)*5.0 = 1.95V to the output.  Keep in mind we will be using a 3.3v microcontroller so you'll need to find a snazzy way to amplify the output (op amp?).      

## Hardware
You'll be using Altium Designer (contact the lead for a license) to design the schematic and PCB layout for your board. The hardware should include input protection, output drivers, and robust voltage regulation. For input protection, TVS diodes will suffice. The board should be powered by a buck regulator in order to maximize efficiency, so do not use a 1117 or similar linear regulator. Take a look [here](https://github.com/broncoracing/Wiki/wiki/Hardware-Recommendations) for some recommended parts, and poke around the Bronco Racing GitHub page for existing designs. For safety, also have some way for your hardware to measure VIN and make sure it is around the expected 11-15 volts. 

Some suggestions: 
- Status LEDs for CAN and power
- Make sure you can provide up to 10mA on the analog outputs pins
- Pick some nice robust connectors
- Use 4 layers
- Keep all vias to 10/20 mil inner/outer diameter

Your board should make use of the microcontroller and CAN transceiver listed on the above page, and you will be spending a lot of time looking at the Datasheet to determine how to best set up your board. Make sure that your design is able to be debugged over SWD, as that is how we program and debug our devices. 

## Firmware
Firmware should be written in Mbed Studio, or if you wanna get fancy, use the CubeMX HAL to write the code in C at a lower level. Take a look at all of the wiki documents, and remember to use CubeMX to set up your pinouts, even if you will be writing in Mbed.     

The firmware should: 
- Boot up with the inputs and outputs in a safe state
- Verify that the input voltage is as expected (12 - 14v) 
- Respond to CAN messages in an interrupt based manner (take a look [here](https://github.com/broncoracing/Wiki/wiki/Steering-Wheel) for some explanation)
- Set the output (C2A) based on an input CAN frame format of your choosing 
- Report back the status of the input (A2C) pins over CAN every 1 millisecond, using a timer interrupt. 

---
If this sounds daunting, don't worry. This is the part where you realize that WMU's education is absolute garbage. This project will involve a ton of reading of data sheets, YouTube videos, and Googling. I would encourage groups to discuss designs and work together on some general idea for each of the above goals. We also have tons of available designs that are capable of doing most of the above items, but none that do all of them. This project should take no more than a couple of weekends if you use your resources well. I'd suggest about 6 weeks to allow for some extra time, but the lead will give you a due date.     

Compile the critical parts of your schematic, PCB layout, and code into a 30 minute powerpoint presentation, and provide PDFs of the schematic for review. All parts of the project should be stored in a GitHub repo with this format: 

```
README.md
Hardware/
├── Altium/
├── PDFs/
│   └── Schematic prints
├── Gerbers/
└── Documentation/
    └── Significant component datasheets
Firmware/
├── Project files
├── Output Binary/ELF
└── Documentation/
```

The best one will be manufactured and used on the future cars. 

Good luck!