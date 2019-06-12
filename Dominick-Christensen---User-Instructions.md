## Installation

These are the setup instruction for the Reflection Bridge and Sound Card, these instructions were created with the Windows OS in mind.

***

### Software Instructions

1) git clone the repository to your computer ( https://github.com/Ingenuier/Audio-VNA-2019-ENGR-357.git )
2) Install the latest version of Python 3 ( In my tests I used Python 3.7.2 and PyCharm )
3) For the Python Code to execute, you'll need to import the following, either using a pip command in a terminal or using PyCharm:
* NumPy
* matplotlib
* sounddevice
* soundfile
4) Configure the VNAMain.py to execute through PyCharm.
5) Execute VNAMain.py if you get some plots, then it has executed properly.

***

### Hardware Instructions

1) Take a 7.1 Ch Sound Card and plug it into an available USB port on your PC
2) Take two male to male 3.5 mm audio jacks and attach the soundcard output (headphones) into the input jack on the PCB
* Do the same with the sound card input (microphone) and plug it into the output jack on the PCB
3) Use banana jack connectors to supply the PCB with +/- 15V and a connection to ground on a Power Supply
* In my tests I used a HP Triple Output Power Supply
4) Use third male to male jack to connect the Device Under Test to the D.U.T Port on the PCB
5) Turn on the power and run the code on the PC
