## Muse EEG v.0.0.1 (18.05.08)  
###### Inspired by Brenda de Wit
###### Written by Mike Cichonski, Brad Kennedy, and Tyler Collins
###### For the Brock University Cognitive and Affective Neuroscience Laboratory (BUCANL) 
###### Under the supervision of Dr. Sidney Segalowitz, PhD
___________________________________________________________

# The Wiki
##### Table of Contents
* [Download/Install](https://github.com/mikeCplus/Muse_EEG/wiki/_new#download-and-install)
  * [Requirements](https://github.com/mikeCplus/Muse_EEG/wiki/_new#requirements)
  * [Linux/MacOS](https://github.com/mikeCplus/Muse_EEG/wiki/_new#linuxmacos-recommended)
  * [Windows 7/8/10](https://github.com/mikeCplus/Muse_EEG/wiki/_new#windows-7810-use-at-your-own-risk)
* [Usage](https://github.com/mikeCplus/Muse_EEG/wiki/_new#usage)
  * [Linux/MacOS](https://github.com/mikeCplus/Muse_EEG/wiki/_new#linuxmacos)
  * [Windows](https://github.com/mikeCplus/Muse_EEG/wiki/_new#windows-7810-use-at-your-own-risk)

## Download and Install
#### Requirements
* Python 2.7 (Python 3 should also work)
  * [numpy](http://www.numpy.org/)
  * [matplotlib](https://matplotlib.org/)
  * [psychopy](http://www.psychopy.org/)

#### Linux/MacOS (Recommended)
##### Assuming there is already a default native version of Python on these operating systems with most of the packages required to run this code, there is very little involved in getting Muse_EEG downloaded and installed on Linux or MacOS:
1. Make sure you open the BASH "Terminal" app.
2. Navigate to a desired directory where you'd like MUSE_EEG to be downloaded and installed (use 'ls' to check all files and folders within the current directory, and use 'cd' to navigate to a new directory). There are many tutorials online that help teach the basics of using a BASH terminal, so we won't go into more detail here. 
Below is a list of some extra resources that can help you get familiar with the most common bash commands necessary to use the BASH terminal. In particular, the most common commands you'll run into are: 'ls' (list), 'cd' (change directory), 'cp' (copy file/directory), 'mv'(move/rename a file), and some remote computing commands such as 'ssh' (secure shell - allows you to securely access a remote computer from your local machine), and 'scp/rsync' (secure copy/remote sync):
    * [codecademy](https://www.codecademy.com/learn/learn-the-command-line)
    * [udacity](https://www.udacity.com/course/linux-command-line-basics--ud595)
    * [learnshell](http://www.learnshell.org/)
    * [bashacademy](https://www.bash.academy/)
3. Once you've navigated to the desired directory, you can clone (download) the MUSE_EEG repository from github into that directory using the following command in the BASH terminal, which uses SSH to download the entire repository to your selected directory:
`git clone git@github.com:mikeCplus/Muse_EEG.git`
If this doesn't work, you can try the alternate HTTPS link instead:
`git clone https://github.com/mikeCplus/Muse_EEG.git`

You should end up with something like this:
![A failed attempt to clone using the SSH link, followed by a successful attempt to clone using the HTTPS link.]()

Everything you need will be in the 'Muse_EEG' directory.

4. (Optional) You may choose to rename the Muse_EEG folder to something more meaningful (i.e. the project or study name) if you wish.
5. (Optional) In the terminal you may choose to navigate to within your (possibly renamed) MUSE_EEG folder by using the 'cd' command.   This will make things a little easier when running the inner functions.
6. It is quite possible you do not have the psychopy package installed by default in Python. Don't panic! There are various ways to do this. The following site explains how this can be done: http://psychopy.org/installation.html
#### Windows 7/8/10 (Use at your own risk)
##### There will be more information here about installing on Windows, but it should be a very similar process as Linux or MacOS if the GitBash application is used as your terminal. [[More testing to come!]]
1. Download and Install GitBash: https://git-scm.com/download/win
2. Open up the GitBash terminal.
3. Run steps 1-6 from the Linux/MacOS instalation instructions.

### Usage
#### Linux/MacOS
1. In terminal type, 
>> muse-io --no-dsp --lsl-eeg EEG --preset AB --device XX:XX:XX:XX:XX:XX
   Replace the XX's sbove with the Muse device's IP address. Leave this process running.
2. In a new terminal window, navigate to the root Muse_EEG folder, and type
>> python study_run.py` to begin the study 
3. There will be more...
4. And even more...
5. But not too much :)

### Scripts

#### study_run.py

**INPUT:**
Run the current study
**OUTPUT:**
Lots of data!

#### scripts/acquire.py

**INPUT:**
Acquire the brain data
**OUTPUT:** 
* Someone should fill this out at some point
* This is it for now...

#### scripts/task_skelleton.py

**INPUT:**
This is the file that defines the task
This file can potentially be changed to fit different paradigms
**OUTPUT:**
* Presents the task of the screen
