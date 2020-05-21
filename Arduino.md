Arduino and clones are very simple single board computers that offer digital I/O and are easy to control using serial over USB commands. They integrate easily into PTB with MATLAB or Octave.

## Legacy Hardware Toolbox (MATLAB)
There is a legacy toolbox made by Mathworks, that is much faster and easier to use for standard I/O tasks than the new hardware interface (not to mention a lot easier to install). You can still download this and use it to control the Arduino. It contains an Arduino server (`adio.pde`)that handles the responses, and a MATLAB class to interface with it. 

https://www.mathworks.com/matlabcentral/fileexchange/32374-legacy-matlab-and-simulink-support-for-arduino 

### Sending variable length TTLs
One simple I/O task is to send a TTL pulse with a variable length. Normally you would have to "block" MATLAB in a loop waiting for this to return. But because the Arduino is independent, you can specify the delay and then send the command and return immediately to your PTB loop. This slightly modified legacy class does just this:

https://github.com/iandol/opticka/blob/master/communication/arduinoLegacy.m#L555
https://github.com/iandol/opticka/blob/master/communication/adio/adio.ino

