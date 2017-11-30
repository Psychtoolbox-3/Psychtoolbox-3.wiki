# ArgyllCMS's spotread: Getting colorimeter readings
Many popular colorimeters can be used through the color management system ArgyllCMS ([argyllcms.com](http://argyllcms.com/)), which is basically an extensive collection of command line tools for doing color management related stuff. For just getting simple colorimeter readings, only the command line tool _spotread_ is needed ([argyllcms.com/doc/spotread](http://argyllcms.com/doc/spotread.html)). In the simplest case, not even a special device driver is needed for _spotread_ to work. If in doubt, just follow the installation instructions given on [argyllcms.com/doc/Installing](http://argyllcms.com/doc/Installing.html). The installation is not only about device drivers and executables, but also about device-specific calibration files that possibly came with the vendor's software and which _spotread_ can make use of.</br>
The solution suggested here works with MATLAB and Octave, and on all operating systems supported by PTB.

## After installing ArgyllCMS
In order to verify a successful installation, run the command `spotread -?`, either from an operating system's command window (shell), or from MATLAB's command window. In case of the latter, the command line must start with an exclamation mark to notify MATLAB that it is an external command:
> `!spotread -?`

Or, especially with Octave, run:

> `system('spotread -?')`

Check the output for two things: First, is your device listed under the `–c` option? Second, does the default choice for the `–y` option fit your setup? If not, you'll need to use the `–y` option with the correct choice when using _spotread_ (for refresh-type monitors, see below though). If device-specific calibration files have been installed, they will show indirectly as additional choices for the `–y` option.<br/>
If _spotread_ is not found, either add ArgyllCMS's directory with all the command line tools to the environment variable `PATH` (not the MATLAB path), or copy _spotread_ to the current directory, or provide the path explicitly when calling _spotread_ (only works when called via the system() function). 

## Getting colorimeter readings
In the simplest case, getting a reading from the colorimeter is a 3-liner:
```matlab
    [~,out] = system('spotread -e -O');
    i = strfind(out, 'Result is XYZ:');
    XYZ = sscanf(out(i:end), 'Result is XYZ: %f %f %f')
```
`XYZ(2)`, for example, would then be the measured luminance in cd/m<sup>2</sup>.<br/>
Note that the –e option causes _spotread_ to take an emissive measurement (as opposed to an ambient measurement), and the –O option causes _spotread_ to quit after having made the measurement.

## Pitfalls
There are some pitfalls with this simple approach:

1. The system() function will hang if _spotread_ waits for keyboard input.<br/>
Normally, _spotread_ is an interactive command, requiring the user to confirm messages that ask for manual intervention or to trigger measurements. However, MATLAB's system() function works non-interactively as it just collects _spotread_'s output and passively waits for _spotread_ to finish before returning to the script. So if _spotread_ decides to ask the user for some input, system() will be stuck and the script would have to be terminated manually.<br>
With _Octave_ or under _Linux_, keyboard input that is going to the command window will actually be recognized by _spotread_, even if _spotread_ is executed from within a script. This is not super useful either, because when called in a script, _spotread_'s output usually goes just to the return variable and does not appear in the command window.<br/>
_spotread_ waits for keyboard input in a number of situations, irrespective of the –O option:

   1. The colorimeter needs to be put on some kind of surface for device-calibration (white, black, reference, according to the instructions given by _spotread_). Note that the popular colorimeters _i1DisplayPro_ (_X-Rite_) or _Spyder_ (_Datacolor_) do not need such calibration.<br/>
Workaround for colorimeters which need a device calibration, at least from time to time: Before calling _spotread_ from a script, run _spotread_ manually for getting the calibration done. For the `system('spotread ...')`-call in the script, specify the –N option, which will cause _spotread_ to skip the calibration if possible.

   1. _spotread_ detects that the colorimeter is in the wrong measurement mode. The _i1-DisplayPro_, for example, has a light diffuser that has to be positioned according to the measurement mode (emissive vs. ambient). _spotread_ can sense the position and will ask the user to flip the diffuser in case it is in the wrong position for the requested measurement mode. Even if the user is not necessarily asked to press a key for continuing with the measurement, _spotread_ still won't return before the diffuser hasn't been flipped.

   1. Sometimes, if the luminance changes while a measurement is under way, _spotread_ cannot complete the measurement and might ask the user for confirmation before continuing. How likely this is to happen and whether a confirmation is really needed, might depend on the measurement situation and the device model. In the best case, _spotread_ would just return without providing a reading, and one could work around the problem by making the MATLAB script check for missing measurements and just try again.

1. Re-running _spotread_ for each measurement is rather inefficient, because _spotread_ has to initialize the device each time. On the other hand, if the measurement takes relatively long anyway, which is especially true when measuring dark colors, the overall measurement duration is not affected that much by the initialization overhead. For the i1-DisplayPro, for example, device initialization takes about 0.5s.<br/>
Given that this time is spent anyway before each measurement, usually no additional pause is needed for giving the monitor enough time to settle after the to-be-measured color has changed.

1. When running _spotread_ in refresh measurement mode but without explicitly providing the monitor's refresh rate, measurements take longer or can even fail. This is because _spotread_ is trying to measure the refresh rate first. What happens if the refresh rate cannot be measured depends on the device model. Measuring the refresh rate does not only add to the initialization time but also can fail for many reasons, the most obvious being low luminance. So using _spotread_ for refresh-type monitors with the simple system() approach does not make too much sense, unless the refresh rate is provided explicitly through the –YR: option (for example, `–YR:60` for 60Hz).<br/>
Hint: With the –y Option (so lower-case 'y'), two things might be specified; the refresh mode and the monitor-specific device calibration. With the –Y option (so capital 'Y'), the refresh mode can be overwritten, which should be done unless it is clear from the –y option which one it actually is (`-Yr` for 'refresh', or `–Yn` for 'non-refresh'). For refresh mode, also specify the –YR: option as explained above.

The simple approach of running _spotread_ via system() has the advantage of being easily adjustable to your specific needs and to the full potential of the device and _spotread_, without being restricted by just another software layer. The alternative would be having a module for running _spotread_ in the background and providing _spotread_ with virtual keyboard input when needed, requiring the module to keep close track of _spotread_'s output and to react accordingly. Although doable, this does not seem worth the trouble.

## Tip (Windows+MATLAB) 
Running _spotread_ interactively directly from MATLAB's command window usually fails because the keyboard input will not be recognized by _spotread_. This can be fixed by setting the environment variable `ARGYLL_NOT_INTERCATIVE` (yes, the naming doesn't seem logical), possibly directly and temporarily in MATLAB by executing:
```matlab
setenv('ARGYLL_NOT_INTERACTIVE','1');
```
Then _spotread_ acts almost like it was started from a shell window, except that the input has to be confirmed with the Enter-key. Windows+MATLAB seems to be the odd man out, because when using Linux and/or Octave, keyboard input is recognized right away and without needed to confirm the input with Enter. In any case, setting `ARGYLL_NOT_INTERACTIVE` always has the effect of having to confirm keyboard input with Enter.

## Side-note (Windows)
There are quirks with the Windows version of _spotread_ when `ARGYLL_NOT_INTERACTIVE` is set, causing _spotread_ to react differently (or not at all) depending on what _spotread_ asks for (e.g., triggering a measurement vs. confirming a request regarding device calibration). The problem has been tracked down and should be fixed in newer versions (last good: v1.8.3; still bad: v2.0.0).
