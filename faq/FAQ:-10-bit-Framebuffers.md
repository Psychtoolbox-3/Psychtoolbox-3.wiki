**Q:** What is the status of 10-bit frame buffer support under Windows?

**A:** Recent version of PTB 3 support this, given the right hardware.

To test your hardware, enter the following code in Matlab, which abort with an
error if 10 bit color is not supported by your drivers/hardware:

```matlab
AdditiveBlendingForLinearSuperpositionTutorial('Native10Bit')
```

Some ATI card supports 10-bit color internally (no Matlab errors with
the above test) but only show 8-bit resolution on output over VGA.  You can
use `TestBitDepth.m` to test if you are getting actual 10-bit resolution on
output.

###### Tested and known to work

-   ATI V7600 Fire GL, Linux (Ubuntu 11.04), ATI Binary Drivers 8.872,
    connected via VGA, and "enable deep color=auto" (force causes it to fail).
    You also need to call `Screen('Preference','ConserveVRAM', 2\^21)`, or you
    only see 8-bit resolution. Reported by Alan Robinson.
-   NIVIDA PNY FX1800 + HP dream color (WinXP), connected via display port, and
    with the "force 10 bit per component" 3D profile selected in the NVIDIA
    control panel. Reported by Alan Robinson.
-   NIVIDA PNY FX1800 + DVI to VGA (WinXP), connected to a CRT.  Actually, this
    doesn't always work; recently the same hardware has started to refuse to
    initialize 10 bit mode, for no explicable reason. Also tested and did not
    work: Display Port → HP active VGA converter, HPDreamColor connected via
    dual link DVI→HDMI adapter, or DisplayPort→HDMI adapter (in all cases,
    screen fails to initialize in 10-bit native mode). Reported by Alan
    Robinson.
-   NIVIDA Quadro FX580 and PNY Quadro 600 (Win7), connected to a CRT or LCD
    via VGA. It is surprising that the LCD can show 8+ bits.  Reported by
    Xiang-Rui Li.

###### Tested without success

-   ATI V7600 Fire GL, WinXP, drivers FirePro\_8.83.5.4\_XP32\_119544
    and FirePro\_8.543\_XP32\_71427. PTB was able to enable the 10bit
    frame buffer, but when rasterized to a CRT over VGA only 8 bit
    resolution was actually visible. Reported by Alan Robinson.
-   NVIDIA Geforce 8600 GT (WinXP). Reported by Alan Robinson.
-   NVIDIA Quadro FX580 and PNY Quadro 600 under WinXP. The PTB demo
    exits with error even after above 3D setting change by Alan Robinson.
    Under Win7, there is no PTB error, but none of the DVI or
    DisplayPort can give 8+ bits on LCD. Reported by Xiang-Rui Li.

###### General Info on 10 bit color support from the manufacturers

AMD/ATI on Windows only supports it on FireGL with its proprietary drivers:

<http://www.amd.com/us/Documents/10-Bit.pdf>

NVIDIA only supports it on the Quadro on Windows, but on all modern GeForce/Quadro
cards under Linux with the proprietary display drivers installed: 

<http://www.nvidia.com/docs/IO/40049/TB-04701-001_v02_new.pdf>

**Q:** What is the status of 10bit frame buffer support under OS X?

**A:** May work on macOS 10.12 with a few select models of AMD graphics cards, e.g.,
in some Retina iMac 2014/2015 models and the MacPro 2013, but those machines are
usually totally broken wrt. visual stimulation timing. On some other machines, macOS
fakes 10 bit via a proprietary dithering algorithm which breaks visual stimulation
timing and has worriesome properties for low level stimuli, so not recommmended at
all for most applications. In general macOS is not recommended at all for visual
stimulation requiring trustworthy precise timing or > 8 bit output, or reliable
gamma calibration.

**Q:** What is the status of 10bit frame buffer support under Linux?

**A:** PTB supports 10 bit output on almost all AMD gpu's manufactured since
about 2007 under Linux with open-source display drivers, with 10 bit over native VGA
or DVI-I connectors for cards with builtin DACs, simulated 10 bit via dithering on DVI
digital, and HDMI/DisplayPort 8 bit panels. True 10 bit are also supported on deep-color
capable displays over DisplayPort or HDMI after suitable setup of the open-source drivers via PsychLinuxConfiguration. However, some modern cards may no longer have 10 bit DACs
for 10 bit output over VGA, and active DisplayPort to VGA adapters are quite often
only 8 bit capable, as the DAC is inside the adapter and its precision depends on
the vendor/model of the adapter not the graphics card.

NVIDIA supports 10 bit over builtin analog VGA and DisplayPort on all modern GeForce/Quadro
cards under Linux with the proprietary display drivers installed, but the status for HDMI
is unknown, and over DVI only simulated 10 bits via dithering are possible.


The story overall is complicated in that various hardware constraints can cause modern
graphics cards to fallback to 8 bpc even if they are in principle capable of 10 bit output,
e.g., if a too high video resolution or refresh rate is selected for a given gpu or display
connection, or the display provides faulty EDID information about its capabilities. While
Linux should give you the best chance of high quality 10 bit output, you must always
double-check with a photometer. Also read all the background information in the help of the
PsychImaging command where it refers to native 10 bit framebuffers. The Psychtoolbox forum
contains various discussion threads about this topic.
