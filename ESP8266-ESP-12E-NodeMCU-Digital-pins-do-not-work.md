When instantiating a pin variable in your ArduinoIDE like so 

    int pin = 0;

    void setup() {
     pinMode(pin, INPUT_PULLUP);
    }

chances are your setup will not be working connecting your sensor to D0, since the development board pin number does not match the GPIO number of the board:

[[https://github.com/m-steger/wiki/wiki/Lolin-Node-MCU-IO-Pin-Map-Arduino-IDE.png|alt=Image's gone :(]]