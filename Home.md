# Welcome to the Stickbreaker Fork of the Arduino-ESP32 environment.

This fork is dedicated to I2C communications improvement.  

The current (18MAR2018) [Main Branch](https://github.com/espressif/arduino-esp32/commit/3a4ec66d41615cbb1c3e830cb6e761cdc4cca9d3) of [arduino-esp32](https://github.com/espressif/arduino-esp32) has rudimentary I2C support. The main branch uses a polling model to monitor the i2c hardware peripheral for status changes.  It does not implement a interrupt service routine to respond to the hardware, so it is very very timing sensitive. 

My fork is based on a queue driven interrupt model.  

* [Back Ground discussion](https://github.com/stickbreaker/arduino-esp32/wiki/BackGround-ESP32-Errata-and-Discoveries)
* [Future directions: Driver Model](https://github.com/stickbreaker/arduino-esp32/wiki/I2C-DriverModel-Thoughts)
* [MultiMaster Considerations](https://github.com/stickbreaker/arduino-esp32/wiki/Multi-Master-Considerations)
* [Resistor Pullup Value Considerations](https://github.com/stickbreaker/arduino-esp32/wiki/Pullup-Values)
* [Signal Glitch and Initialization issues](https://github.com/stickbreaker/arduino-esp32/wiki/Signal-Glitch-and-Initialization)
* [Slave Mode, Initial Thoughts](https://github.com/stickbreaker/arduino-esp32/wiki/Slave-Mode)
