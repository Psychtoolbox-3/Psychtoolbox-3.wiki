##### How to resolve Clock and Timer problems on Windows

**Q:** When running the `GetSecsTest` script on MS-Windows, it tells me my
systems clock is broken, or while running my own scripts on MS-Windows, PTB
outputs "Critical Warnings" about broken timers and clocks? What does this
mean? What can I do?

**A:** Psychtoolbox-3, like Psychtoolbox-2 and many other psychophysics
toolkits, uses the Microsoft Windows functions [QueryPerformanceCounter][1] and
[QueryPerformanceFrequency][2] for accurate measurement of time, as recommended
by Microsoft for accurate high resolution time measurements. These functions
are supposed to return accurate system time, utilizing the highest precision
timesource available on a system. Usually the timesource used on Intel (or
Intel compatible) microprocessors is the processors timestamp counter (TSC), a
counter that increments by one at each CPU clock cycle with a constant and
fixed frequency. That way, the current counter value of the TSC can be
converted into accurate time since system bootup.

[1]: http://msdn2.microsoft.com/en-us/library/ms644904.aspx
[2]: http://msdn2.microsoft.com/en-us/library/ms644905.aspx

The problem
-----------

So far the theory. In practice this works well for rather old processors
without power saving technologies like, e.g., Intel "SpeedStep", AMD
"PowerNow!" or "Cool'n quiet". Unfortunately, some processors contain a design
flaw in their TSC in combination with power saving features. "SpeedStep" and
"PowerNow" save power by throttling down the CPU clock, reducing the speed at
which the processor is executing instructions if the demand for computational
power is low, e.g., if your system is rather idle. This reduces power
consumption and heat production -- good for battery life of laptops, your
nerves and the environment.

On some processors, the TSC's rate is not invariant (constant) to such changes
of clock rate, but the TSC's rate is altered as well -- the clock is not
running at constant speed! Sometimes, the processor gets halted for some
periods of time to save even more power - and thereby the clock stops! On
multi-core CPUs, each core has its own clock, which can tick (or stand still)
at an independent rate, so the clocks of different cores have different time.
If MS Windows would be well designed, it would be able to handle all these
problems, or it would use a different, more reliable clock source.
Unfortunately it isn't well designed as we all know, so some systems may have
clocks that go wrong, slow down or speed up their concept of time, or even go
backwards if the Matlab thread is scheduled on a different core of a multi-core
system!!

Now the problem has been acknowledged by our friendly operating system vendor
and by processor manufacturers, so there are a few software solutions available
for working around broken hardware, and recent processors from Intel and AMD
don't have flawed TSC's anymore, but so called constant or invariant TSC's -
counters that really tick at constant rate, independent of CPU clock frequency
or power state - and synchronized across CPU cores.

For you this means:

-   You may run hardware that has the design flaw and an operating system that
    can't handle the flaw by itself.
-   You may have bought your system from an incompetent or indifferent vendor
    which didn't configure or upgrade your operating system to fix the problem.
-   The specific usage pattern of your machine and your scripts may trigger
    this design flaw and result in wrong time readings from the clock.
-   Thereby PTB functions that rely on an accurate clock, like, e.g.,
    `GetSecs`, `WaitSecs`, `Screen`, `PsychPortAudio`, `KbCheck`, `KbWait` may
    return wrong time measurements, stimulus onset timestamps, or get their
    stimulus onset timing wrong!

Anyway, even systems that should be affected can work correctly due to other
factors that force the system into proper time-keeping as an unintended
side-effect. So don't Panic!

Potentially Affected systems
----------------------------

The following CPU's are known to have the design flaw. They *may* provide
wrong time if your operating system hasn't been updated with the proper
hot-fixes from Microsoft or your system vendor, if it is configured for power
saving and if nothing else on your system prevents trouble as an side-effect:

[According to this document from the Linux community][3],
the following processors are troublesome, I doubt that this list is
complete, though:

-   AMD: 7th and 8th generation CPU's, e.g., Athlon, Athlon XP, Athlon MP,
    Duron. Status of later AMD processors is unclear. Earlier generation
    processor models are supposed to be trouble-free, e.g., K6 or K5.
-   Intel: Pentium M (Family 06H, Models 09H, 0DH, or in decimal: Family 6,
    Models 9 and 13), Intel Pentium Xeon (Family 0FH = 15, models 0, 1 and 2).
    Earlier processors are trouble-free. Later processors have a fixed TSC.

BTW: On two out of two tested Pentium-M Laptops that should be affected by this
problem, we could not detect any problems wrt. timekeeping. It looks as if many
systems are misconfigured wrt. their power management settings and other
software. The downside is bad power saving behaviour and short battery life,
but the upside is that the timers don't malfunction that easily -- a nice
side-effect. So don't panic, just run the tests and stay informed.

