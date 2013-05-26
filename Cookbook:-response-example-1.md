```matlab
% Example 1 - shows key-response times from visual onset 
% written for Psychtoolbox 3  by Aaron Seitz 1/2012

[window, rect]=Screen('OpenWindow',0);  % open screen
ListenChar(2); %makes it so characters typed don?t show up in the command window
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
    endtime=KbQueueWait();  %waits for a key-press

    RTtext=sprintf('Response Time =%1.2f secs',endtime-starttime); %makes feedback string
    DrawFormattedText(window,RTtext,'center'  ,'center',[255 0 255]); %shows RT
    vbl=Screen('Flip',window); %swaps backbuffer to frontbuffer
    Screen('Flip',window,vbl+1); %erases feedback after 1 second
end
ListenChar(0); %makes it so characters typed do show up in the command window
ShowCursor(); %shows the cursor
Screen('CloseAll'); %Closes Screen
```