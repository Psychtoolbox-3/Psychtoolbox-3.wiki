# Introduction

Although PTB's low-level code can measure timing of each screen flip with high precision, due to the fundamental nature of multitasking operating systems and the external hardware itself, the precise time a hardware device changes cannot be measured from the OS itself. Therefore for the confirmation of reliable timing (if that is important for your experiment), additional hardware measurements are recommended.

## Photodiodes (Photosensors)

The classical way to measure physical luminance changes on a subject display device is to attach a photodiode. Photodiodes convert light energy into electrical energy. Classic photodiodes convert light into electrical current, which you must then amplify. It is easier however to use a photodiode + built-in amplifier that outputs a voltage signal in linear proportion to light energy. This voltage signal can be recorded and viewed more easily. An example photosensor is the [TAOS TSL-251R](https://www.farnell.com/datasheets/301932.pdf):

![TSL251R](https://user-images.githubusercontent.com/153905/211438840-5149f336-dcfd-45c9-ae84-4f2a22970e27.png){width=500px}

You supply it with 2-5V in, and it then provides a scaled `OUT`. It has a rise-time of ~70µs, which should faster than required. If the backlight of your display is too bright (i.e. black is still too bright), you can use the less sensitive TSL-252R (7µs risetime), or use a neutral density filter. If you use an [[Arduino]] you can both provide the required voltage in and record / transform the analog signal out. Light to voltage photosensors are made by several different companies. You can record the analog signal directly into you data collection equipment so that the timing data is stored with your other data, or transform the voltage to a TTL.

## Custom hardware

### [ViewPixx](https://vpixx.com/products/viewpixx/) / [Display++](https://www.crsltd.com/tools-for-vision-science/calibrated-displays/displaypp-lcd-monitor/)

Both of these custom displays provide microsecond precise digital I/O and display onset. For digital I/O the Viewpixx is synced to the flip itself whereas the Display++ you must send the command (called t-lock) one flip before the required signal change.

### RTBox

[Xiangrui Li](https://github.com/xiangruili) makes a realtime response box optimised for PTB. It includes sensor ports for both photodiodes and sound sensors. [Read the documentation here](https://github.com/xiangruili/RTBox).