Likely Unaffected systems
-------------------------

-   All Intel Core processors, e.g., Intel Core Solo, Core Duo and Core
    2 Duo. All Intel processors past family 15, models 0,1 and 2, e.g.,
    model 3 and later should be trouble-free.

If you want to know the exact type of your processor, [then download and run
the freeware CPUz utility][4]. Unzip it, start it via the usual double-click.
The first pane of the dialog box shows you fields with `family`,`model`, and
`stepping` of your CPU. Match those numbers against the numbers provided above
to see how your system fares. If the displayed `core clock` value (Mhz) stays
constant, regardless if your system is busy, e.g., playing DVDs etc., or idle,
e.g., just sitting there, then that's an indication that power management may
be disabled on your system -- which is not good for the environment, but for
timing ;-)

What can be done about this?
----------------------------

Starting with the PTB `beta` release from 27th November 2007, PTB for Windows
contains additional runtime checks to detect problems with your systems clock,
and to automatically switch to a different clock (inferior but at least
hopefully less broken) and output warnings about problems. Psychtoolbox also
takes a couple of measures to work-around clock flaws. A new test script
`GetSecsTest.m` allows for more exhaustive testing of your systems clock.
Neither of our tests or our built in workarounds are a water proof replacement
for a correctly working clock, although the built-in counter-measures seem to
be effective on many systems. However, I wouldn't bet my life or data on it ...

If you suspect trouble with the clock or get indications from Psychtoolbox
about clock trouble, short of replacing your hardware with well working
hardware and your operating system with a real operating system, you can try
any of these measures and see if it helps (none of this has been tested by us -
by pure luck our own setups seem to be free of trouble - and therefore no good
test cases for this fixes):

-   Microsoft: Microsoft acknowledges the problem and provides some
    hotfixes that need to be manually downloaded and applied to Windows
    XP SP2 and Windows 2000. We assume that these fixes are included in
    Windows Vista, but who knows? Hopefully the upcoming Service Pack 3
    for Windows XP will include these fixes as well:

    -   [Read this knowledgebase article about a hotfix for Windows XP with Service Pack 2](http://support.microsoft.com//kb/896256)
    -   [and also this article with further recommendations.](http://support.microsoft.com/kb/909944/)
    -   [For Windows 2000 with Service Pack 3, this may apply.](http://support.microsoft.com/kb/835730/)

-   Power management: It may help to set the system power scheme (in the system
    control panel, energy options applet, power scheme drop-box) to something
    like *Always on* to force the system to run at higher clock rate. Its not
    clear though if this is sufficient or neccessary.

-   ACPI timer: As also explained in some of the MS documents, it may help to
    tell Windows to use the ACPI power management timer for timing. This
    involves editing the `C:\\boot.ini` file [as explained at the bottom of this
    document][8]. Basically adding the `/usepmtimer` option to the file.


What a mess! No simpler solutions?
----------------------------------

Sure! The standard recommendation applies here as well:

-   [Simply get an Apple Macintosh computer with OS X :-)][9]. To our current
    knowledge, there are no known timing problems or flaws with the clocks of
    Macintosh computers, neither PowerPC nor Intel Macs. The PowerPC chip has a
    similar timing mechanism as Intel chips, just well designed from the
    beginning. All Intel based Macintosh computers are equipped with Intel Core
    (Core Solo, Core Duo, Core 2 Duo) processors, all of which provide
    flaw-free TSC timebases. Mac OS/X uses these timebases for its clock.

-   [On the PC, you could use a real operating system like a recent version of
    "GNU/Linux" (Kernel 2.6)][10] which provides a high quality time keeping
    system that performs a lot of correctness checks at runtime, makes
    intelligent choices about time sources and provides built-in workarounds
    for broken timesources.

Disclaimer
----------

Any of the information provided here could be partially wrong or at least
incomplete. I tried to filter the information which is floating around on the
internet about these issues, but the topic is complex and the available
information is pretty "noisy". There might be other processors that are
affected as well, or some of the fixes referenced above may conflict with each
other, being mutually exclusive or even harmful on some odd system
configurations.

We will try to keep this page updated if new information becomes available.
Stay tuned!


[3]: http://www.casi.polymtl.ca/svn/ltt/branches/poly/doc/developer/tsc.txt
[4]: http://www.cpuid.com/cpuz.php
[5]: http://support.microsoft.com//kb/896256
[6]: http://support.microsoft.com/kb/909944/
[7]: http://support.microsoft.com/kb/835730/
[8]: http://support.microsoft.com/kb/835730/
[9]: http://www.apple.com/getamac/
[10]: http://www.youtube.com/watch?v=Pa1RCg-Ccp0


