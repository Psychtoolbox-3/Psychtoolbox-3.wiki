Arduino and clones are very simple and very cheap single board computers with a serial over USB interface that enable digital (and some analog) I/O. They integrate very easily into PTB using either MATLAB or Octave. They support low-latency command-response times. Testing as of 25th March 2021 shows that the fastest switching performance (toggling a digital port from a PTB+MATLAB function LOW↔HIGH) can be as fast as ~70µs (see [this discussion](https://psychtoolbox.discourse.group/t/serial-port-interface-code-a-performance-comparison/3781) for some example performance comparisons).

https://www.arduino.cc

### Board with some testings confirmation using PTB

* [Classic Arduino Uno rev3](https://store.arduino.cc/products/arduino-uno-rev3) - very reliable board, but relatively slow for command-response.
* [Seeeduino Xiao](https://wiki.seeedstudio.com/Seeeduino-XIAO/) — very fast and tiny board compatible with Arduino sketches.
* [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) — very fast and capable board. There is support for Arduino sketches via https://github.com/earlephilhower/arduino-pico. Even faster than the Xiao testing via PTB's `IOPort`.

## Software interface: MATLAB Legacy Hardware Toolbox (also works on Octave)
There is a legacy toolbox made by Mathworks, that is much faster and easier to use for standard I/O tasks than the current hardware interface they offer (not to mention _a lot easier to install_). It contains an Arduino server (`adio.ino`) program that handles the commands sent from MATLAB; you burn it to your board using the Arduino IDE you have to [separately download](https://www.arduino.cc/en/software/), and a MATLAB class to interface with it. 

https://www.mathworks.com/matlabcentral/fileexchange/32374-legacy-matlab-and-simulink-support-for-arduino 

### Sending variable length TTLs without Blocking MATLAB/Octave
One simple I/O task that is common for experiment control is to send a TTL pulse with a variable length. Normally you would have to "block" MATLAB in a loop waiting for this to return. But because the Arduino is independent, you can specify the delay time and send the command and return immediately to your PTB loop. This slightly modified legacy class does just this (tested with an Arduino Uno and Seeduino Xiao):

* [Control Class](https://github.com/iandol/opticka/blob/master/communication/arduinoIOPort.m#L340)
* [Arduino sketch](https://github.com/iandol/opticka/blob/master/communication/arduino/adio/adio.ino)

## Octave Toolbox for Arduino

MATLAB's legacy toolbox works well on Octave (testing using PTB's `IOPort`). Octave also has a `serialport` class in the [instrument-control](https://octave.sourceforge.io/instrument-control/index.html) package, which can also use the `adio.ino` server in the same way. 

In addition there is also separate class based toolbox that appears to cover most of the Arduino functionality directly: https://octave.sourceforge.io/arduino/index.html — though how it compares under PTB is unknown.






