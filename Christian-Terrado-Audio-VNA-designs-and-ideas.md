# ABSTRACT

***
This project focus was to create a new audio vector network analyzer that is specifically made to find the impedance of a device under test using a smith chart. This VNA needed to be cheap and is more of an enhanced reflection bridge. 

# PROJECT DEFINITION

***
Dominick and I have a project that is very far removed from what previous years have given us which puts us at starting from scratch. Project goal was to create an add-on to a reflection bridge that allows the reflection bridge to work with the sound card, USB 2.0 External Stereo Sound Adapter with Optical SPDIF Output - SD-AUD20101. The sound card is supposed to both output and record two channels. One channel is passed through the reflection bridge, while the other channel is directly sent to the sound card for recording. When program finishes recording, the program will then calculate the gamma and that gamma will be placed into a Smith Chart which will then tell the user the impedance of the device under test. 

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

The resistors are not labeled and left as R because of flexibility. The value of R can be anything the user wants it to be, although the recommended resistor for R on the reflection bridge is around 600 Ohms. This is because of the 600 Ohm standard for most audio devices. 

Accuracy can be traded for affordability. Smaller resistor tolerances will give better accuracy but good 600 Ohm resistors are a lot more expensive. 

Once an R value is chosen it is just a matter of following the math to pick the rest of the resistors. The gain on the op amp is 8 to counter the loss from the reflection bridge.

Capacitor was picked 10mF arbitrarily as it just needed to be big enough to take out the noise. 

The op amp TL071 was chosen due to its low cost and ability to function at -15V to +15V. The -15V to +15V was to avoid clipping on the op amp as the sound card's output is definitely within that range. 

The actual model built is just a little bit more crowded and lacks some labels, but it runs fine. This analyzer is only able to test one channel at a time. Where the jumper is placed decides whether it tests the left or right channel. 

Schematic needs new update to add bypass capacitors from +15V to GND and -15V to GND. This will also be referenced in the issues log. 

# SOFTWARE DOCUMENTATION

***
## Software general purpose
The software is supposed to create a frequency sweep of around 20Hz to 20kHz that will output on both channels. It will then take the data that it records and have it compare the recorded input with the recorded output by taking a ratio of them. Using that information, the software will then give a user the impedance on a Smith Chart as well as a bode plot for magnitudes over frequencies. 

## Software build
The software is in Python, but hopefully will be expanded to MATLAB or Octave in the future. Python was used because it is more available than MATLAB and the team had more experience with Python compared to MATLAB. MATLAB was kept in mind because there was previous code for Smith Charts readily available from https://github.com/frohro/WWU-VNA/blob/master/Octave/SmithChart.m. 

N variable was picked to be 9000 as it made the 2/(N*T) close to 20Hz. This is not a set needed value and can change based on preference. 

The fast Fourier transform was recommended as a better way to get the max amplitudes from each frequency. 

Code is commented and goes into more specifics on each section. 

# Results

***
Example of how the data displays as of the first try at implementing Smith Charts. 

These results are still a work in progress.

Data for Open 

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Debug%20-%20Open.PNG)

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Ref%20V%20Reflect%20-%20Open.png)

Data for Short

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Debug%20-%20Closed.PNG)

![](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Ref%20V%20Reflect%20-%20Closed.png)
 
Future iterations of project will not display the refArray, reflection, reflectionmax, and reflectarray. Those displayed for testing purposes. 

# FUTURE CONSIDERATIONS

***

Running the board on USB would be ideal, so that there is no more need for the large external power supply. There would be a bigger worry for cutoff as well as a need for a rail to rail op amp that works off 0 to 5 volts.