# Abstract
Vector Network Analyzers are instrumental in measuring the internal impedance of black box devices and extremely useful in analyzing how two devices interact with each other. Unfortunately, most VNAs are expensive, with a basic model costing as much as five hundred dollars. Dr. Frohne presented to the class a desire to design VNA that was affordable but also acceptably accurate in feedback. Since 2017, the Engineering Electronics II class has been incrementally working on making this VNA come to fruition as a class project. Taking the progress made from the efforts of previous classes, the goal for this particular project was to branch from the original design and to analyze frequencies specific to the audio output range. The steps to this solution to this problem involves improvements to software and to hardware.

My version of the project can be found in the DomChrist branch of the repository. Instructions user operation can be found in the readme file.

# Project Definition
The overarching goal of the project that was started several years back has been to design, build, improve, and calibrate a Vector Network Analyzer device that offered both affordability and accuracy. Though most previous years built directly off of their predecessor's design, Dr. Frohne encouraged the current class to get creative and work on smaller individual projects. So in the case of this project, the goal has been shifted to design a VNA that is meant specifically for audio frequency devices.

The project that this project is inspired from can be found here: https://github.com/frohro/WWU-VNA

# Initial Testing
Because of the drastic changes made from the previous year's project, there wasn't much utility in doing testing on the older PCB. Instead, a new design was prototyped onto a breadboard to test a reflection bridge that utilized a op amp to convert a differential signal into a single-ended signal in order to process a signal gained from a Sound Card. Shown below is a picture of the prototype breadboard

![Prototype VNA Design](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Prototype%20Design.jpg)

After the breadboard was prototyped, testing with a 1k Hz signal supplied by a laptop and measured by an osciloscope occurred to measure differing loads across the reflection bridge, a short should show a gamma value of -1 on the osciloscope, an open should show a value of 1, and a load that matched the characteristic impedance should show a value of 0. after several rounds of trial and error, we were able to pick out an appropriate design and Op Amp, and was able to move onto the design stage.

# Project Build

Once the prototype was complete, the PCB schematic was designed and the PCB footprint and gerber files were put together. One of the goals of the footprint was to try to even out the length of the traces to minimize error in loss. A picture of the schematic and PCB layout can be seen below.

![PCB Schematic](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Schematic.png)

![PCB Layout](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/PCB%20Layout.PNG)

### PCB Testing and Problems

PCB testing has shown that the design from the breadboard prototype functioning, and moving the reflection bridge onto the PCB went without a hitch. further testing required to determine whether or not the data is being interpreted accurately.

# Software Documentation

In terms of using the software to test the board, the code is functional. As a breakaway from tradition a switch to python occurred to make use of many libraries available on the Python program. The code is currently capable of reading and writing audio signals and storing the data to several arrays. With the arrays we can currently plot the waveform of the input and output for debugging the board, and the majority of the code to calculate the reflection and the gamma is complete. future code to be added is Smith Chart functionality and calibration.

In order to use the board, one must take a sound card and plug it into the adjacent ports on the board, and the device under test must be plugged into the final jack. The Sound Card can then be plugged into the computer, and the user simply just needs to execute the python file. After a short series of tests, the executable will return the reflection coefficient, and several plots of the input and output waves. 

# Results
Through the testing we've conducted using the reflection bridge, we've gotten this data shown below:
### Open Data
![Left Wave Data - Open](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Left%20Wave%20Data%20-%20Open.png)

![Right Wave Data - Open](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Right%20Wave%20Data%20-%20Open.png)

![Ref V Reflect - Open](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Ref%20V%20Reflect%20-%20Open.png)

![Debug - Open](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Debug%20-%20Open.PNG)

### Closed Data
![Left Wave Data - Closed](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Left%20Wave%20Data%20-%20Closed.png)

![Right Wave Data - Closed](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Right%20Wave%20Data%20-%20Closed.png)

![Ref V Reflect - Closed](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Ref%20V%20Reflect%20-%20Closed.png)

![Debug - Closed](https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357/blob/DomChrist/Photos/Debug%20-%20Closed.PNG)

# Conclusion and Future Consideration

Although the originally intended goal of having a device that could read the internal impedance of audio devices wasn't quite reached, There was a lot that I learned along the way, that made working on this project invaluable for future projects. I've learned a lot about Python, How VNAs function, Reflection Bridges, Transmission Lines, and Project Management Skills. This project is currently capable of reading generating and reading signals to analyze a Black Box circuit, but is lacking in the department of parsing that data into useful information. Anybody picking up this project in the future may want to focus on that aspect of the code before adding any new features. Future features that could be implemented would be to include an user interface, optimize PCB layout, and calibration methods to increase accuracy in measurements.