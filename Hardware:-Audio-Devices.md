### General overview:

For many studies in the area of audio perception and audio-visual
integration it is important to be able to play back sound signals with a
low onset latency and/or at precisely defined points in time, e.g., in
exact synchrony to the onset of a visual or tactile stimulus.

Standard sound drivers and output functions as provided by Matlab (e.g.,
`sound`, `soundsc`, `wavplay`, `audioplayer`, `SND`), as well as the sound
drivers of many other psychophysics toolkits, are not really well suited
for low latency sound playback with high timing precision, because they
don't provide mechanisms for timed sound onset, timing control or low
latency operation. Their sole purpose is to make it simple to playback a
sound, without any special emphasis on high efficiency or precise
timing. Apart from that, Matlabs sound drivers have been the cause of
many sound playback problems and crashes in the past, due to some significant
bugs and design flaws in their implementation.

PTB-3's sound driver `PsychPortAudio` tries to address this issues
by providing a sound driver specifically designed for the needs of
psychophysics. Currently the driver can play back multi-channel sound
(on multi-channel sound hardware), and it supports audio recording and
simultaneous recording and playback (full duplex mode), also from
multiple channels on multi-channel hardware.

The current driver (as shipped with current PTB-3 `beta`) supports 64-Bit
Microsoft Windows 10 and later, 64-Bit `macOS` versions 10.11.6 and later
on `IntelMac`, as well as 32/64-Bit `GNU/Linux` and RaspberryPi OS on the
RaspberryPi (tested with Ubuntu Linux versions 20.04 to 22.04, on a variety
of 64-Bit Intel systems).

The current driver provides two different classes of sound output,
*normal* playback mode and *low-latency, high precision* mode.
*Normal* mode should allow for reliable, glitch free sound playback
with low processor load on the widest possible variety of sound hardware.
*Low latency, high precision* mode is optimized for low sound onset latencies
and high precision of sound onset at requested times, prioritizing that goals
over any other goals (e.g., low system load). This high precision mode works
very well out of the box on standard Intel Macintosh computers with `macOS`,
as well as on standard PC's under `GNU/Linux`. It should also work reasonably
well on Windows 10 with Psychtoolbox 3.0.15 and later by use of Microsofts WASAPI
sound API (lightly tested) with a fallback to Windows driver model kernel
streaming (untested!).

### Disclaimer: No testing of pro / multi-channel hardware on any OS by us:

Please note that due to lack of funding by our users, we can not and have not tested
any dedicated professional or multi-channel soundcards on any operating system since
at least the year 2012. Only some simple Intel HDA compliant onboard sound chips in
some laptops, PC's and Macs are tested infrequently, iow. the very cheap and basic
stereo stuff. Due to the high demands of auditory stimulation for neuroscience, just
because a soundcard is nominally working for typical use by a typical user, this does
not mean it will also work as well - or at all - for use with Psychtoolbox for more
complex auditory stimulation. This is a problem that could be fixed with proper funding.

### Windows:

On MS-Windows with the old, archived (*and now completely unsupported!*) Psychtoolbox
version 3.0.14 and earlier versions it needed special hardware drivers on the
Windows platform, so called ASIO ® drivers to get similar performance on that
operating system with some more high-end sound hardware.

*Disclaimer: "ASIO is a trademark and software of Steinberg Media Technologies GmbH."*

Therefore in past Psychtoolbox v3.0.14 and earlier versions, the `PsychPortAudio` driver
was able to take advantage of ASIO ® by optional installation of a special portaudio.dll
which was downloadable by you from a link on this web page. The DLL was not part of the
standard old Psychtoolbox distributions due to licensing restrictions wrt. ASIO ®.

Unfortunately, in order to allow me to continue to provide that DLL for download,
Steinberg GmbH wanted me to sign a new updated license agreement, whose terms i find
unacceptable, as it would put too much burden on myself and the project and lack any
future-proofness. Therefore as of December 2018 i will no longer provide that
DLL for download, and all past, current and future Psychtoolbox versions hereby lose
ASIO ® support. If you need reasonably good sound support, either upgrade to Psychtoolbox
3.0.15 or later for use of WASAPI on Windows, or switch to Linux. Note that the new
WASAPI backend is only lightly tested on basic stereo onboard sound chips, not on any
pro or multi-channel soundcards, due to lack of funding by our users.

### macOS:

Basic audio timing has been verified on some Intel Macs with their built-in simple
stereo sound chips. No recent testing has been performed with pro or multi-channel
soundcards, due to lack of funding by our users. The untested assumption is that
stuff should work reasonably with macOS CoreAudio compatible 3rd party hardware.

### Linux:

Basic audio timing has been verified on some Intel Macs, PC's and PC laptops with
their built-in simple stereo HDA sound chips, as well as with some cheap stereo USB
soundcards in the < 20 Euros price segment. No recent testing has been performed with
any pro or multi-channel soundcards, due to lack of funding by our users. The untested
assumption is that stuff should work reasonably well with audio hardware supported by
Linux. However, for complex pro or multichannel applications, your mileage may vary and
sometimes special tweaks are neccessary to make it work with Psychtoolbox PsychPortAudio
driver, even if the hardware generally works for typical desktop use under Linux. This is
because our driver uses special lower level methods of accessing the sound hardware in
order to provide lowest latency, control and timing precision, whereas most standard
desktop sound applications don't need that type of access and control.

[A list of sound cards in various price ranges that are nominally supported by Linux
to various degrees can be found under this link: https://wiki.linuxaudio.org/wiki/hardware_support](https://wiki.linuxaudio.org/wiki/hardware_support) None of this information has been verified for completeness or
correctness by us at all, so take this as a guideline at best.

As far as USB sound interfaces are concerned, in theory any USB audio class compliant
USB sound interface should work well under Linux, as well as macOS and Windows. In
practice this may not always be the case, or not all features of the sound interface
may work properly, due to omissions, mistakes and bugs in the hardware or firmware
design by the sound hardware vendors. So this is just a guideline and you should try
to research compatibility with a specific USB sound card model yourself.

The following is a list of user-contributed test reports about their experiences with
various sound interfaces, with absolutely no guarantee for correctness or completeness
by the Psychtoolbox developers - none of this has been verified by us officially:

* Dear user: Your contribution goes here!