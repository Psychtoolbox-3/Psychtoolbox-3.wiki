#### TTL triggers via USB

**Q:** Which USB interface can I use for sending (or possibly receiving) TTL triggers?

**A:** See the following list. Most solutions listed below should work on all platforms, but exceptions might confirm the rule.


---
##### [[LabJack]] USB Cross-platform DAQ

LabJack make a range of cheap and functional USB DAQ devices. The modern
variants (U3, U6 and U9), use a cross-platform shared [exodriver](http://labjack.com/support/linux-and-mac-os-x-drivers) that works
on both OS X and Linux, built on the current [libusb](http://www.libusb.org/). IanA has built an
interface to link the PTB and Plexon Omniplex via a LabJack U3, using both
single TTL triggers and 12-bit strobed words for communication. Please contact
him if this would be of help. See the LabJack page for more details.

---
##### USB to Serial Adapters
FTDI make USB to Serial adapters with cross-platform drivers that are known to
work well with `IOPort` in PTB. The fastest way to toggle a single line is to set
DTR high / low, and works quickly and reliably under all operating systems.

---
##### BitWhacker
The bitwhacker is a cheap yet powerful USB device, which supports serial
over USB control to toggle I/O lines, which can be easily controlled via
a USB-serial-port:

<http://www.schmalzhaus.com/UBW32/>

<http://www.paintyourdragon.com/uc/ubw32/index.html> – details OS X / Linux
support

---
##### Arduino solutions 
Though less powerful, the wonderful [Arduino](http://www.arduino.cc/) also works.<br/>
Note, however, that most Arduino platforms use a µ-controller with a separate USB controller, which means that some time gets lost by the onboard communication between these two controllers. This is not the case though for the Arduino MICRO and the Arduino LEONARDO, which makes these two have the lowest communication latency and jitter.


A Matlab interface to the Arduino is found here:

<http://www.mathworks.com/academia/arduino-software/arduino-matlab.html>

This Matlab interface seems to provide a powerful programming framework which also means that it comes with quite some overhead. Maybe not the right thing for time-sensitive triggers. Note that use of the Matlab interface would make your code non-portable to GNU/Octave!

---
##### NEUROSPEC's MMB Trigger Box
([www.neurospec.com](https://www.neurospec.com))<br/>
This USB interface provides an 8bit output port that is plug- and pin-compatible to a standard parallel port. The box contains an Arduino MICRO and uses standard Arduino drivers, so it should work with any operating system. The box appears as serial port and trigger codes are sent to this serial port using PTB's `IOPort` function. The trigger codes appeared with a delay of max. 180µs at the device output port (as measured with a Windows 7 machine), however the actual maximum delay over USB can be highly operating system and hardware specific. In pulse mode (default, set by hardware jumper) the device automatically resets the outputs to 0 after 8ms.

_Example for Windows (assuming the Arduino appears as COM4):_
```matlab
%--- On a Mac, replace 'COM4' by something like '/dev/cu.usbmodem1431'
%--- On Linux, replace 'COM4' by something like '/dev/ttyUSB0'
%--- The FindSerialPort() function usually helps detecting the correct port name.
com = IOPort('OpenSerialPort', 'COM4', 'DTR=1');
%--- Toggle each outport bit once
for i=0:7
  pause(1);
  IOPort('Write', com, uint8(2^i));
end
IOPort('Close', com);
```

---
##### MCC Measurement Devices
MCC's USB-DAQ boxes of models USB-1208FS, USB-1608FS, USB-1024LS, and USB-1408FS have HID support. They are reported to generally work well under Linux and Windows with Psychtoolbox Daq toolbox, whereas especially DaqAInScan() functionality for background analog data acquisition is severely broken under Apple OSX due to operating system USB bugs. Basic trigger emission should work on OS X though.

There can be considerable variance in the latency to output with the USB-1208FS. On average you may get sub-millisecond latencies from the moment you call a PTB Daq function to the moment the output voltage changes. But now and then you will get a 10 to 20 millisecond latency.

See: <http://docs.psychtoolbox.org/Daq>