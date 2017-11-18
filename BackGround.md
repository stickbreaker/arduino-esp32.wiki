#I2C subsystems Enhancement
#### This arduino-esp32 fork is dedicated to enhancing the I2C support for the Espressif ESP32.

Through trial and error some truths have been discovered about the ESP32 v1 chip:

* The I2C StateMachine(SM) is unforgiving.
* The SM enforces the I2C protocol rules.
    * All transactions must begin with a START and end with END.  No exceptions.
    * SCL clock stretching must not exceed approximately 2**20 CPU clock cycles (about 12ms)
    * Ownership of the bus cannot be forced.  This means that if the SM thinks it has lost an Arbitration it will not generate SCL pulses until it sees a STOP. If the Arbitration Loss was due to a unservices END command it will never release BUS Busy error.
    * The SM enforces SCL TimeOuts. If the SCL signal is held low for longer than the programmed timeout, the SM will latchup into a state where the only recovery method is to reinit the hardware. The only proven recovery from this state is by Totally releasing the peripheral then re-attaching and reloading all configurations. 
