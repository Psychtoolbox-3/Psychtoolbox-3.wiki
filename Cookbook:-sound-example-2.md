```matlab

%% Example 2 loads sound file and plays it 5 times  at a different frequency
% written for Psychtoolbox 3  by Aaron Seitz 1/2012

[wavedata freq  ] = wavread('./cow.wav'); % load sound file (make sure that it is in the same folder as this script
InitializePsychSound(1); %inidializes sound driver...the 1 pushes for low latency
pahandle = PsychPortAudio('Open', [], [], 2, freq/2, 1, 0); % opens sound buffer at a different frequency
PsychPortAudio('FillBuffer', pahandle, wavedata'); % loads data into buffer
repetitions=5; % how many repititions of the sound
PsychPortAudio('Start', pahandle, repetitions,0); %starts sound immediatley
WaitSecs(6) %waits 6 seconds for sound to play,if this wait is too short then sounds will be cutoff
PsychPortAudio('Stop', pahandle);% Stop sound playback
PsychPortAudio('Close', pahandle);% Close the audio device:

```
