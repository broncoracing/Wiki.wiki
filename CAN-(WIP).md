## Overview

### 2024+ CAN Baud rates:
- IC: 500kHz (Supports CAN FD, not sure if we'll use it though)
- EV:
  - 500kHz telemetry bus (connects VCU, telemetry, dashboard, AMS, cell taps)
  - 250kHz Drive By Wire (DBW) bus (Connects only VCU, inverter, and telemetry)
VCU will serve as a bridge to transmit any critical data from the DBW bus to the telemetry bus.

### CAD Frames/IDs
CAN IDs are defined in https://github.com/broncoracing/can-ids/tree/main

This project should be included as a submodule in any firmware that uses CAN.

CAN IDs are defined in `CAN_IDS.inc`.
Example syntax:

```
FRAME(Arbitration ID, Frame Name, length in bytes);
FIELD(Frame Name, Field Name, start bit, length, multiplier, divisor, offset, SIGNED/UNSIGNED);

// Define a frame with ID 0xE0 (224 decimal), a name of "DASHBOARD_0", and a length of 4 bytes
FRAME(0xE0, DASHBOARD_0, 4);
// Define a field in the DASHBOARD_0 frame with the name "dial_0". It starts at bit 0, is 8 bits long, and has a multiplier and divisor of 1 and an offset of 0.
FIELD(DASHBOARD_0, dial_0,  0, 8, 1, 1, 0, UNSIGNED);
FIELD(DASHBOARD_0, dial_1,  8, 8, 1, 1, 0, UNSIGNED);
FIELD(DASHBOARD_0, mcu_temperature, 16, 16, 1, 10, 0, SIGNED);
```

#

Old (2023) CAN Baud rate: 500kHz

### Old (2022) CAN IDs:
CAN Baud rate: 250kHz

ones and zeros talking to each other


### CAN IDs:

| Name                 | ID   | Format | Component             | Usage                                          | Notes                             |
| -------------------- | ---- | ------ | --------------------- | ---------------------------------------------- | --------------------------------- |
| STEERING_WHEEL_ID    | 0x00 | TODO   | Steering Wheel        | shifting, DRS, aux                             |                                   |
| PE1_ID               | TBD  |        | ECU                   | RPM, TPS                                       | Legacy 29 bit extended ID from PE |
| PE6_ID               | TBD  |        | ECU                   | Battery Voltage, Air Temp, Coolant temp        | ''                                |
| BCM_STATUS_ID        | 0x14 |        | BCM                   | Neutral, ETC, Fan, water pump statuses         |                                   |
| DBW_SENSORS_ID       | 0x20 |        | ECU                   | APPS and TPS                                   |                                   |
| BRAKE_PRESSURE_ID    | 0x21 |        | ECU                   | BSE                                            |                                   |
| THERMOCOUPLE1_ID     | 0x1E |        | Thermocouple Module   | Channels 1-4                                   |                                   |
| THERMOCOUPLE2_ID     | 0x!F |        | Thermocouple Module   | Channel 5                                      |                                   |
| BRAKE_LIGHT_ID       | 0x30 |        | Brake Light           | Brake light heartbeat pulse                    |                                   |
| TELEMETRY_CONTROL_ID | 0x40 |        | Telemetry Module      | Override cooling and maybe more from telemetry |                                   |
| A2C0_ID              | 0x50 |        | Analog to CAN Modules | A2C modules                                    |                                   |
| A2C1_ID              | 0x51 |        | Analog to CAN Modules |                                                |                                   |
| A2C2_ID              | 0x52 |        | Analog to CAN Modules |                                                |                                   |
| A2C3_ID              | 0x53 |        | Analog to CAN Modules |                                                |                                   |
| A2C4_ID              | 0x54 |        | Analog to CAN Modules |                                                |                                   |
| A2C5_ID              | 0x55 |        | Analog to CAN Modules |                                                |                                   |
| A2C6_ID              | 0x56 |        | Analog to CAN Modules |                                                |                                   |
| A2C7_ID              | 0x57 |        | Analog to CAN Modules |                                                |                                   |
| DYNO_SERVO_ID        | 0x60 |        |                       | Water valve control for dyno                   |                                   |
| LAP_TIME_ID          | 0x70 |        | Lap Timer             | GPS lap timer                                  |                                   |
| GPS_LAT_ID           | 0x71 |        | Lap Timer             | GPS latitude  (NMEA)                           |                                   |
| GPS_LONG_ID          | 0x72 |        | Lap Timer             | GPS longitude (NMEA)                           |                                   |
|                      |      |        |                       |                                                |                                   |
|                      |      |        |                       |                                                |                                   |
|                      |      |        |                       |                                                |                                   |

### Helpful Resources:

- [CAN frame structure](https://www.rfwireless-world.com/Terminology/Standard-CAN-frame-vs-Extended-CAN-frame.html)

- [CAN in mbed](https://os.mbed.com/users/WiredHome/notebook/can---getting-started/)