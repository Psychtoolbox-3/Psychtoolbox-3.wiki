Many popular colorimeters can be used through the color management system ArgyllCMS ([argyllcms.com](http://argyllcms.com/)), which is basically an extensive collection of command-line tools for doing color management related stuff. For just getting simple colorimeter readings, only the command-line tool _spotread_ is needed ([argyllcms.com/doc/spotread](http://argyllcms.com/doc/spotread.html)). In the simplest case, not even a special device driver is needed for _spotread_ to work. If in doubt, just follow the installation instructions given in [argyllcms.com/doc/Installing](http://argyllcms.com/doc/Installing.html). The installation is not only about device drivers and executables, but also about device-specific calibration files that possibly came with the vendor's software and which _spotread_ can make use of.</br>
This solution works with MATLAB and Octave, and under all operating systems supported by PTB.

## After installing ArgyllCMS
In order to verify a successful installation, run the command `spotread -?`, either from an operating system's command window (shell), or from MATLAB's command window. In MATLAB, the command must be prefixed with an exclamation mark to tell MATLAB that it is an external command:
> `!spotread -?`

Or, especially with Octave, run:

> `system('spotread -?')`

Check the output for two things: First, is your device listed under the `–c` option? Second, if the `–y` option is available for the device, does its indicated default fit your setup? If not, specify the correct `–y` option when using _spotread_ (for refresh-type monitors, see below though).<br/>
If _spotread_ is not found, either add ArgyllCMS's directory that contains all the command-line tools to the environment variable `PATH` (not the MATLAB path), or copy _spotread_ to the current MATLAB directory, or provide the path explicitly when calling _spotread_ (this only works when called via the system() function). 

## Getting colorimeter readings
In the simplest case, getting a reading from the colorimeter is a 3-liner:
```matlab
    [~,out] = system('spotread -e -O');
    i = strfind(out, 'Result is XYZ:');
    XYZ = sscanf(out(i:end), 'Result is XYZ: %f %f %f')
```
`XYZ(2)`, for example, would then be the measured luminance in cd/m<sup>2</sup>.<br/>
Note that the `–e` option causes _spotread_ to take an emissive measurement (as opposed to an ambient measurement), and the `–O` option causes _spotread_ to terminate after having made the measurement (so system() can return the results to MATLAB).

## Pitfalls
There are some pitfalls with this simple approach:

1. The system() function will hang if _spotread_ waits for keyboard input.<br/>
Normally, _spotread_ is an interactive command, requiring the user to trigger measurements or to confirm messages asking for manual intervention. However, MATLAB's system() function works non-interactively by just collecting _spotread_'s output and passively waiting for _spotread_ to terminate before returning to the script. So if _spotread_ happens to wait for user input, system() will be stuck and the MATLAB script would have to be terminated manually.<br>
With _Octave_ or under _Linux_, keyboard input that is going to the command window will actually be recognized by _spotread_ even if _spotread_ is executed from within a script. But this does not help much, because when called from within a script, _spotread_'s output usually goes just to the return variable and does not appear in the command window.<br/>
_spotread_ waits for user input in a number of situations, irrespective of the `–O` option:

   1. The colorimeter needs to be put on some kind of surface for device-calibration (white, black, reference, according to the instructions given by _spotread_). Note that the popular colorimeters _i1DisplayPro_ (_X-Rite_) or _Spyder_ (_Datacolor_) do not need such calibration.<br/>
A workaround for colorimeters which need occasional device calibration: Before calling _spotread_ from within a script, run _spotread_ manually for getting the calibration done. Then, for the `system('spotread ...')`-call in the script, specify the `–N` option, which will cause _spotread_ to skip the calibration if possible.

   1. _spotread_ detects that the colorimeter is in the wrong measurement mode. The _i1-DisplayPro_, for example, has a light diffuser that has to be positioned according to the measurement mode (emissive vs. ambient). _spotread_ will ask the user to flip the diffuser in case it is in the wrong position. Even if the user is not necessarily asked to press a key for continuing with the measurement, _spotread_ still won't return until the diffuser has been flipped.

   1. Sometimes, if the luminance changes while a measurement is under way, _spotread_ cannot complete the measurement and might ask the user for confirmation before continuing. How likely this is and whether a confirmation is really needed, might depend on the measurement situation and which colorimeter is used. In the best case, _spotread_ would just return without providing a reading, and one would work around this problem by making the MATLAB script check for missing measurements and just try again.

1. Re-running _spotread_ for each measurement is rather inefficient, because _spotread_ has to initialize the device each time. On the other hand, if the measurement takes relatively long anyway, which is especially true when measuring dark colors, the initialization overhead is of minor consequence. For the i1-DisplayPro, for example, device initialization takes about 0.5s.<br/>

1. When running _spotread_ in refresh measurement mode but without explicitly providing the monitor's refresh rate, measurements take longer or can even fail. This is because _spotread_ is first trying to measure the refresh rate before measuring the color. What happens if the refresh rate cannot be measured depends on which colorimeter is used. Measuring the refresh rate does not only add to the initialization overhead but also can fail for many reasons, the most obvious being low luminance. Therefore, using _spotread_ for refresh-type monitors with the simple system() approach does not make too much sense, unless the refresh rate is specified explicitly through the `–YR:` option (for example, `–YR:60` for 60Hz). This determines the integration time, so specifying 30Hz, for example, will also work well for higher refresh rates that are integer multiples of 30Hz (e.g., 60Hz, 120Hz, 240Hz).<br/>
Hint: With the `–y` option (lower-case 'y'), two things might be getting specified: the refresh mode and the monitor-specific device calibration (e.g., LCD vs. CRT). With the `–Y` option (upper-case 'Y'), the refresh mode can be overwritten, which seems always a good idea, unless unless it is clear from the `–y` option already which one it actually is (`-Yr` for 'refresh', or `–Yn` for 'non-refresh'). For refresh mode, also specify the `–YR:` option as explained above.

## Tip (Windows+MATLAB) 
Running _spotread_ interactively directly from MATLAB's command window usually fails because the keyboard input will not be recognized by _spotread_. This can be fixed by setting the environment variable `ARGYLL_NOT_INTERCATIVE` (yes, the naming seems illogical in this context), possibly directly and temporarily in MATLAB by executing:
```matlab
setenv('ARGYLL_NOT_INTERACTIVE','1');
```
Thereafter, _spotread_ acts almost like it was started from a shell window, except that each input has to be confirmed with the Enter-key. Windows+MATLAB seems to be the odd man out, because when using Linux and/or Octave, keyboard input is recognized right away and without needing to confirm the input with Enter. In any case, setting `ARGYLL_NOT_INTERACTIVE` always has the effect of having to confirm keyboard input with Enter.<br/>
In the past, there were some quirks with `ARGYLL_NOT_INTERACTIVE` under Windows, which are fixed in Argyll version v3.2.0 and newer.
