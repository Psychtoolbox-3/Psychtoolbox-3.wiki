 -  HP DreamColor 10-bit wide-gamut LCD
 -  Samsung3D Samsung 2233RZ 120Hz Monitor
 -  LCD Projectors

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


Samsung 3D 120Hz monitor
------------------------

There is a draft report looking at the temporal and luminance
characteristics of the Samsung 2233Rz 120Hz 3D gaming monitor:

<http://www.activestim.com/downloads.php#lcd>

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
regular analog VGA input. (Reported by AlanRobinson and DonMacLeod, of
UCSD).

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
  [posted]: http://www.microsoft.com/whdc/device/display/edid_over.mspx
  [1]: http://www.sevenforums.com/tutorials/7947-force-dvi-hdmi-resolutions-refresh-rates.html
  [this one]: http://www.sevenforums.com/124522-post33.html
  [2]: http://nookkin.com/content/allowing-any-screen-resolution-on-vista.php
  [Mario's forum post]: http://tech.groups.yahoo.com/group/psychtoolbox/message/11552
