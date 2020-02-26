```matlab

% Example 4 - shows mouse-click response times from visual onset
% written for Psychtoolbox 3  by Aaron Seitz 1/2012

[window, rect]=Screen('OpenWindow',0);  % open screen
ListenChar(-1); %makes it so characters typed don?t show up in the command window
HideCursor(); %hides the cursor
KbName('UnifyKeyNames'); %used for cross-platform compatibility of keynaming
KbQueueCreate; %creates cue using defaults
KbQueueStart;  %starts the cue

for trial=1:5 %runs 5 trials
    IM1=rand(100,100,3)*255; %creates random colored image
    tex(1) = Screen('MakeTexture', window, IM1); %makes texture
    Screen('DrawTexture', window, tex(1), []); %draws to backbuffer
    WaitSecs(rand+.5) %jitters prestim interval between .5 and 1.5 seconds

    starttime=Screen('Flip',window); %swaps backbuffer to frontbuffer

    MousePress=0; %initializes flag to indicate no response
    while    ( MousePress==0 & ( (GetSecs-starttime) < .5 ) ) %checks for completion
        [x,y,buttons]=GetMouse();  %waits for a key-press
        MousePress=any(buttons); %sets to 1 if a button was pressed
        WaitSecs(.01); % put in small interval to allow other system events
    end

    if MousePress %if key was pressed do the following
        RTtext=sprintf('Response Time =%1.2f secs',GetSecs-starttime-.01); %makes feedback string
    else
        RTtext=sprintf('Sorry, too slow!',GetSecs-starttime); %makes feedback string
    end

    DrawFormattedText(window,RTtext,'center'  ,'center',[255 0 255]); %shows RT
    vbl=Screen('Flip',window); %swaps backbuffer to frontbuffer
    Screen('Flip',window,vbl+1); %erases feedback after 1 second
end
ListenChar(0); %makes it so characters typed do show up in the command window
ShowCursor(); %shows the cursor

Screen('CloseAll'); %Closes Screen

```
