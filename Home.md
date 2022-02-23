# Purpose
This project allows you to use the Tinkerforge WARP firmware as an alternative for the [EN+ 11kW Smart Home Series wallbox](https://www.en-plustech.com/smart-home-series-ce.html) (AC011K-AE-25) which is available for example from Autoaid as Intelligent Wallbox 11kW and from Enkratek as Power Dot Eco.

The AC011K-AE-25 mainboard contains two microprocessors with the following tasks:

**GD32F103 (GD)**
* communication with the car
* Over current protection
* Residual current protection
* Ground protection
* Surge protection
* Over/Under voltage protection
* Over/Under frequency protection
* Over/Under temperature protection
* Metering of voltages, currents and energy
* Relais control

**ESP32 WROVER**
* WiFi communication
* Start and stop the charging process
* Control the charging power limit
* SD card access
* CAN interface
* RS485 interface

Additionally there is an **interface board** providing the following functions:
* RFID card reader
* LED status signalling

The GD communicates with the ESP32 and the interface board over seperate serial UART connections.

# Why to use an alternative firmware
The original ESP firmware needs an internet connection to talk to a central OCPP server. Controling and monitoring the charging process is done from a smartphone APP that also communicates with that central server. This may be usefull for companies billing their customers for all charging sessions. For private use, however, you might not want to store all your access and transaction data on a central server.

In the alternative WARP firmware, the ESP32 runs a web server allowing access to its user interface through any standard web browser available on your smart phone, tablet or PC. It can connect to your home WiFi network or provide its own network as an access point. Monitoring and controlling the charging session is also possible through APIs.

# Safety first
Note that we are replacing only the ESP32 firmware. All security relevant features provided by the GD chip remain in place.
Depending on when and where you bought your wallbox, also the GD chip might have different firmware versions. We are confident that our ESP32 alternative firmware will work with all those GD firmware versions. If needed, our ESP32 firmware can directly flash the GD chip with a supported one.

# Backing up what you have
It is always a good idea to first back up the original firmwares to have a safe way back.

Backing up the GD chip content is optional and only recommended if you plan to flash also that chip. A cheap ST Link V2 Mini STM32 USB programming unit in connection with the STM32 ST-LINK utility does the trick.
1. Connect the programming unit pins GND, SWCLK and SWDIO to GND, JTCK and JTMS on the wallbox mainboard respectively.
2. Connect the programming unit to the PC, power up the wallbox and start the STM32 ST-LINK utility.
3. Enter address 0x8000000, size 0x80000, data width 32 bits.
4. Connect to the target, read the content and save it as a file.

For backing up and programming the ESP32, you need a USB to serial converter and esptool. There are tons of howtos for this on the web. With the Python command line version of esptool you can proceed like this:
1. Connect GND, TxD, RxD of the USB to serial converter to GND, RXD0, TXD0 of the wallbox mainboard respectively. Be sure that TxD connects to RXD0 and RxD to TXD0.
2. Connect GPIO0 to GND to force the ESP32 into programming mode.
3. Plug in the converter to your PC and power up the wallbox.
4. Open a command line interface and enter `esptool.py --baud 460800 --port COM3 read_flash 0x0 0x800000 ESP-backup-8MB.bin`
> If esptool fails to connect, check the USB port number and press the reset button on the wallbox mainboard again.
> The flash content should be saved to a file named ESP-backup-8MB.bin.

# Flashing the alternative firmware
1. To flash the WARP firmware, continue with first erasing the existing content: `esptool.py --chip esp32 erase_flash`
2. Then download the latest ESP32 firmware and flash it: `esptool.py --baud 460800 --port COM3 --flash_freq 40m -z --flash_mode dout --flash_size detect 0x1000 <filename>.bin`
3. Disconnect GPIO0 from GND and press the reset button on the wallbox mainboard or power it off and on to start the alternative firmware.
4. Connect to the new WiFi Network **warp8enplus-** and open http://10.0.0.1 in a web browser for testing or configuring your wlan settings.
5. Enjoy!

# The way back
If you should want to return to the saved ESP32 firmware version proceed as follows:
1. Connect GPIO0 with GND to get the ESP32 into programming mode by resetting it.
2. Erase the existing content: `esptool.py --chip esp32 erase_flash`
3. Flash the saved firmware: `esptool.py --chip esp32 --port COM3 write_flash -z --flash_size detect 0x0 ESP-backup-8MB.bin`
4. Disconnect GPIO0 from GND and press the reset button on the wallbox mainboard or power it off and on to get back to where you came from.
You will have to reconnect the wallbox to your wifi network again.

# Known issues
Since this is a beta version, a number of functions are not yet implemented or lead to strange effects. Some of these issues are:
* Time is set to some date in the past.
* The AP mode can not be swithed off.
* Using the 16A button might show an error message.
* Meter data is only shown in the log.
* RFID handling is not implemented. Currently any RFID card can be used to start or stop the charging session.
* DNS is not working. Use IP addresses for now.

 
