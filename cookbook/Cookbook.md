Solutions, Know-how, Scripts
============================

Example experiments
-------------------

- [[Experiment 1|Cookbook: Experiment 1]]
- [[Experiment 2|Cookbook: Experiment 2]]
- [[Experiment 2|Cookbook: Experiment 2]]

- [...]

Seitz Tutorial Experiments
-------------------
First off, start with a basic wrapper. Open and close
- [[Wrapper|Cookbook: Wrapper]] 

Second, what can be drawn to screen? Here is a basic example of how to use each of the basic drawing commands. Please play around with these and see if you can draw what you want.
- [[Screen Examples|Cookbook: Screen Examples]] 

OK, lets move on to some simple examples of stimulus response experiments. These each show how to use a different response type and utilize it in a different way.
- [[Response Example 1|Cookbook: Response Example 1]]  shows key-response times from visual onset
- [[Response Example 2|Cookbook: Response Example 2]]  Shows which key was pressed and timeouts after .5 seconds
- [[Response Example 3|Cookbook: Response Example 3]]  display typed text on screen
- [[Response Example 4|Cookbook: Response Example 4]]  shows mouse-click response times from visual onset
- [[Response Example 5|Cookbook: Response Example 5]]  moves texture around with mouse

OK, lets move on to some simple examples utilizing sound. Of note for these you will need the following files: [CowImage](http://www.faculty.ucr.edu/~aseitz/cow.tif), [CowSound](http://www.faculty.ucr.edu/~aseitz/cow.wav), [DownSweep](http://www.faculty.ucr.edu/~aseitz/DownSweep.wav)
- [[Sound Example 1|Cookbook: Sound Example 1]]  loads sound file and plays it 5 times
- [[Sound Example 2|Cookbook: Sound Example 2]]  same as 2 but changes frequency of playback
- [[Sound Example 3|Cookbook: Sound Example 3]]  shows key-response times from auditory onset
- [[Sound Example 4|Cookbook: Sound Example 4]]  shows key-response times from auditory-visual joint onset
- [[Sound Example 5|Cookbook: Sound Example 5]]  shows voice-response times

OK, now that we can present stimuli and collect responses, we need to build these into experiments. The next set of demos show simple examples of getting subject information, making designs and saving data:

- [[Subject Info 1|Cookbook: Subject Info 1]]  Gets some basic subject info and makes a filename
- [[Design Matrix |Cookbook: Design Matrix]]  Makes a design matrix
- [[Design Matrix 2|Cookbook: Design Matrix 2]]  Another example of a design matrix
- [[Saving Data |Cookbook: Saving Data ]]  saves data
- [[Save and Load Data |Cookbook: Save and Load Data ]]  saves and loads data

Lets put it all together into an experiment.

- [[Simple Experiment|Cookbook: Simple Experiment]]  Sample auditory-visual RT experiment 

And now, how about some simple data analysis. Here are a couple data files that can be used (or you can make your own by running the experiment):  [Data1](http://www.faculty.ucr.edu/~aseitz/1_DemoExp_2_13_13_23.mat), [Data2](http://www.faculty.ucr.edu/~aseitz/2_DemoExp_2_13_13_25.mat)

- [[Simple Analysis|Cookbook: Simple Analysis]]  Analysis for Simple Experiment

OK, now that we can write an experiment and analyze the data, lets see what else Psychtoolbox can offer.

- [[Simple Experiment 2|Cookbook: Simple Experiment 2]]  runs experiment in transparent mode
- [[Simple Experiment 3|Cookbook: Simple Experiment 3]]  runs experiment in windowed mode
- [[Simple Experiment 4|Cookbook: Simple Experiment 4]]  adds a staircase 

Diagnostic Scripts
------------------

-   [Test Bit Depth - analyze how many levels your display setup is capable of](TestBitDepth)