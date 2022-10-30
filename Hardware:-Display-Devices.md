If a display is to be used just for putting some information on a
screen (e.g. for the presentation of slides), in general most devices
can be handled interchangeably, as long as the interface is supported by
the graphics hardware. If there is special concern to timing or other
aspects like color etc., it is good to have a close look on the
technical specifications of the display - and especially the general
properties of the various classes of displays existing - to determine,
whether the requirements for the intended application can be met. This
section gives the opportunity to share experience with displays and
display types with regard to application purposes, allowing others to
build upon this expertise. Additionally it shall be used to illustrate
problems and points of discussion from the PsychtoolboxForum along with
working or at least suggested solutions.

A useful site from the EPFL in Switzerland with some vision science display
recommendations and links to other sites with display tests/reviews/advice
can be found under the following link:

https://display-corner.epfl.ch

HP DreamColor 10-bit wide-gamut LCD
-----------------------------------

We have tested this device using a PR650 and a UTD photometer. We found
that the color channels are independent, with little to no additivity
errors. Less clear is that the internal gamma correction is consistent
over time. The LEDs apparently wear out fairly quickly (see HP manual),
so there is some kind of internal feedback system that is supposed to
compensate for this. Leaving the monitor on for 400 hours, however, did
result in a noticeable change in the brightness of the color channels,
necessitating a new calibration.

In addition, it appears that there may be additional internal
compensation operating over a shorter time scale, as measuring
brightness in an orderly fashion from DAC 0...1024 produces a different
luminance curve than when the same values are measured in random order
over the period of an hour. We have yet to determine exactly what causes
this. If you interleave each orderly measurement with a period of black
and color channel=max, the curve matches the one made from random order
pretty well, suggesting that the issue may involve some kind of feedback
control with the back-light (kind of like dynamic contrast) that behaves
poorly when the max luminance stays relatively constant for a long
period of time. More tests are necessary.

One strange 'issue' to know about is that the gamma curve measured over
a Display Port is quite different than the one over VGA (ie analogue).
The VGA one is squashed downward, so that the upper 10-15% of voltage
levels all produce the same (max) luminance. The overall number of
luminance steps available is probably the same, so long as you have a
high bit-depth device like BITS Plus Plus to drive the VGA signal.

The panel claims to have 10-bit resolution, but as you would expect,
it's not quite that; as with all LCDs, there is a significant loss of
resolution on the low luminance end, such that you may need to increment
5-10 DAC values before you get an actual luminance change. Roughly
speaking, the display is more like 9.7 bits.

Reported by AlanRobinson.



Samsung 3D  2233RZ 120Hz Monitor
--------------------------------

There is a draft report looking at the temporal and luminance
characteristics of the Samsung 2233Rz 120Hz 3D gaming monitor:

[http://www.activestim.com/downloads.php#lcd](https://web.archive.org/web/20150809220755/http://www.activestim.com/downloads.php#lcd)

Note, according to Samsung support, 120Hz mode is not yet compatible
with OS X.

> Until now, LCD monitors have not been used widely for research in
> vision. Despite their main advantages of continuous illumination and low
> electromagnetic emission, these monitors had problems with timing and
> reliability. Here we report that these problems are largely over with at
> least one new inexpensive 120 Hz model, whose timing and stability is on
> a par with a benchmark CRT monitor, or even better. The onset time was
> stable across repetitions, 95% confidence interval (the error) of which
> was \<0.01 ms. Brightness was also delivered reliably across repeated
> presentations (\<0.04% error) and across blocks with different durations
> (\<3% error). The LCD monitor seems suitable for many applications in
> vision research, including the studies that require combined accuracy of
> timing and intensity of visual stimulation.

Panasonic PT-AE4000U
--------------------

"claimed 10 bit resolution". In reality, less than 800 unique levels of
brightness for each color, with significant deviations from a regular
gamma curve for the brightest (\~10%) of reds and blues. Even worse, it
appears that color brightness is not independent (IE the spectral sum of
each color measured in isolation is not equal to the spectral energy of
white), by a very significant margin. Can be driven in 10 bit mode via
regular analog VGA input. 

Reported by AlanRobinson and DonMacLeod, of UCSD.


Core Video Timestamping
-----------------------

Since OS X 10.7, Apple are using Core video for timestamping buffer
swaps, previous methods were deprecated:

<https://developer.apple.com/library/mac/#documentation/QuartzCore/Reference/CVDisplayLinkRef/Reference/reference.html#//apple_ref/doc/uid/TP40010025_Developer_Docs>

These are Mario's concerns:

> My main concern is that with the CoreVideo fallback method,
> timestamping of
>
> vblank is done in a separate high priority thread, owned by the operating
> system, and this timestamping thread will compete with the psychtoolbox
> thread(s) for cpu time in the critical period immediately after the bufferswap -
> in the vblank interval. If the system is under high (enough) load and not
> equipped with enough processor cores, it could happen that the thread that is
> supposed to use the timestamps preempts or delays the thread that is used to
> create the timestamps. This wouldn't go unnoticed and would trigger ptb's
> consistency checks, warning you about broken timestamping, so there is no danger
> of recording silently wrong timestamps. But it sort of defeats the purpose of
> robust timestamping if it is only robust/functioning when there isn't much of a
> challenge in the first place. But then that is/was a problem with the older
> vbl-irq method as well, just to a lesser degree.
>
> The only really robust method on os/x under high load is the beamposition
> timestamping.
>
> ... You could cross-check with beamposition timestamping if possible
> for a little period of
>
> trust building on your machine.
>
> Screen('Preference','VBLTimestampingmode', 2);
>
> This would cry out loud if the timestamps differ by more than 1 msec.

<http://tech.groups.yahoo.com/group/psychtoolbox/message/13375>


Windows 7 85Hz limit
--------------------

With Google one can find a lot of reports of Windows 7 users having
problems with the OS restricting the refresh rate of their monitor to 85
Hz (although some users appear lucky). See [here][] for instance. With
vision researchers sticking to CRTs or DLP projectors capable of high
refresh rates, instead of the common consumer who uses 60 Hz LCDs, you
might run into this issue. Microsoft itself has [posted][] a solution,
though you'd probably be better off to have a look [here][1] (do read
the posts below, and see [this one][] and [this one][2] too). Basically,
information about the video modes supported by a display device are
stored in an EDID and transmitted to the computer at startup / plugging
in. Microsoft describes a method to override this EDID by a handcrafted
one, which might allow you to select the mode that you want, including
modes higher than 85 Hz. From what I have gathered, some users don't run
into this problem at all, but take this as a word of caution when
thinking about upgrading to Windows 7 (and also see [Mario's forum
post][] evaluating Windows 7 timing performance!).

  [here]: http://social.technet.microsoft.com/Forums/en-US/w7itprohardware/thread/e504d32e-3753-4e3b-af5d-45101564d406
  [posted]: https://learn.microsoft.com/en-us/windows-hardware/drivers/display/overriding-monitor-edids
  [1]: http://www.sevenforums.com/tutorials/7947-force-dvi-hdmi-resolutions-refresh-rates.html
  [this one]: https://www.sevenforums.com/tutorials/7947-force-dvi-hdmi-resolutions-refresh-rates-4.html#post124522
  [2]: http://nookkin.com/content/allowing-any-screen-resolution-on-vista.php
  [Mario's forum post]: http://tech.groups.yahoo.com/group/psychtoolbox/message/11552