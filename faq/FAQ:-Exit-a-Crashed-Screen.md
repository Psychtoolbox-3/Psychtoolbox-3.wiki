##### How to close on-screen windows on error?

**Q:** If my script aborts with an error, I'm left with a dead Psychtoolbox
window that prevents me from accessing the Matlab command window. How can I
close the window in case of an error?

**A:** There are different ways.

If Screen detects an error of it’s own inside a Psychtoolbox MEX subcommand, it
will automatically close all open windows and most resources. Many other Psychtoolbox
MEX files also close all open windows if they detect an error during their execution
of their subcommands.

If, however, your error is in regular Matlab code, i.e., in your own code, or if you aborted
your script via the Ctrl+C key combination, you may be left with such a dead
window.

The most simple way to close the window is to type blindly the command `sca`. It
is an alias function for `Screen('CloseAll')`. It shows the mouse cursor again
if it was hidden, and does other clenaups. 

If you don't get a reaction to that command, it may be that your hidden Matlab or Octave 
command window doesn't have the keyboard input focus.  Try pressing `Apple key + Tab` on
macOS, or the `Alt + Tab` key on Linux and Microsoft Windows to focus the invisible Matlab
or Octave prompt. The operating systems task switcher may display which window has the focus,
making it more easy to focus the proper window. After focusing, try CTRL+C again and then
retry typing `sca` + Enter key.

If your script is still running it has to be interrupted with Ctrl-C first. So
a sequence of Ctrl+C, Alt+Tab, and `sca` might work.

Other options of error handling or debugging:

-   Use `try ... catch` blocks in your scripts, as demonstrated in many of our
    demos, but especially in `ErrorCatchDemo`. After an error handling has
    happened, you can use the `ple` command to get a nice backtrace of the
    error, useful for debugging.

-   PROTIP: During development and debugging of your code, don't use a
    full-screen window, but provide the optional `rect` parameter to
    `Screen`.

    ```matlab
    Screen('OpenWindow', screenId, [], [0 0 640 480]);
    ```

    This opens a windowed screen covering the rectangular area with top-left
    corner `(0,0)` and bottom-right corner `(640,480).` This way, most of your
    desktop and Matlab window would be still visible and easily accessible for
    typing commands, reading output etc.
    
    Be aware though that visual stimulus onset timing and all reported visual
    onset timestamps may be unreliable or even wrong in windowed mode, so
    always test your final scripts timing in normal fullscreen mode. This is a
    limitation of the windowing systems of the current operating systems, it
    cannot be addressed by us.

-   Similarly, a dual display setup helps a lot in debugging. However, display
    timing may be affected by having a second display active which doesn't show
    onscreen windows of Psychtoolbox, but other application windows, Matlab
    windows or the Desktop. So only use for development, not for running your
    studies!

-   On most operating systems, with most graphics cards, the command
    `PsychDebugWindowConfiguration` allows to display your visual stimuli in
    a half-transparent onscreen window, overlaid over your Matlab/Octave window.
    This allows to debug your scripts easily on a single-display setup. Visual
    stimulus timing precision will be impaired though, so this is good for
    debugging, but not for production use!

-   If Matlab really doesn't respond to any of these measures any more due to
    some serious bug, you will need to forcibly kill its process (e.g., via
    CTRL+ALT+DEL). In such cases you may want to use Matlabs `diary` command
    in a future Matlab session to obtain a transcript of the Matlab output
    leading up to the point of crash of your script. See `help diary`.

Good luck in debugging!
