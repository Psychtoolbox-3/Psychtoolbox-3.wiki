```matlab

% %% Example 5 - shows voice-response times
% written for Psychtoolbox 3  by Aaron Seitz 1/2012

voicetrigger=.1; %threshold for sound level
[window, rect]=Screen('OpenWindow',0);  % open screen
HideCursor(); %hides the cursor

InitializePsychSound(1); %inidializes sound driver...the 1 pushes for low latency
pahandle = PsychPortAudio('Open', [], 2, 0, 44100); % opens sound buffer in capture mode
PsychPortAudio('GetAudioData', pahandle, 10); %allocate buffer with capacity of 10 seconds

for trial=1:5 %runs 5 trials
        DrawFormattedText(window,'Make a sound as quick as you can!','center'  ,'center',[255 0 255]);
        WaitSecs(rand+.5) %jitters prestim interval between .5 and 1.5 seconds
        starttime=Screen('Flip',window); %swaps backbuffer to frontbuffer
        PsychPortAudio('Start', pahandle, 0, 0, 1); %starts caputure of sound
    level = 0;
    while level < voicetrigger % Repeat as long as below trigger-threshold:
        % Fetch current audiodata:
        [audiodata offset overflow tCaptureStart] = PsychPortAudio('GetAudioData', pahandle);
        if ~isempty(audiodata) % Compute maximum signal amplitude in this chunk of data:
            level = max(abs(audiodata(1,:)));
        end
            WaitSecs(0.0001);% Wait for a millisecond before next scan:
    end
    endtime=GetSecs();
    RTtext=sprintf('Response Time =%1.2f secs',endtime-starttime); %makes feedback string
    DrawFormattedText(window,RTtext,'center'  ,'center',[255 0 255]); %shows RT
    vbl=Screen('Flip',window); %swaps backbuffer to frontbuffer
    Screen('Flip',window,vbl+1); %erases feedback after 1 second
end
ShowCursor(); %shows the cursor
Screen('CloseAll'); %Closes Screen
%

```
