Arduino and clones are very simple and very cheap single board computers with a serial over USB interface that offer digital I/O. They integrate easily into PTB with MATLAB or Octave. They offer fairly good latency command-response times.

https://www.arduino.cc

## MATLAB Legacy Hardware Toolbox
There is a legacy toolbox made by Mathworks, that is much faster and easier to use for standard I/O tasks than the new hardware interface (not to mention a lot easier to install). You can still download this and use it to control the Arduino. It contains an Arduino server (`adio.ino`) that handles the responses (you burn it to your board using the Arduino IDE), and a MATLAB class to interface with it. 

https://www.mathworks.com/matlabcentral/fileexchange/32374-legacy-matlab-and-simulink-support-for-arduino 

See [this discussion](https://psychtoolbox.discourse.group/t/serial-port-interface-code-a-performance-comparison/3781) for some example performance comparisons using different serial libraries.

### Sending variable length TTLs
One simple I/O task that is common for experiment control is to send a TTL pulse with a variable length. Normally you would have to "block" MATLAB in a loop waiting for this to return. But because the Arduino is independent, you can specify the delay time and send the command and return immediately to your PTB loop. This slightly modified legacy class does just this (tested with an Arduino Uno and clones):

* [Control Class](https://github.com/iandol/opticka/blob/master/communication/arduinoSerialPort.m#L421)
* [Arduino sketch](https://github.com/iandol/opticka/blob/master/communication/arduino/adio/adio.ino)

## Octave Toolbox for Arduino

Octave also has a `serialport` class in the [instrument-control](https://octave.sourceforge.io/instrument-control/index.html) package, which can use the adio.ino server in the same way as MATLAB. There is also a class based toolbox that appears to cover most of the Arduino functionality directly:

https://octave.sourceforge.io/arduino/index.html




