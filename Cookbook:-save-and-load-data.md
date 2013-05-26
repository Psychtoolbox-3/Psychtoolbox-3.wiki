```matlab

% %% Example 5 - Saves/Loads data
% % written for Psychtoolbox 3  by Aaron Seitz 1/2012

%opens file and save info
fid = fopen( [baseName '.txt'],'w') %opens files for writing
fprintf(fid,'%1.2f %1.2f',GetSecs,rand); %saves some date
fclose(fid) %closes file

%opens file and reads data
fid = fopen( [baseName '.txt'],'r+') %opens file for reading
threshes = fscanf(fid,'%f') %reads the data into the variable threshes
fclose(fid) %closes the file

```
