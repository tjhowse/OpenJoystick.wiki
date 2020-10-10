The 32u4s in the modules will talk to eachother via I2C on pins 2 (SDA), 3 (SCL).
Each will have a button on the PCB that, when pressed, will put the module into learn mode. At this point the user must press all buttons, throw all switches and move all analogue inputs through their range of motion. Based on the values seen on the input pins the software will store the association between analogue and digital inputs and the corresponding pin to EEPROM.

Issues:
* The module with the USB connection needs to detect this so it can become the I2C host. UDADDR & _BV(ADDEN)
* The I2C guest modules will need to generate unique addresses. The address space is only seven bits, so we'll need to detect duplicates.
* The host module will need to scan for guest modules on the bus to begin polling their values.

We'll need a button to put a module into learn mode. Modules start up without I2C addresses with an LED indicating as such. When a module is connected and the learn mode button is pressed it will assume a static i2c address, 0x01 for example. The host will be continuously sending a "set id" command on this address with a unique ID. When the module in learn mode receives this message it stores the ID in EEPROM, along with the active inputs information. After this process is complete, either after a timeout, another button press, or a reboot, the learn mode LED stops blinking or changes colour or something.

https://github.com/NicoHood/HID