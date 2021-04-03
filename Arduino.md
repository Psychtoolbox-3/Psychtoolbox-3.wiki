Arduino and clones are very simple and very cheap single board computers with a serial over USB interface that enable digital I/O. They integrate easily into PTB with either MATLAB or Octave. They support fairly good latency command-response times. Testing as of 25th March 2021 shows that the fastest switching performance (toggling a digital port from a MATLAB function LOW↔HIGH) can be as fast as ~70µs (See [this discussion](https://psychtoolbox.discourse.group/t/serial-port-interface-code-a-performance-comparison/3781) for some example performance comparisons using different serial libraries).

https://www.arduino.cc

## MATLAB Legacy Hardware Toolbox
There is a legacy toolbox made by Mathworks, that is much faster and easier to use for standard I/O tasks than the new hardware interface they offer (not to mention a lot easier to install). You can still download this and use it to control an Arduino/Clone. It contains an Arduino server (`adio.ino`) program that handles the commands sent from MATLAB (you burn it to your board using the Arduino IDE you have to [separately download](https://www.arduino.cc/en/software/)), and a MATLAB class to interface with it. 

https://www.mathworks.com/matlabcentral/fileexchange/32374-legacy-matlab-and-simulink-support-for-arduino 

### Sending variable length TTLs without Blocking MATLAB/Octave
One simple I/O task that is common for experiment control is to send a TTL pulse with a variable length. Normally you would have to "block" MATLAB in a loop waiting for this to return. But because the Arduino is independent, you can specify the delay time and send the command and return immediately to your PTB loop. This slightly modified legacy class does just this (tested with an Arduino Uno and Seeduino Xiao):

* [Control Class](https://github.com/iandol/opticka/blob/master/communication/arduinoIOPort.m#L421)
* [Arduino sketch](https://github.com/iandol/opticka/blob/master/communication/arduino/adio/adio.ino)

## Octave Toolbox for Arduino

Octave also has a `serialport` class in the [instrument-control](https://octave.sourceforge.io/instrument-control/index.html) package, which can use the `adio.ino` server in the same way as MATLAB. 

There is also a class based toolbox that appears to cover most of the Arduino functionality directly: https://octave.sourceforge.io/arduino/index.html




