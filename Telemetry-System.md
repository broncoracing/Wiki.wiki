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