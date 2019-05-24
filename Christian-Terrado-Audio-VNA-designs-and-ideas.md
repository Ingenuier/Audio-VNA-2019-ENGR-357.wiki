# ABSTRACT

***
This project focus was to create a new audio vector network analyzer that is specifically made to find the impedance of a device under test using a smith chart. 

# PROJECT DEFINITION

***
Dominick and I have a project that is very far removed from what previous years have given us which puts us at starting from scratch. Project goal was to create an add-on to a reflection bridge that allows the reflection bridge to work with the sound card, USB 2.0 External Stereo Sound Adapter with Optical SPDIF Output - SD-AUD20101. The sound card is supposed to both output and record two channels. One channel is passed through the reflection bridge, while the other channel is directly sent to the sound card for recording. 

# INITIAL TESTING

***
![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/ChrisAnnTerra-patch-1/CropOfSchematic.png)

With this schematic, a prototype board was created. 

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/ChrisAnnTerra-patch-1/PrototypeReflectionBridge.jpg)\

The prototype was tested with an oscillator, comparing the left and right side of the input reflection bridge and the output of the comparator. 

# SOFTWARE DOCUMENTATION

***
## Software general purpose
The software is supposed to create a frequency sweep of 20Hz to 20kHz that will output on both channels. It will then take the data that it records and have it compare the recorded input with the recorded output. Using that information, the software will then give a user the impedance on a smith chart as well as a bode plot for magnitudes over frequencies. 

## Software solved issues
The software is able to output the frequency sweep on both channels. 

## Software issues encountered
The software has problems giving out the magnitude plot. Trying to compare the left and right channel has proven to be quite the monstrosity. The magnitude plots as of version 1.5 have major issues with the left channel not having any recorded data, and right channel having recorded data that does not make sense. The comments on the code need to be updated as so much has changed since version 1.0 that some of the comments are useless and new ones need to be put in place. At the moment it is believed to be an array issue, but I suspect that there is another problem that my team is overlooking. At the moment I have no leads and it is just a gut feeling, so at the moment the priority is to fix the array issue. 

## Software that needs to be added
There has been no great progress with the smith chart, but it is believed that the data needed to create the magnitude plot is the same for the smith chart. This is based on Γ= **V-**/**V+** with the reflection bridge channel being **V-** and the input direct channel being **V+**. Because the code is already taking advantage of MATLAB libraries, it is possible to use MATLAB's built in smith chart functions. There are plans to take code from Frohro's VNA designs and implement that into this project. 