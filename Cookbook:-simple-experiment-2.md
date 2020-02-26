```matlab

% SampleExperiment.m
%
% ,
% shows a simple experiment, press a key whenever you see or hear a
% cow...instructions to the subject are an excercise to the user ;-).
% screen runs in transparent mode
%
%
% written for Psychtoolbox 3  by Aaron Seitz 1/2012

try

    % the following 4 lines are for debugging....
    Screen('Preference', 'ConserveVRAM', 16384);
    Screen('Preference', 'SkipSyncTests', 2);
    Screen('Preference', 'VBLTimestampingMode', -1);
    Screen('Preference', 'WindowShieldingLevel', 1250);
    %% Example Experiment
    % Gets subject Info sets up experiment
    prompt = {'Enter subject number:'}; %description of fields
    defaults = {''};%you can put in default responses
    answer = inputdlg(prompt, 'Subject Number',1.2,defaults); %opens dialog
    SUBJECT = answer{1,:}; %Gets Subject Name

    c = clock; %Current date and time as date vector. [year month day hour minute seconds]
    baseName=[SUBJECT '_DemoExp_' num2str(c(2)) '_' num2str(c(3)) '_' num2str(c(4)) '_' num2str(c(5))]; %makes unique filename
    rand('seed',GetSecs); %sets randseed

    %makes design matrix
    trpercond=1; % trials per condition
    sc= 3; %1 V, 2 A, 3 AV
    sideA=2; %left/right for the sound
    sideV=2; %left/right for the visual stim
    trmat=repmat( fullfact([sc sideA sideV]),trpercond,1) ;
    mixtr=trmat(randperm(length(trmat)),:); %randomize order
    response=zeros(length(mixtr),1)-1;%initialize response matrix with -1

    % Opens Sets up Psychtoolbox
    [window, rect]=Screen('OpenWindow',0);  % open screen
    FlipInt=Screen('GetFlipInterval',window); %Gets Flip Interval
    ListenChar(-1); %makes it so characters typed don?t show up in the command window
    HideCursor(); %hides the cursor
    KbName('UnifyKeyNames'); %used for cross-platform compatibility of keynaming
    KbQueueCreate; %creates cue using defaults
    KbQueueStart;  %starts the cue

    [im map] = imread('cow.tif', 'tif'); %load pic
    center=[rect(3)/2 rect(4)/2];
    ImRect{1}=[center(1)/2-size(im,1)/2 center(2)-size(im,2)/2  center(1)/2+size(im,1)/2  center(2)+size(im,2)/2] ;
    ImRect{2}=[center(1)+center(1)/2-size(im,1)/2 center(2)-size(im,2)/2  center(1)+center(1)/2+size(im,1)/2  center(2)+size(im,2)/2] ;

    tex=Screen('MakeTexture', window, im); %%make texture
    [wavedata freq  ] = wavread('./cow.wav'); % load sound file

    %makes sounds left, right and stereo
    TheSnd{1}=[wavedata zeros(size(wavedata))] ;%left
    TheSnd{2}=[zeros(size(wavedata)) wavedata] ;%right

    InitializePsychSound(1); %inidializes sound driver...the 1 pushes for low latency
    pahandle = PsychPortAudio('Open', [], [], 2, freq, 2, 0); % opens sound buffer...requests high-precision timing and stereo
    PsychPortAudio('FillBuffer', pahandle, TheSnd{1}'); % loads data into buffer
    vbl=Screen('Flip',window); %gets a good basetime

    for trial=1:length(mixtr) %runs through trials
        starttime=vbl +round((rand + 1)/FlipInt)*FlipInt %jitters prestim interval between .5 and 1.5 and rounds to flip intervals
        if mixtr(trial,1)>1 %only place sound for 2 or 3
            PsychPortAudio('FillBuffer', pahandle, TheSnd{mixtr(trial,2)}'); % loads data into buffer
            PsychPortAudio('Start', pahandle,1,inf); %starts sound at infinity
            PsychPortAudio('RescheduleStart', pahandle, starttime, 0) %reschedules startime to
        end
        if mixtr(trial,1)~=2 %only shows visual for 1 or 3
            Screen('DrawTexture', window, tex, [], ImRect{mixtr(trial,3)}); %draws to backbuffer
        end
        starttime=Screen('Flip',window,starttime-FlipInt/2); %swaps backbuffer to frontbuffer
        endtime=KbQueueWait();  %waits for a key-press
        vbl=Screen('Flip',window); %erases the stimulus
        response(trial)=endtime-starttime; %records responsetime
        save(baseName) % saves everything in the workspace
    end
    ListenChar(0); %makes it so characters typed do show up in the command window
    ShowCursor(); %shows the cursor
    Screen('CloseAll'); %Closes Screen
        Priority(0); %resets priority
    KbQueueRelease; %releases keyboard cue
    ListenChar(0); %makes it so characters typed do show up in the command window
    PsychPortAudio('Close'); %close audiobuffer

catch
    ShowCursor(); %shows the cursor
    Screen('CloseAll'); %Closes Screen
    clear screen
    ShowCursor(0); %shows cursor
    Priority(0); %resets priority
    KbQueueRelease; %releases keyboard cue
    ListenChar(0); %allows keyentries to work properly
    PsychPortAudio('Close'); %close audiobuffer
    psychrethrow(psychlasterror);
end


```