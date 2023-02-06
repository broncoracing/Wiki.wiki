### Overview:

2023 CAN Baud rate: 500kHz

How will we handle CAN IDs/frame formats?
Header file?
  * Simpler
  * Harder to import into python script for visualization
    * We have a CAN ID parser from 2022 dash
    * Could do some sketchy quine wizardry?
  *DBC converted to header?
    * Supports lots of fancy scaling stuff
    * Does the ECU support dbc files?




### Old CAN IDs:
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