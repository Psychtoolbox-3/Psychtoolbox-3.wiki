-   [How do I get PTB-3?](FAQ#downloading-psychtoolbox)
-   [Is PTB-3 backwards compatible with PTB-2?](FAQ#backwards-compatibility)
-   [Does Psychtoolbox work with 64-bit versions of Matlab or Octave?](FAQ#psychtoolbox-64-bit-support)
-   [Does Psychtoolbox work with Matlab R2015b?](FAQ#psychtoolbox-r2015b-support)
-   [Windows: Why does my virus checker complain about the PTB-3 distribution?](FAQ#virus)
-   [What's the difference between a texture, a window, and a screen?](FAQ#textures-windows-screens)
-   [What do the timestamps returned by Screen('Flip') mean?](FAQ#explanation-of-screenflip-timestamps)
-   [How do I close a screen window and return to the command line?](FAQ#close-stalled-full-screen-windows)
-   [How can I skip the verbose checks that Screen performs](FAQ#verbosity-and-debug-level)
-   [Psychtoolbox shows a blank screen and then nothing happens?!?](FAQ#blue-or-blank-screen)
-   [How do I make the initial screen black instead of white?](FAQ#black-ptb-window)
-   [How can I take a screenshot of or record my stimuli?](FAQ#screen-captures-of-stimuli)
-   [How to display images with transparent backgrounds?](FAQ#image-transparency)
-   [How can I update Matlab figures during the experiment?](FAQ#frozen-matlab-figure-windows)
-   [How can I collect responses while repeatedly presenting stimuli?](FAQ#collect-responses-while-animating)
-   [How do I duplicate an offscreen window?](FAQ#duplicate-offscreen-window)
-   [Can offscreen windows have multiple buffers?](FAQ#multiple-offscreen-buffers)
-   [Can I set TextSize (and other parameters) for all windows/screens?](FAQ#global-setting-of-textsize)
-   [How can I try to improve timing and performance of PTB-3 code?](FAQ#performance-and-timing-tips)
-   [Is it possible to get 10-bit DAC resolution with PTB-3](FAQ#10-bit-dacs)
-   [What is the status of 10-bit framebuffers?](FAQ#10-bit-framebuffers)
-   [How can I play back high-resolution high-speed video?](FAQ#high-performance-video-playback)
-   [When trying to play movies with Quicktime, Matlab crashes! What can I do?](FAQ#how-to-resolve-quicktime-problems)
-   [How to send TTL triggers via parallel port (Win 2k/XP/Vista/7 only)?](FAQ#ttl-triggers-on-windows-machines)
-   [How to send TTL triggers via parallel port in Linux or OS X?](FAQ#ttl-triggers-for-os-x-or-linux-machines)
-   [Are there known issues with Windows Vista and how to resolve them?](FAQ#issues-with-windows)
-   [Psychtoolbox tells me that the clock and timers on my computer are broken! What now?!?](FAQ#clock-and-timer-problems-with-windows)
-   [Mac 10.10 VBL Sync Issues?](FAQ#mac-1010-vbl-sync-issues)
-   [How do I add a FAQ & answer to this list?](FAQ#add-to-the-faq)


---

##### Downloading Psychtoolbox

**Q:** How do I get Psychtoolbox?

**A:** Follow the [instructions provided on the website](http://psychtoolbox.org/download).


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
insert the flip command `Screen('Flip', ...)` after your drawing operations, you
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

In fact, 32-bit support is slowly and gradually being phased out to lessen the
maintenance burden.


---

##### Psychtoolbox R2015b support

**Q:** Does Psychtoolbox work with Matlab R2015b?

**A:** Psychtoolbox works with Matlab R2015b almost perfectly, with one exception. If you need advanced OpenGL functionality through the mogl wrapper *so if you're calling glXxx functions directly), you may run into trouble. Code that worked on <= R2015a or Octave fails on R2015b due to incompatibilities. In general many OpenGL functions which return/query data from the system will fail/return bogus results. The OpenGL calls themselves will work, but we have a breakdown in the mex file communicating those results back to Matlab.

E.g. glGenBuffers will always return a 0 handle on 2015b, but 0 is not allowed as a handle when using glBufferData, hence the "invalid operation" error.

In summary, if you need such advanced OpenGL functionality, it is best to use Octave or any Matlab releases < 2015b. To stay informed about this, keep an eye on [this issue](https://github.com/Psychtoolbox-3/Psychtoolbox-3/issues/308).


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
using `pnet.mex`.


---

##### Textures, Windows, Screens

**Q:** What's the difference between a texture, a window, and a screen?

See the article [[FAQ: Textures, Windows, Screens]]


---

##### Explanation of `Screen('Flip')` timestamps

**Q:** What timing information does Screen('Flip') return?

See the article [[FAQ: Explanation of Flip Timestamps]]


---

##### Close stalled full-screen windows

**Q:** If my script aborts with an error, I'm left with a dead Psychtoolbox
window that prevents me from accessing the Matlab command window. How can I
close the window in case of an error?

See the article [[FAQ: Exit a Crashed Screen]]


---

##### Verbosity and Debug Level

**Q:** How do I control the debugging checks when Screen starts up?

See the article [[FAQ: Control Verbosity and Debugging]]


---

##### Blue or blank screen

**Q:** When I call `Screen('OpenWindow')` my screen turns blue or white and
nothing happens anymore. What's wrong?

**A:** A blue screen used to be the normal behaviour, nowadays it means you use
an outdated copy of PTB. Nowadays you should get a graphical splash screen, or
a black screen if visual debugging was disabled.

After the splash, the screen switches to your selected background color (as
specified in the `Screen('OpenWindow')` call) immediately, and your script
takes control. 

Until your first call to `Screen('Flip', ...)` command to change it the screen
stays blank. If it stays blank, your program may be stuck, waiting for
something, or it might have terminated normally or abnormally (error). 

See [[FAQ: Exit a Crashed Screen]] for how to get out of a stalled Screen.

You can disable the startup screen, i.e., replace it by a black display until
calibration is finished, by issuing the command `Screen('Preference',
'VisualDebuglevel', 3);` at the beginning of your script.

See also the previous FAQ on verbosity and debugging.


---

##### Black PTB Window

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

##### Screen captures of stimuli

**Q:** How do I take a screen shot of my stimuli?

See the article [[FAQ: Screenshots or Recordings]]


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

##### Frozen Matlab Figure Windows

**Q:** How can I update Matlab figures during the experiment?

**A:** Use the `drawnow` Matlab command whenever you want Matlab to update
it’s figure windows. This forces Matlab to redraw the handle graphics.

It is NOT recommended to use `drawnow` inside time critical loops (e.g., where
stimulus presentation is performed).


---

##### Collect responses while animating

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

##### Duplicate Offscreen Window

**Q:** How do you create a duplicate of an offscreen window?

**A:** You would first create an empty offscreen window of the
same size and color depth as your original offscreen window,
then copy the original windows content into the new window:

Let `origWin` be the offscreen window you want to duplicate, then

```matlab
duplicateWin = Screen('OpenOffscreenWindow', origWin);
Screen('CopyWindow', origWin, duplicateWin);
% duplicateWin is a copy of origWin.
```


---

##### Multiple Offscreen Buffers

**Q:** Can offscreen windows (created with `OpenOffScreenWindow`) have
multiple buffers?

**A:** No. It wouldn't make sense to have multiple buffers, as this concept
refers to what is currently being shown on the display. Offscreen windows are
not shown on the display but rather hold data that may be moved to a buffer of
a display window.


---

##### Global Setting of `TextSize`

**Q:** Is there any simple way to set `TextSize` (or other such parameters) for
all windows/screens?

**A:** No. You have to set it for each window via the `Screen('TextSize', win,
...)` command. But that's not much work, given that most people have at most
two windows.


---

##### Performance and Timing tips

**Q:** How can I improve the drawing performance and timing of my PTB-3 code?

See the article [[FAQ: Performance Tuning]]


---

##### 10-bit DACs

**Q:** Is it possible to get 10-bit DAC resolution with PTB-3?

See the article [[FAQ: 10-bit DACs]]


---

##### 10-bit framebuffers

**Q:** What is the status of 10-bit frame buffer support?

See the article [[FAQ: 10-bit framebuffers]]


---

##### High Performance Video Playback

**Q:** How can I play back high-resolution high-speed video?

See the article [[FAQ: HD Video Playback]]


---

##### How to resolve `QuickTime` problems:

**Q:** When trying to play movies with Quicktime, Matlab crashes or gives Bus
errors! What can I do?

**A:** Some video codecs can cause bad interactions between Matlab’s JavaVM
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

##### TTL triggers on Windows Machines

**Q:** How to send TTL triggers via parallel port (Win 2k/XP/Vista/7 only)?

See the article [[FAQ: TTL Triggers in Windows]]


---

##### TTL triggers for OS X or Linux Machines

There are several options to send TTL triggers

###### Parallel Port (Linux only)

Parallel ports are cheap and fast. 
-   [method 1](http://tech.groups.yahoo.com/group/psychtoolbox/message/13972)
-   [method 2](http://tech.groups.yahoo.com/group/psychtoolbox/message/11961)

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

<http://www.paintyourdragon.com/uc/ubw32/index.html> – details OS X / Linux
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

##### Issues with Windows

**Q:** Are there known issues with Windows Vista / 7 and how to resolve them?

See the article [[FAQ: Vista and Windows 7]]

---

##### Clock and Timer problems with Windows

**Q:** Psychtoolbox and `GetSecsTest` tell me my clock and timers are broken,
What gives?

See the article [[FAQ: GetSecs Test Fails]]

---

##### Mac 10.10 VBL Sync Issues?

Problem:

WARNING: Couldn't compute a reliable estimate of monitor refresh interval! Trouble with VBL syncing?!?
! PTB - ERROR: SYNCHRONIZATION FAILURE ! ----

Try the following hack:

Switch resolutions within System Preferences --> Display Panel (Scaled). Select a different resolution then reselect the required/native resolution. Repeat this hack with each system restart.

https://groups.yahoo.com/neo/groups/psychtoolbox/conversations/topics/18518    

---

##### Add to the FAQ

**Q:** How do I add a FAQ & answer to this list?

**A:** It's pretty easy. Just follow the steps below.

-   First you need to create a free GitHub account and log in to edit
-   Secondly, this is a place to give answers, not to ask questions. Use the 
    [Forum](https://groups.yahoo.com/neo/groups/psychtoolbox/conversations/topics)
    for that. A FAQ is a place to list commonly requested answers, so they do not 
    need to be repeated time and time again.
-   Next, go to the [[FAQ]] page (you are already here probably) and click the
    **Edit** button

-   You can type short entries that keep coming up directly here on the FAQ page.

    Our format looks like this

    ```markdown
    ---

    ##### Header for the FAQ Item

    **Q:** The question in question

    **A:** The succint answer

    
    ```

-   Longer explanations and example scripts should go on a new page and get
    linked from the [[Cookbook]]

-   You can choose your preferred markup syntax, but Markdown is preferred.