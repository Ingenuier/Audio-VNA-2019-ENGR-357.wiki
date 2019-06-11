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

# PCB Testing and Problems

The path to victory was filled with thorny vines. though the PCB was tested and shown to be functioning correctly, because the software had to be written from mostly scratch, there was little that could be adapted from earlier projects, which resulted in a lot of bug fixing that took up project development time. The code is only about 70% functional at this point in time, though data creation and collection is fully functional, the interpolation of said data needs revision. Additionally, some results vary depending on which workstation the code is being tested on. Currently, testing the PCB with varying loads has returned incorrect data for expected gamma values. as a result of bad gamma values, the calculated load values were incorrect as well. Efforts are still ongoing to iron out these issues, and different solutions have been tested already.

# Results
Because of the problems listed above, the results were not as spectacular as hoped for. the code currently shows the ratio of the reference wave versus the reflected wave, as well as providing debug points for the left and right channel signals. Pictured below are the results of those tests across the open and the closed load tests.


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

### -------------------------------------------------------------------------------------------------------

Although the open load data is much closer to the intended mark than the closed data, both results aren't at their expected gamma values of 1 and -1. Testing signals on the scope suggest that this error comes from faulty software, as opposed to faulty hardware. as seen in the debug for the closed data, negative gamma values exist, but go way past -1. possible fixes to this would be to include debugging points to "zero out" the software and to continue debugging a better method of parsing the wave data before feeding it into gamma calculations.

# Conclusion and Future Consideration

Although the originally intended goal of having a device that could read the internal impedance of audio devices wasn't quite reached, There was a lot that I learned along the way, that made working on this project invaluable for future projects. I've learned a lot about Python, How VNAs function, Reflection Bridges, Transmission Lines, and Project Management Skills. This project is currently capable of reading generating and reading signals to analyze a Black Box circuit, but is lacking in the department of parsing that data into useful information. Anybody picking up this project in the future may want to focus on that aspect of the code before adding any new features. Future features that could be implemented would be to include an user interface, optimize PCB layout, and calibration methods to increase accuracy in measurements.