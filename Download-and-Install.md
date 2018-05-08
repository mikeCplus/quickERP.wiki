##### Table of Contents
* [Download/Install](https://github.com/mikeCplus/Muse_EEG/wiki/Download-and-Install)
  * [Requirements](https://github.com/mikeCplus/Muse_EEG/wiki/Download-and-Install#requirements)
  * [Linux/MacOS](https://github.com/mikeCplus/Muse_EEG/wiki/Download-and-Install#linuxmacos-recommended)
  * [Windows](https://github.com/mikeCplus/Muse_EEG/wiki/Download-and-Install#windows)

## Download and Install
### Requirements
* [Python](https://www.python.org/downloads/) (Both versions 2 and 3 should work)
  * [numpy](http://www.numpy.org/)
  * [matplotlib](https://matplotlib.org/)
  * [psychopy](http://www.psychopy.org/)

### Linux/MacOS (Recommended)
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

### Windows
##### There will be more information here about installing on Windows, but it should, in principle, be a very similar process to Linux or MacOS if the GitBash application is used as your terminal. Expect unexpected bugs. [[More testing to come!]]
1. Download and Install [GitBash](https://git-scm.com/download/win)
2. Open up the GitBash terminal.
3. Run steps 1-6 from the [Linux/MacOS instalation instructions](https://github.com/mikeCplus/Muse_EEG/wiki/_new#linuxmacos-recommended), but use the GitBash Terminal instead of the native Windows "Console".
