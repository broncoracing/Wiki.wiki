## Usage

1. Ensure telemetry transmitter on the vehicle is on and transmitting (blue LED blinking rapidly). 
2. Receiver station setup: 
    - Wire the CANH, CANL, +5V, and GND wires from the telemetry receiver to the CANable tool. 
    - Plug the CANable into any of the Raspberry Pi's USB A ports
    - Power the Raspberry Pi 4 from a USB power bank using the USB C power input. (Note: the team Raspberry Pi is an early edition Pi 4, which has a known issue on the USB C power port. It will not power on when using an E-Marked/High amp cable. Ensure you are using a low power USB C cable if it doesn't turn on. MacBook cables won't work as they are E-Marked.)
    - Ensure that the LED on the receiving telemetry module is solid blue. This means it is receiving packets from the transmitter successfully. 
    - Wait 1-2 minutes for the green LED on the Pi to stop blinking (denotes the InfluxDB server is up and running). 

3. Connect a laptop or tablet to the `telePi` wifi network created by the Pi (the password is with the electronics team lead). 
4. In the browser, navigate to `telePi.local:3000`, this should bring up the Grafana interface. 
5. Enter `admin` as the username and the same password as before.
6. Select the dashboard you'd like to view, default should be `Track View`
7. We need to set the view to auto refresh, so on the top right, select the dropdown menu next to the refresh button and select `1` to make the view refresh every second. 
8. Select the button to the left which selects the time visible in the graphs. For most cases, set it to `Last 5 minutes`.

## Software Logic
The software is based on a single [Python script](https://github.com/broncoracing/TelemetryScripts/blob/main/CANtoInflux.py) which is stitching together the CANable tool and the InfluxDB database, which is configured in the Grafana GUI as a data source. 

Flow: 
* CAN message gets transmitted from a device on the car bus
* [Telemetry transmitter](https://github.com/broncoracing/CanLink-transmitter/blob/main/src/main.cpp) reads the message, and checks if it is on the [list of messages](https://github.com/broncoracing/CanLink-transmitter/blob/734ffe5a4bf1edcd8a4e2a8e2c16392acd29a27a/src/canLink_TX.h#L12) it should relay wirelessly to the base station
* If it is on the list, the transmitter node will [packetize the message, append a checksum](https://github.com/broncoracing/CanLink-transmitter/blob/734ffe5a4bf1edcd8a4e2a8e2c16392acd29a27a/src/main.cpp#L94), and [transmit it](https://github.com/broncoracing/CanLink-transmitter/blob/734ffe5a4bf1edcd8a4e2a8e2c16392acd29a27a/src/main.cpp#L61) at the programmed interval. 
* The [receiver node](https://github.com/broncoracing/CanLink-Receiver/blob/main/src/main.cpp#L85) will then receive the message and [deconstruct it](https://github.com/broncoracing/CanLink-Receiver/blob/b6a7169e67bba27494c0c390f737aef6b5f4572e/src/main.cpp#L85) into the raw CAN bus frame data. 
* The receiver will immediately [send the message](https://github.com/broncoracing/CanLink-Receiver/blob/b6a7169e67bba27494c0c390f737aef6b5f4572e/src/main.cpp#L102) over CAN to the CANable (as it was originally sent on the car)
* The Python script on the Raspberry Pi connected to the CANable will [parse the messages](https://github.com/broncoracing/TelemetryScripts/blob/18f7c7605a812f867993a87b8890da6684f0898d/CANtoInflux.py#L42), and update the correct [internal variable](https://github.com/broncoracing/TelemetryScripts/blob/18f7c7605a812f867993a87b8890da6684f0898d/CANtoInflux.py#L17). 
* Upon the elapse of a [timer](https://github.com/broncoracing/TelemetryScripts/blob/18f7c7605a812f867993a87b8890da6684f0898d/CANtoInflux.py#L40), the Pi will [push all of the latest data](https://github.com/broncoracing/TelemetryScripts/blob/18f7c7605a812f867993a87b8890da6684f0898d/CANtoInflux.py#L35) to the InfluxDB database. 

## Adding new Data
To add new data to the telemetry view, use the PCLink G4+ software to add an output frame in the ECU to transmit any sensor data. Then, update the transmitter [list](https://github.com/broncoracing/CanLink-transmitter/blob/734ffe5a4bf1edcd8a4e2a8e2c16392acd29a27a/src/canLink_TX.h#L12) to track the ID. Then, enter the code to parse the CAN frame in the [Python script](https://github.com/broncoracing/TelemetryScripts/blob/18f7c7605a812f867993a87b8890da6684f0898d/CANtoInflux.py#L42) on the Pi. 

### Example: 
``` Python
def readFrames():
    inMsg = canBus.recv()

    if inMsg.arb_id == PE1_ID: # ensure we apply the correct logic for the frame we are looking for
        rpm = ((inMsg.data[1] << 8) + inMsg.data[0]) # apply shift to combine two bytes for a 16 bit number sent as two single bytes
        addToData('rpm', rpm) # add to the InfluxDB database, tagging the data as 'rpm'
    elif # continue to parse all other frames...
```