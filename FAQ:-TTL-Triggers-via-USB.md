#### TTL triggers via USB

**Q:** Which USB interface can I use for sending (or possibly receiving) TTL triggers?

**A:** See the following list. Most solutions listed below should work on all platforms, but exceptions might confirm the rule.


---
##### [[LabJack]] USB Cross-platform DAQ

[LabJack](https://labjack.com) make a range of cheap and functional USB DAQ devices, with good support and small easy-to-install drivers. There are two series, the classic U series and more modern T series. The T series uses a cross-platform (Linux / macOS / Windows) [LJM library](https://labjack.com/pages/support?doc=/software-driver/installer-downloads/ljm-software-installers-t4-t7-digit/). The U series (U3, U6 and U9), use a cross-platform shared [exodriver](https://labjack.com/pages/support?doc=/software-driver/installer-downloads/exodriver/) that works
on both macOS and Linux, built on the current [libusb](http://www.libusb.org/). IanA has built an
PTB interface for the T4 and U3/6, using both
single TTL triggers and 8 to 12-bit strobed words for communication. Please contact
him if this would be of help. See the [[LabJack]] page for details.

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
##### [[Arduino]] solutions 
Many [Arduino](http://www.arduino.cc/) and clone boards work well.
For classic boards that use a µ-controller with a separate USB controller, some time gets lost by the onboard communication between these two controllers. This is not the case though for e.g. Arduino MICRO or the Arduino LEONARDO.

There are several ways to communicate with Arduino boards via MATLAB. Mathworks has a fast [legacy interface](https://www.mathworks.com/matlabcentral/fileexchange/32374-legacy-matlab-and-simulink-support-for-arduino) and [comprehensive, but **very** slow package](http://www.mathworks.com/academia/arduino-software/arduino-matlab.html). For command-response use, the official package has an unacceptable 30ms or so latency, and therefore the legacy package is recommended. When using IOPort and the legacy package, command-response switching time on the order of [0.4ms or faster can be achieved](https://psychtoolbox.discourse.group/t/serial-port-interface-code-a-performance-comparison/3781/20). See the [[Arduino]] wiki page for the details. The legacy interface works well under Octave too.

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
MCC's USB-DAQ boxes of models USB-1208FS (bot **not** the USB-1208FS Plus), USB-1608FS, USB-1024LS, and USB-1408FS have HID support. They are reported to generally work well under Linux and Windows with Psychtoolbox Daq toolbox, whereas especially DaqAInScan() functionality for background analog data acquisition is severely broken under Apple OSX due to operating system USB bugs. Basic trigger emission should work on OS X though.

There can be considerable variance in the latency to output with the USB-1208FS. On average you may get sub-millisecond latency from the moment you call a PTB Daq function to the moment the output voltage changes. But now and then you will get a 10 to 20 millisecond latency.

See: <http://docs.psychtoolbox.org/Daq>