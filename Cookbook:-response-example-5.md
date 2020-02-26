```matlab

%% Example 5 - moves texture around with mouse
% written for Psychtoolbox 3  by Aaron Seitz 1/2012

[window, rect]=Screen('OpenWindow',0);  % open screen
ListenChar(-1); %makes it so characters typed don?t show up in the command window
HideCursor(); %hides the cursor

IM1=rand(100,100,3)*255; %creates random colored image
tex(1) = Screen('MakeTexture', window, IM1); %makes texture
Screen('DrawTexture', window, tex(1), []); %draws to backbuffer
starttime=Screen('Flip',window); %swaps backbuffer to frontbuffer
MousePress=0; %initializes flag to indicate no response
while    ( MousePress==0 & ( (GetSecs-starttime) < 5 ) ) %checks for completion
    [x,y,buttons]=GetMouse();  %waits for a key-press
    MousePress=any(buttons); %sets to 1 if a button was pressed
    Screen('DrawTexture', window, tex(1), [],[x y x+100 y+100]); %draws to backbuffer
    Screen('Flip',window); %swaps backbuffer to frontbuffer
end

ListenChar(0); %makes it so characters typed do show up in the command window
ShowCursor(); %shows the cursor
Screen('CloseAll'); %Closes Screen

```
