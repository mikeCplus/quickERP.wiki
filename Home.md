## Muse EEG v.0.0.1 (18.05.08)  
###### Inspired by Brenda de Wit
###### Written by Mike Cichonski, Brad Kennedy, and Tyler Collins
###### For the Brock University Cognitive and Affective Neuroscience Laboratory (BUCANL) 
###### Under the supervision of Dr. Sidney Segalowitz, PhD
___________________________________________________________

# The Wiki
##### Table of Contents
* [Download/Install](https://github.com/mikeCplus/Muse_EEG/wiki#download-and-install)
  * [Requirements](https://github.com/mikeCplus/Muse_EEG/wiki/_new#requirements)
  * [Linux/MacOS](https://github.com/mikeCplus/Muse_EEG/wiki/_new#linuxmacos-recommended)
  * [Windows](https://github.com/mikeCplus/Muse_EEG/wiki/Home/_edit#windows)
* [Setup](https://github.com/mikeCplus/Muse_EEG/wiki/Home/_edit#setup)
  * [Linux/MacOS](https://github.com/mikeCplus/Muse_EEG/wiki/_new#linuxmacos)
  * [Windows](https://github.com/mikeCplus/Muse_EEG/wiki/Home/_edit#windows-1)
* [Usage](https://github.com/mikeCplus/Muse_EEG/wiki/_new#usage)
  * [Linux/MacOS](https://github.com/mikeCplus/Muse_EEG/wiki#linuxmacos-1)
  * [Windows](https://github.com/mikeCplus/Muse_EEG/wiki#windows-2)
* [Scripts](https://github.com/mikeCplus/Muse_EEG/wiki#scripts)
  * [study_run.py](https://github.com/mikeCplus/Muse_EEG/wiki#study_runpy)
  * [scripts/acquire.py](https://github.com/mikeCplus/Muse_EEG/wiki#scriptsacquirepy)
  * [scripts/task_skelleton](https://github.com/mikeCplus/Muse_EEG/wiki#scriptstask_skeletonpy)

## Download and Install
#### Requirements
* [Python](https://www.python.org/downloads/) (Both versions 2 and 3 should work)
  * [numpy](http://www.numpy.org/)
  * [matplotlib](https://matplotlib.org/)
  * [psychopy](http://www.psychopy.org/)

#### Linux/MacOS (Recommended)
##### Assuming there is already a default native version of Python2 and Python3 on the newer UNIX systems with most of the packages required to run this code, there is very little involved in getting Muse_EEG downloaded and installed on Linux or MacOS. If for any reason, you don't have all these packages, there are links in the above [Requirements](https://github.com/mikeCplus/Muse_EEG/wiki/_new#requirements) menu where you are given a variety of options to acquire all necessary software.
1. Make sure you open the BASH "Terminal" app.
2. Navigate to a desired directory where you'd like MUSE_EEG to be downloaded and installed (use 'ls' to check all files and folders within the current directory, and use 'cd' to navigate to a new directory). There are many tutorials online that help teach the basics of using a BASH terminal, so we won't go into more detail here. 
Below is a list of some extra resources that can help you get familiar with the most common BASH commands necessary to use the BASH terminal. In particular, the most common commands you'll run into are: 'ls' (list), 'cd' (change directory), 'cp' (copy file/directory), 'mv'(move/rename a file), and some remote computing commands such as 'ssh' (secure shell - allows you to securely access a remote computer from your local machine), and 'scp/rsync' (secure copy/remote sync):
    * [codecademy](https://www.codecademy.com/learn/learn-the-command-line)
    * [udacity](https://www.udacity.com/course/linux-command-line-basics--ud595)
    * [learnshell](http://www.learnshell.org/)
    * [bashacademy](https://www.bash.academy/)
3. Once you've navigated to the desired directory, you can clone (download) the MUSE_EEG repository from github into that directory using the following command in the BASH terminal, which uses SSH to download the entire repository to your selected directory:<br /><br />
`>> git clone git@github.com:mikeCplus/Muse_EEG.git`<br /><br />
If this doesn't work, you can try the alternate HTTPS link instead:<br /><br />
`>> git clone https://github.com/mikeCplus/Muse_EEG.git`<br /><br />
You should end up with something like this:
![A failed attempt to clone using the SSH link, followed by a successful attempt to clone using the HTTPS link.](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/clone_procedure.png)<br />
From now on, everything you need will be in the 'Muse_EEG' directory you just downloaded.

4. (Optional) You may choose to rename the Muse_EEG folder to something more meaningful (i.e. the project or study name) if you wish.
![An example of cloning the repository, listing the folder containing the repository named "Muse_EEG by default, and using the mv command to rename the main project name to "my_awesome_project](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/change_project_name.png)

5. (Optional) In the terminal you may choose to navigate to within your (possibly renamed) MUSE_EEG folder by using the 'cd' command.   This will make things a little easier when running the inner functions:<br /><br />
`>> cd Muse_EEG` <br/><br />
Or, in the above case: <br /><br />
`>> cd my_awesome_project`<br />
6. It is quite possible you do not have the psychopy package installed by default in Python.
    #### [[Good News: Don't panic!]] 
   There are various ways to do this. The [PsychoPy](http://psychopy.org/installation.html) website explains how this can 
   be done. Or Google it? Alexa? Whatever.

#### Windows
##### There will be more information here about installing on Windows, but it should, in principle, be a very similar process to Linux or MacOS if the GitBash application is used as your terminal. Expect unexpected bugs. [[More testing to come!]]
1. Download and Install [GitBash](https://git-scm.com/download/win)
2. Open up the GitBash terminal.
3. Run steps 1-6 from the [Linux/MacOS instalation instructions](https://github.com/mikeCplus/Muse_EEG/wiki/_new#linuxmacos-recommended), but use the GitBash Terminal instead of the native Windows "Console".

### Setup
#### Linux/MacOS
1. Turn on BlueTooth discovery on both your computer and the Muse headset (by pressing and holding the button on the Muse device for about 5 seconds, and you should be able to see Muse with some number under your available bluetooth devices. For now, the Muse will be 'paired' but will not be able to remain connected.
![Muse device is "paired' in BlueTooth but does not stay connected.](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/BlueTooth_MuseSettings.png)<br />
This is a shame. If you'd like to give up at this point, be my guest! :) <br /> <br /> <br /> <br />
   ## [[But this is nothing literally a few bits of code cannot fix!]] <br />
   #### Therefore, we must run a simple one-line application in the Terminal that will run in the background and allow us to capture every sample from each channel. At 500Hz+, this is accurate enough to capture reliable (and in time, hopefully replicable) EEG data. Incredible? You be the Judge... <br />
2. But, first things first. We must determine the IP address of your Muse headset. To do this in Ubuntu, find the Bluetooth Setting Panel. Here is one way to do it: <br />
3. Access the Bluetooth Settings from the little bluetooth icon at the top right in Ubuntu 16.04.
![BluetoothSettings](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/bluetooth_settings.png)
4. In this new menu, once you click on the paied Muse device, the address should appear at the right side.
![IPAddressExample](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/IP_example.png)
5. Once you have the Muse Device's IP address, you can type the following command into your Terminal window. Here is an example of a muse-io command that will work for acquiring up to 8 channels of EEG data at known 10/20 sites.
![muse_io_cmd](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/bluetooth_before_muse.png) <br />
Typically, the form will be something like this: <br />
`>> muse-io --no-dsp --lsl-eeg EEG --preset AB --device XX:XX:XX:XX:XX:XX` <br />
Simply replace the XX's above with the Muse device's IP address you have located earlier.
6. Once you run this command, muse-io will take a moment to search for the Muse device, and once it finds it, you should get a screen similar to this:
![Muse_connected](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/Muse_connected.png)
This screen displays live stats about different parameters of your Muse device. Leave this process running (You can even minimize it if you'd like) for the duration of the recording.

#### Windows
1. Turn on BlueTooth discovery on both your computer and the Muse headset (by pressing and holding the button on the Muse device for about 5 seconds, and you should be able to see Muse with some number under your available bluetooth devices. For now, the Muse will be 'paired' but will not be able to remain connected.
2. [[WE NEED TO FIGURE OUT THE REST - [LEAVE AN ISSUE](https://github.com/mikeCplus/Muse_EEG/issues) IF A QUICK, EASY, AND ELEGANT SOLUTION IS AVAILABLE]]
3. Chances are, it's not too different from Linux/MacOS. Fingers Crossed.

### Usage
#### Linux/MacOS
1. Plug in the photo diode to the socket on the right side of the Muse device (the side with the button and the light).
2. In a new Terminal window (or in a new tab), navigate to the root Muse_EEG folder, and type <br />
`>> python study_run.py`` to begin the study 
3 (Optional) A screen will appear giving you instructions to hold the diode you plugged in earlier against the screen until a new prompt appears. This will provide valuable data about the diagnostics of the file and whether or not it can be used in further analysis.
4. Run the entire task in a quiet, ideally artefact-free environment full of cortical data.
5. An export script ([[NOT YET WRITTEN]]) will convert and export the resulting data into a format that can be imported into ERPScore and EEGLAB for further analysis.
#### Windows
1. Plug in the photo diode to the socket on the right side of the Muse device (the side with the button and the light).
2. Follow steps 2-5 under [Linux/MacOS Usage examples](https://github.com/mikeCplus/Muse_EEG/wiki#linuxmacos-1).

### Scripts
#### study_run.py
**PROCEDURE**
* Creates a parallel process, such that one process acquires/aligns the data, and the other runs the task, both of which have access to the same UNIX timestamps and can thus record EEG data at a stable rate along with timestamps in parallel. <b />
**OUTPUT:**
Output files from scripts/acquire.py
Output file from scripts/task_skeleton.py

#### scripts/acquire.py
**PROCEDURE**
* Acquires the cortical (and artefact) data <br />
**OUTPUT:** 
* EEG amplitude data for each sample/time point (_acq.csv)
* Aligned to be within microsecond accuracy of the original data

#### scripts/task_skeleton.py
**PROCEDURE:**
* This is the file that defines the task
* This file can potentially be changed to fit different paradigms >br />
**OUTPUT:**
* Presents the task on the screen
* List of behavioral (button press) response types and latencies (_tsk.csv) 