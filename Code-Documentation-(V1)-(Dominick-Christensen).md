**Introduction:**

In my version of the Engineering Electronics II VNA Project I wanted to test only audio frequencies so the physical design of my PCB was dramatically different than previous version of the VNA and consequently so was my software. Because the board layout is relatively simple, most of the heavy lifting is needed to be done through the software, and as a result we had to build most of our code from scratch. The purpose of our code is to take the input of output signals of a Sound Card that is passed through a reflection bridge and a D.U.T in order to compute the Internal Impedance (Z_0) of the D.U.T .

**Current State:**

In terms of using the software to test the board, the code is functional. As a breakaway from tradition a switch to python occurred to make use of many libraries available on the Python program. The code is currently capable of reading and writing audio signals and storing the data to several arrays. With the arrays we can currently plot the waveform of the input and output for debugging the board, and the majority of the code to calculate the reflection is complete.

In order to use the board, one must take a sound card and plug it into the adjacent ports on the board, and the device under test must be plugged into the final jack. The Sound Card can then be plugged into the computer, and the user simply just needs to execute the python file. After a short series of tests, the executable will return the reflection coefficient, and several bode plots of the input and output waves. 

**Troubleshooting:**

The biggest problem in the software right now is a few lines of code producing this error message:

`ValueError: The truth value of an array with more than one element is ambiguous. Use a.any() or a.all()`

After some research it was determined that the arrays used for calculating magnitude were done incorrectly and had multiple elements within in it. Thankfully this portion of the code won't be required for initial testing, additionally a fix for the code is known the bug is being slowly ironed out. 

The second major problem is actually using git bash properly. attempts to use git effectively have currently failed, and at least one repository was accidentally deleted beyond recovery. Currently, workarounds that don't involve using a git terminal are underway and in the meantime, efforts to better understand how to properly use git are being made.

**Improvements:**

Currently the plots show up sequentially and break the flow of the code. Ideally the code should flow smoothly from start to finish and not require user intervention to resume the code. One suggestion would be to use subplots to show all the plots at once in a nice readable format. Another possible improvement to the software would to add some extra user features. currently the software simply executes, runs measurements, and spits out some data into the console and onto plots. Adding an UI to start/stop the program, save plots to a file, and output console text to a reader friendly layout would improve the visual professionalism of this project tenfold. However due to time constraints, this is more of a stretch goal.

**Additional Notes:**

The repository that inspired this one can be found at: https://github.com/frohro/WWU-VNA
