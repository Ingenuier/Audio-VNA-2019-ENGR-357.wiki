# ABSTRACT

***
This project focus was to create a new audio vector network analyzer that is specifically made to find the impedance of a device under test using a smith chart. 

# PROJECT DEFINITION

***
Dominick and I have a project that is very far removed from what previous years have given us which puts us at starting from scratch. Project goal was to create an add-on to a reflection bridge that allows the reflection bridge to work with the sound card, USB 2.0 External Stereo Sound Adapter with Optical SPDIF Output - SD-AUD20101. The sound card is supposed to both output and record two channels. One channel is passed through the reflection bridge, while the other channel is directly sent to the sound card for recording. 

# INITIAL TESTING

***
![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/CATVNAMain/CropOfSchematic.png)

With this schematic, a prototype board was created. 

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/CATVNAMain/PrototypeReflectionBridge.jpg)

The prototype was tested with an oscillator, comparing the left and right side of the input reflection bridge and the output of the comparator. 

The prototype read all the values that we expected perfectly on an oscilloscope. Testing an open gave us a perfect matching wave back in phase,a short gave us a matching wave but 180 degrees out of phase, and a ZL = ZO gave us a zeroed out wave. 

Because the prototype worked so well, it was believed that the schematic above was correct and there would be little to no hardware issues with the PCB. 

# HARDWARE DOCUMENTATION

***
![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/CATVNAMain/CropOfSchematic.png)

This same schematic was used to create the PCB. Which gave this layout

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/CATVNAMain/CropOfVNAPCB.png)

This is an updated model which labels all the parts better and has the audio plug in a better position which allows for the audio jack to fit properly. 

The actual model built is just a little bit more crowded and lacks some labels, but it runs fine. This analyzer is only able to test one channel at a time. Where the jumper is placed decides whether is tests the left or right channel. 

The PCB that was made seems to work properly, but only for certain computers. Running tests on multiple computers, there is a definite variation in the outcome depending on what computer is used. Adjusting the audio settings to be the same does not seem to help. 

# SOFTWARE DOCUMENTATION

***
## Software general purpose
The software is supposed to create a frequency sweep of 20Hz to 20kHz that will output on both channels. It will then take the data that it records and have it compare the recorded input with the recorded output by taking a ratio of them. Using that information, the software will then give a user the impedance on a smith chart as well as a bode plot for magnitudes over frequencies. 

## Software development purposes
While testing, the 

## Software solved issues
The software is able to output the frequency sweep on both channels. The software is also able to record the data to be used for a fast Fourier transform to get the magnitude and phase of the waves recorded. The code has also implemented a Cartesian to polar function that allowed us to get negative gamma values. 

## Software issues encountered
The gamma results have been disappointing. The only one that makes sense is the open which tends to calculate a gamma around 0.6. The short has a problem where the gamma is greater than -1, and the ZL = ZO is not equaling close to 0. I am unsure if its because we are taking in bad data, or if we are doing our calculations wrong. 

## Software that needs to be added
There has been no great progress with the smith chart, but it is believed that the data needed to create the magnitude plot is the same for the smith chart. This is based on Γ= **V-**/**V+** with the reflection bridge channel being **V-** and the input direct channel being **V+**. Adding the Smith Chart should not be terribly hard, but scikit-rf proved to be a little troublesome as the computer I am using cannot seem to find the library. 

# Results

***
Data for Open 

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Debug%20-%20Open.PNG)

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Ref%20V%20Reflect%20-%20Open.png)

The data for open is not the best, but that could be because it is not calibrated yet. At the very least the data that we are seeing here makes sense. 

Data for Short

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Debug%20-%20Closed.PNG)

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Ref%20V%20Reflect%20-%20Closed.png)

The data for short is broken as it surpasses -1.

# CONCLUSION

***

The audio VNA has had great progress done on it, but it is stuck. The hardware has good insurance that it is working as the tests were conducted on 3 different types of prototypes based on the same design and had for the most part similar data. The software is struggling at what we believe to be the data processing. If this project were to continue, it is recommended that they check the data being recorded then move onto the gamma calculations. 
