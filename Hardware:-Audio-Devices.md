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
many sound playback problems and crashes due to some significant bugs
and design flaws in their implementation.

PTB-3's sound driver `PsychPortAudio` tries to address this issues
by providing a sound driver specifically designed for the needs of
psychophysics. Currently the driver can play back multi-channel sound
(on multi-channel sound hardware), and it supports audio recording and
simultaneous recording and playback (full duplex mode), also from
multiple channels on multi-channel hardware.

The current driver (as shipped with PTB-3 `beta`) supports 64-Bit Microsoft
Windows 7 to Windows 10, 64-Bit `macOS` versions 10.11.6 to High Sierra
10.13.6 on `IntelMac`, as well as 32/64-Bit `GNU/Linux` and Raspbian on the
RaspberryPi (tested with Ubuntu Linux versions 16.04 to 18.10, on a variety
of 64-Bit Intel systems).

The current driver provides two different classes of sound output,
*normal* playback mode and *low-latency, high precision* mode.
*Normal* mode should allow for reliable, glitch free sound playback
with low processor load on the widest possible variety of sound hardware.
*Low latency, high precision* mode is optimized for low sound onset latencies
and high precision of sound onset at requested times, prioritizing that goals
over any other goals (e.g., low system load). This high precision mode works
very well out of the box on standard Macintosh computers with `OS/X`, as well
as on standard PC's under `GNU/Linux`. It should also work reasonably well
on Windows 10 with Psychtoolbox 3.0.15 and later by use of Microsofts WASAPI
sound API (lightly tested) with a fallback to Windows driver model kernel
streaming (untested!).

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
3.0.15 or later for use of WASAPI on Windows, or switch to Linux.
