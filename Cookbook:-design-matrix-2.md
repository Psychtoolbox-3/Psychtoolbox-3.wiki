```matlab

%% Make Design Matrix 2
% Simple full factorial matrix, randomized within block
% written for Psychtoolbox 3  by Aaron Seitz 1/2012

%create design matrix, cont number, old/new, quadrant
trpercond=20;
dl=5; % number of coherence levels
sl= 3; %sound-types 1-oldsound; 2-singlenew; 3-multinew;
dirs=2; %number of directions
congr=2; % congruent vs incongruent
foo=[];
trmat=[];
for i=1:trpercond %this makes sure that randomization is within block
    trmat=[trmat ; fullfact([dl sl dirs congr])];
    foo=[foo ; randperm(dl*sl*dirs*congr) ];
end
mixtr=trmat(foo,:); %randomize order
response=zeros(length(mixtr),2)-1;%initialize response matrix with -1



```