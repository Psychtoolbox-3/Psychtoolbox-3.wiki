```matlab

%% Example 1 - Gets some basic subject information
% written for Psychtoolbox 3  by Aaron Seitz 1/2012
prompt = {'Enter subject number:', 'Date of birth:', 'Handedness: '}; %description of fields
defaults = {'','','right'};%you can put in default responses
answer = inputdlg(prompt, 'Subject Number',1.2,defaults); %opens dialog
SUBJECT = answer{1,:}; %Gets Subject Name
Age = 2012-str2num(answer{2,:}); %Calculates Age, perhaps not the most efficient method
Handedness = answer{3,:};


```