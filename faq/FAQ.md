FAQ be here

*skeleton for now* 

<small>the fecking toc doesn’t work because Github borkage</small>

-   [How do I get PTB-3?](#downloading-psychtoolbox)
-   [[How do I get PTB-3?|#downloading-psychtoolbox]]
-   [Is PTB-3 backwards compatible with PTB-2?](#backwards-compatibility)
-   [Does Psychtoolbox work with 64-bit versions of Matlab or Octave?](#psychtoolbox-64-bit-support)
-   [Windows: Why does my virus checker complain about the PTB-3 distribution?](#virus)
-   [What's the difference between a texture, a window, and a screen?](FaqTextureWindow)
-   [What do the timestamps returned by Screen('Flip') mean?](FaqFlipTimestamps)
-   [[How do I close a screen window and return to the command line?|FAQ: Exit a Crashed Screen]]
-   [How can I skip the checks that Screen performs when it starts up?](FaqWarningPrefs)
-   [When opening an on-screen window, Psychtoolbox shows a blank screen and then nothing happens?!?](FaqBlueScreen)
-   [How do I make the initial screen black instead of white?](FaqInitialScreen)
-   [How can I take a screenshot of my stimuli?](FaqScreenShots)
-   [How to display images with transparent backgrounds?](FaqImageTransparency)
-   [How to perform keyboard check for multiple keyboards (Mac OS/X Only)?](MultipleKbcheck)
-   [How can I update Matlab figures during the experiment?](FaqMatlabFigureUpdate)
-   [How can I collect responses while repeatedly presenting/updating visual stimuli?](FaqAnimationAndResponse)
-   [How do I duplicate an offscreen window?](FaqDuplicateOffscreen)
-   [Can offscreen windows (created with 'OpenOffScreenWindow') have multiple buffers?](FaqOffscreenMultipleBuffers)
-   [Can I set TextSize (and other parameters) for all windows/screens?](FaqTextSize)
-   [How can I try to improve timing and performance of PTB-3 code?](FaqPerformanceTuning1)
-   [Is it possible to get 10-bit DAC resolution with PTB-3](Faq10BitDACs)
-   [How can I play back high-resolution high-speed video?](FaqHDvideoPlayback)
-   [How to send TTL triggers via parallel port (Win 2k/XP/Vista/7 only)?](FaqTTLTrigger)
-   [Are there known issues with Windows Vista and how to resolve them?](FaqVista)
-   [Psychtoolbox or the GetSecsTest script tell me that the clock and timers on my computer are broken! What now?!?](FaqGetSecsTestFails)
-   [When trying to play movies with Quicktime, Matlab crashes! What can i do?](FaqQuickTimeTrouble)
-   [Why does DownloadPsychtoolbox persistently fail with svn CHECKOUT and PROPFIND errors?](FaqDownloadFails)
-   [How do I add a FAQ & answer to this list?](FaqAddFaq)

---

##### Downloading Psychtoolbox

**Q:** How do I get Psychtoolbox?

**A:** Follow the [instructions provided on the website](http://psychtoolbox-3.github.io/download).

---

##### Backwards Compatibility

**Q:** Is PTB-3 backwards compatible with PTB-2 (Mac or Win)?

**A:** Not really. In developing PTB-3, it unfortunately turned out that the
imaging model of PTB-2 too tied in with Apple's QuickDraw to make it work
with OpenGL.

For example, in OpenGL a fundamental concept is buffer switching.  The contents
of a 'front' buffer are displayed while you issue commands to affect the
contents of a 'back' buffer. A single command then flips the role of the two,
allowing for quick updating of the entire display.  This concept was not part
of the PTB-2 imaging model. A consequence of this change is that if you don't
insert the flip command `(Screen('Flip', ...)` after your drawing operations, you
won't see the result. This change can take a little while to get used to, if
you've been programming in PTB-2.

However, if you must use old code written for PTB-2, you can switch
PTB-3 into a kind of compatibility mode by adding the following
command at the very top of your script:

```matlab
% Enable compatibility mode to old PTB-2:
Screen('Preference', 'EmulateOldPTB', 1);
```

This will emulate the drawing model of PTB-2

-   All drawing commands will be directed to the visible screen
    immediately, without need for the `Screen('Flip', ...)` command.
-   The `Screen('WaitBlanking', ...)` command gets re-enabled to allow
    synchronization of Matlab to the vertical retrace.

This allows to run many old PTB-2 scripts without further modifications.
However, there may be subtle differences between drawing commands
on PTB-2 and PTB-3, so this approach does not guarantee backwards
compatibility.

Although PTB-3 is not backwards compatible, there are many similarities
between it and earlier versions. It is not too hard to convert old
programs, and the ever-growing set of new demos provides examples.

Some of the comments and help text in PTB-3 explain differences between it and
older versions, but at this point we are trying to streamline these in the
interests of clarity.

---
##### Psychtoolbox 64-Bit support

**Q:** Does Psychtoolbox work with 64-Bit versions of Matlab or Octave?

**A:** Psychtoolbox works with 64-Bit versions of Matlab on all systems and
with 64-Bit Octave on Linux and OS X, as of September 2012.

---

##### Virus?

**Q:** Why does my virus checker complain about the PTB-3 distribution on Windows?

I'm getting complaints about

	Psychtoolbox\PsychContributed\.svn\text-base\nc111nt.zip.svn-base\nc.exe
	Psychtoolbox\PsychContributed\.svn\text-base\nc.exe.svn-base
	Psychtoolbox\PsychContributed\.svn\text-base\nc111nt.zip.svn-base
	Psychtoolbox\PsychContributed\nc111nt.zip\nc.exe
	Psychtoolbox\PsychContributed\nc111nt.zip

**A:** If you see this then you use an outdated version of Psychtoolbox and
should upgrade to the latest beta release.

We used to ship the `netcat` tool (a normal utility that some scanners were
allergic to) to submit registration data with the `PsychtoolboxRegistration`
function. This feature that helps us in finding funding is now implemented
using pnet.mex.

---

##### Textures, Windows, Screens

**A:** What's the difference between a texture, a window, and a screen?

See the article [[FAQ: Textures, Windows, Screens]]

---

##### How to collect responses during rapid drawing

**Q:** How can I collect responses while repeatedly presenting/updating visual stimuli?

**A:** In general use any down time between drawing the stimuli and calling
`Screen('Flip')` to check the keyboard state. (NB: polling the keyboard is one
of the less accurate methods to measure reaction times. If accuracy matters,
you should use a response box.)

Sample code is below

```matlab
% Draw target, etc, then
[targetFlipStart, targetStimOnset] = Screen('Flip', window);

% Set a stop time x seconds from the execution of this line and poll the keyboard/input device until then
stop = GetSecs + x;
while GetSecs < stop
    [keyIsDown, secs, keyCode] = KbCheck;
    if keyIsDown
        break; % End the while loop
    end
    WaitSecs(0.01); % It is a good habit not to poll as fast as possible
end
RT = secs - targetStimOnset;
```

---

##### Blue Screen

**Q:** When I call `Screen('OpenWindow')` my screen turns blue
or white and nothing happens anymore. What's wrong?

**A:** A blue screen used to be the normal behaviour, nowadays it means you use
an outdated copy of PTB. Nowadays you should get a graphical splash screen, or
a black screen if visual debugging was disabled.

---

##### Duplicate Offscreen Window

**Q:** How do you create a duplicate of an offscreen window?

**A:** You would first create an empty offscreen window of the
same size and color depth as your original offscreen window,
then copy the original windows content into the new window:

Let `origWin` be the offscreen window you want to duplicate, then

```matlab
duplicateWin = Screen('OpenOffscreenWindow', origWin);
Screen('CopyWindow', origWin, duplicateWin);
# duplicateWin is a copy of origWin.
```

---

##### Image Transparency

**Q:** How to display images with transparent backgrounds?

**A:** It is possible in PTB to display PNG images with transparent
backgrounds. It requires your image to have an alpha channel.

-   Save your image with a transparent background in PNG format and load it in Matlab.

    ```matlab
    [image map alpha] = imread('filename.png');
    ```

-   `image` is the usual `[m x n x 3]` RGB image matrix
-   `alpha` is an `[m x n x 1]` matrix with the transparency (alpha) channel
-   Stack the alpha layer on top of `image` as a 4th layer `imagename(:,:,4) = alpha;`
-   You need to enable alpha blending, so the tranparency layer gets used, 

    ```matlab
    Screen('OpenWindow');
    Screen('BlendFunction', win, GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
    ```

---

##### How do I make the initial PTB window black instead of white?

**Q:** How do I make the initial screen black instead of white?

**A:** When PTB is first loading (running it's various checks, etc.) it fills
the screen with a welcome screen. This can be a problem for experiments that
involve dark adaptation, or eye tracking.

To make this initial screen black instead of white, add this call at the
beginning of your main experiment code:

```matlab
Screen('Preference', 'VisualDebugLevel', 1);
```

---

##### How can I during the experiment update Matlab figures

**Q:** How can I update Matlab figures during the experiment?

**A:** Use the `drawnow` Matlab command whenever you want Matlab to update
it’s figure windows. This forces Matlab to redraw the handle graphics.

It is NOT recommended to use `drawnow` inside time critical loops (e.g., where
stimulus presentation is performed).

---

##### Multiple Offscreen Buffers

**Q:** Can offscreen windows (created with `OpenOffScreenWindow`) have
multiple buffers?

**A:** No. It wouldn't make sense to have multiple buffers, as this concept
refers to what is currently being shown on the display. Offscreen windows are
not shown on the display but rather hold data that may be moved to a buffer of
a display window.

---

##### How to resolve `QuickTime` problems:

**Q:** When trying to play movies with Quicktime, Matlab crashes or gives Bus
errors! What can I do?

**A:** Some video codecs ican cause bad interactions between Matlab’s JavaVM
and Quicktime.

-   Try GStreamer instead
-   Try a newer Mac OS X release
-   Use the most recent version of Quicktime.
-   Run Matlab from a terminal window in `-nojvm` mode

-   Some movie formats don't like seeking during playback, playing at a
    different rate than the normal speed or playing them backwards.  Other
    movie formats are perfectly fine with that. In our experience, the H.264
    video format proved pretty robust and reliable, efficient as well. MPEG-1
    (.mpg) and MPEG-2 can cause problems. Try to transcode to another codec.

---

##### Global Setting of `TextSize`

**Q:** Is there any simple way to set `TextSize` (or other such parameters) for
all windows/screens?

**A:** No. You have to set it for each window via the `Screen('TextSize', win,
...)` command. But that's not much work, given that most people have at most
two windows.

---

##### TTL triggers for OS X or Linux machines

There are several options to send TTL triggers

---

###### Parallel Port (Linux only)

Parallel ports are cheap and fast. 
-   [method 1](http://tech.groups.yahoo.com/group/psychtoolbox/message/13972)
-   [method 2](http://tech.groups.yahoo.com/group/psychtoolbox/message/11961)

---

###### [[LabJack]] USB Cross-platform DAQ

LabJack make a range of cheap and functional USB DAQ devices. The modern
variants (U3, U6 and U9), use a cross-platform shared [exodriver](http://labjack.com/support/linux-and-mac-os-x-drivers) that works
on both OS X and Linux, built on the current [libusb](http://www.libusb.org/). IanA has built an
interface to link the PTB and Plexon Omniplex via a LabJack U3, using both
single TTL triggers and 12-bit strobed words for communication. Please contact
him if this would be of help. See the LabJack page for more details.

###### USB to Serial Adapters

FTDI make USB to Serial adapters with cross-platform drivers that are known to
work well with `IOPort` in PTB. The fastest way to toggle a single line is to set
DTR high / low, and works quickly and reliably under OS X at least.

###### BitWhacker

The bitwhacker is a cheap yet powerful USB device, which supports serial
over USB control to toggle I/O lines:

<http://www.schmalzhaus.com/UBW32/>

<http://www.paintyourdragon.com/uc/ubw32/index.html> -- details OS X / Linux
support

Though less powerful, the wonderful [Arduino](http://www.arduino.cc/)
may also work, though timing needs to be confirmed (IanA has tried this
briefly but didn't achieve reliable timing, but this needs retesting).
Matlab interface to the Arduino is found here:

<http://www.mathworks.com/academia/arduino-software/arduino-matlab.html>

###### Measurement Devices

USB-1208 and 1608 has HID support and thus is usable under OS X at
least: <http://docs.psychtoolbox.org/Daq>

---

##### Add to the FAQ

**Q:** How do I add a FAQ & answer to this list?

**A:** It's pretty easy. Just follow the steps below.

-   First you need to create a free GitHub account and log in to edit
-   Next, go to the [[FAQ]] page (you are already here probably) and click the
    **Edit** button

-   You can type short entries that keep coming up directly on the FAQ page.
-   Longer explanations and example scripts should go on a new page and get
    linked from the [[Cookbook]]

-   You can choose your preferred markup syntax, but Markdown is preferred.

