```matlab

%% Example 4 - Saves data
% written for Psychtoolbox 3  by Aaron Seitz 1/2012
prompt = {'Enter subject number:', 'Date of birth:', 'Handedness: '}; %description of fields
defaults = {'','','right'};%you can put in default responses
answer = inputdlg(prompt, 'Subject Number',1,defaults); %opens dialog
SUBJECT = answer{1,:}; %Gets Subject Name
c = clock; %Current date and time as date vector. [year month day hour minute seconds]
baseName=[SUBJECT '_DemoExp_' num2str(c(2)) '_' num2str(c(3)) '_' num2str(c(4)) '_' num2str(c(5))]; %makes unique filename
save(baseName) % saves everything in the workspace
save test answer c %saves each listed variable into filename (in this case baseName)

```
