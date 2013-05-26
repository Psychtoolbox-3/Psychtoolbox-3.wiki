```matlab

% shows simple analysis for simple experiment, 
% written for Psychtoolbox 3  by Aaron Seitz 1/2012

clear all %almost always best to clear the workspace before doing analysis

%the following line allows you to put in subject data files...there are
%many ways of creating this structure.
sub={'1_DemoExp_2_13_13_23.mat', '2_DemoExp_2_13_13_25.mat'}

% %OK this will extract the means for each condition of each subject into a
% %single matrix. However, this might be better with a different dataset
for thesub=1:length(sub) %steps through subjects
    thesubdat=load(sub{thesub}) %loads subject data into thesubdat
    for sc=1:3 %steps through conditions
        for sideA=1:2 %steps through conditions
            for sideB=1:2 %steps through conditions
                thedat(sc,sideA,sideB,thesub)=mean(thesubdat.response(find(thesubdat.mixtr(:,1)==sc & thesubdat.mixtr(:,2)==sideA &thesubdat.mixtr(:,3)==sideB)));
            end
        end
    end
end


%perhaps we should do something a little more useful
for thesub=1:length(sub) %steps through subjects
    thesubdat=load(sub{thesub}) %loads subject data into thesubdat
    thedat2(1,thesub)=mean(thesubdat.response(find(thesubdat.mixtr(:,1)==1  ))); %V
    thedat2(2,thesub)=mean(thesubdat.response(find(thesubdat.mixtr(:,1)==2  ))); %A
    thedat2(3,thesub)=mean(thesubdat.response(find(thesubdat.mixtr(:,1)==3 & thesubdat.mixtr(:,2)==thesubdat.mixtr(:,3) ))); %congruent AV
    thedat2(4,thesub)=mean(thesubdat.response(find(thesubdat.mixtr(:,1)==3 & thesubdat.mixtr(:,2)~=thesubdat.mixtr(:,3) ))); %incongruent AV
end

 bar(mean(thedat2,2)) %bar plot of data
 title('V, A, CongAV, IncongAV')
 figure; errorbar(1:4,mean(thedat2,2),std(thedat2,[],2)) %error plot of data
 title('V, A, CongAV, IncongAV')



```