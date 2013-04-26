##### How to close on-screen windows on error?

**Q:** If my script aborts with an error, I'm left with a dead Psychtoolbox
window that prevents me from accessing the Matlab command window. How can I
close the window in case of an error?

**A:** There are different ways.

If Screen detects an error of it’s own inside a Psychtoolbox MEX subcommand, it
will automatically close all open windows and other resources.

If your error is in regular Matlab code, i.e., your own code, or if you aborted
your script via the Ctrl+C shortcut, you are left with such a dead
window.

The simplest way to close the window is to type blindly the command `sca`. It
is an alias function for `Screen('CloseAll')`. It shows the mouse cursor again
if it was hidden, etc. 

If you don't get a reaction to that command, it may be that your hidden Matlab
command window doesn't have the keyboard input focus.  Try pressing Apple key +
Tab on OS X, or Alt + Tab key on Linux and Windows to focus the invisible
Matlab prompt retry typing `sca` + Enter key.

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
-   If Matlab really doesn't respond to any of these measures any more due to
    some serious bug, you will need to forcibly kill its process (e.g., via
    CTRL+ALT+DEL). In thise cases you may want to use Matlabs `diary` command
    in a future Matlab session to obtain a transcript of the severe crash of
    your script.

Good luck in debugging!


