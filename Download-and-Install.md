### Table of Contents
* [Requirements](https://github.com/mikeCplus/quickERP/wiki/Download-and-Install#requirements)
* [Linux/MacOS](https://github.com/mikeCplus/quickERP/wiki/Download-and-Install#linuxmacos-recommended)
* [Windows](https://github.com/mikeCplus/quickERP/wiki/Download-and-Install#windows)
## Download and Install
### Requirements
##### Reagrdless of what operating system you are using, you will need to have some basic common packages installed. Luckily, this is mostly native Python (either 2 or 3 is fine), which comes with Ubuntu with no extra effort, and it is also very easy to acquire for both Mac and Windows. There may be some issues later when it comes to psychopy in Windows, but this is no reason to abandon all hope. A workaround is coming just around the corner, so sit tight!
* [Python](https://www.python.org/downloads/) (Both versions 2 and 3 should work)
  * [numpy](http://www.numpy.org/)
  * [matplotlib](https://matplotlib.org/)
  * [psychopy](http://www.psychopy.org/)

### Linux/MacOS (Recommended)
##### Assuming there is already a default native version of Python2 and Python3 on the newer UNIX systems with most of the packages required to run this code, there is very little involved in getting quickERP downloaded and installed on Linux or MacOS. If for any reason, you don't have all these packages, there are links in the above [Requirements](https://github.com/mikeCplus/quickERP/wiki/Download-and-Install#requirements) menu where you are given a variety of options to acquire all necessary software.
1. Make sure you open the BASH "Terminal" app.
2. Navigate to a desired directory where you'd like quickERP to be downloaded and installed (use 'ls' to check all files and folders within the current directory, and use 'cd' to navigate to a new directory). There are many tutorials online that help teach the basics of using a BASH terminal, so we won't go into more detail here. 
Below is a list of some extra resources that can help you familiarize yourself with the most common BASH commands necessary to use the BASH terminal. In particular, the most common commands you'll run into are: 'ls' (list), 'cd' (change directory), 'cp' (copy file/directory), 'mv'(move/rename a file), and some remote computing commands such as 'ssh' (secure shell - allows you to securely access a remote computer from your local machine), and 'scp/rsync' (secure copy/remote sync) Here are just a few helpful links:
    * [codecademy](https://www.codecademy.com/learn/learn-the-command-line)
    * [udacity](https://www.udacity.com/course/linux-command-line-basics--ud595)
    * [learnshell](http://www.learnshell.org/)
    * [bashacademy](https://www.bash.academy/)
3. Once you've navigated to the desired directory, you can clone the quickERP repository from github into that directory using the following command in the BASH terminal, which uses SSH to sync the entire repository to your selected directory:<br /><br />
`>> git clone git@github.com:mikeCplus/quickERP.git`<br /><br />
If this doesn't work, you can try the alternate HTTPS link instead:<br /><br />
`>> git clone https://github.com/mikeCplus/quickERP.git`<br /><br />
You should end up with something like this:
![A failed attempt to clone using the SSH link, followed by a successful attempt to clone using the HTTPS link.](https://github.com/mikeCplus/quickERP/blob/master/wiki/img/clone_procedure.png)<br />
From now on, everything you need will be in the 'quickERP' directory you just downloaded.

4. (Optional) You may choose to rename the quickERP folder to something more meaningful (i.e. the project or study name) if you wish.
![An example of cloning the repository, listing the folder containing the repository named "quickERP by default, and using the mv command to rename the main project name to "my_awesome_project](https://github.com/mikeCplus/quickERP/blob/master/wiki/img/change_project_name.png)

5. (Optional) In the terminal you may choose to navigate to within your (possibly renamed) quickERP folder by using the 'cd' command.   This will make things a little easier when running the inner functions:<br /><br />
`>> cd quickERP`<br /><br />
Or, in the above case: <br /><br />
`>> cd my_awesome_project`<br /><br />
6. It is quite possible you do not have the psychopy package installed by default in Python.
    #### ![[[Good News: Don't panic!]]](https://i0.wp.com/mrsecreative.com/wp-content/uploads/2017/02/IMG_334102.jpg?fit=1300%2C813&ssl=1)
   There are various ways to do this. The [PsychoPy](http://psychopy.org/installation.html) website explains how this can 
   be done. Or Google it? Alexa? Whatever.

### Windows
#### There are a **few easy extra fun** steps that must be taken to make this software work in Windows, but because our good friends at UNIX have provided a UNIX subsystem for Windows, this becomes almost trivial. 

There is one thing you might require though, and that is one of the [**bluetooth dongles**](http://developer.choosemuse.com/hardware-firmware/bluetooth-connectivity/research-tools-bluetooth-connectivity) tested by the Muse team. There is some more supplementary information in that link as well that may be relevant to you. As the software develops, hopefully there will be less need for specialized hardware like a bluetooth dongle. At least on UNIX it does not appear to be necessary.

##### Also, before following the next steps, check out this [**link**](https://docs.microsoft.com/en-us/windows/wsl/install-win10//) first. I'm going to integrate the information from that link more seamlessly into the wiki in the near future anyway, so it's at least a good starting point.

1. In Windows 10 (64-bit only), Use the search bar, or however you usually navigate to Control Panel (yes, that one from back in the 90s) and open it (I would suggest right-clicking it and clicking "Run as Administrator", just in case.
***
![ControlPanel](https://github.com/mikeCplus/quickERP/blob/master/wiki/img/ControlPanel.png)

**Look at how nice and futuristic it looks now after all these years.**
***

2. It might vary between versions, but from Control Panel, you will want to navigate to "Programs" or "programs and Features". I usually just search "Programs" in the Control Panel's Search Bar. Once you get there, navigate to the left side of the "Programs and Features" panel, and click "Turn Windows Features on or off".
***
![ProgramsFeatures](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/ProgramsFeatures.png)

**You will see a wonderful screen like this showing all your currently installed apps. Don't judge.**
***

3. Once you scroll near the bottom of the "Windows Features" window that just popped up, make sure the checkbox for "Turn Windows Features on or off" is checked:
***
![WinSubForLinux](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/WindowsSubsystemForLinux.png)

**And once you click the button, you should see a screen similar to this one.**
***

4. Take a deep breath.

5. See? That wasn't so bad. Now is the fun part that any phone app user will have much less trouble with. We will use our beloved Microsoft Store app (you can also conveniently find it... anywhere... in Windows 10). But if you still can't find it, search for it in the Windows search bar at the bottom of the screen. If you're still having issues, you may have bigger problems to worry about than downloading an obscure GitHub Repo. Anyway, Step 5... Open up the Microsoft Store app, and search "Ubuntu" in its search bar:
***
![MicrosoftStoreUbuntu](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/MicrosoftStoreUbuntu.png)

**You will get a screen similar to this. Clearly there are lots of smart people working on other ways to bridge the UNIX-Windows gap. Thankfully, only a small part of this is our job.
***

6. Now, if you are daring, you can try the 18.04LTS version, but at the time of writing this, it is too early to test a still-finicky piece of software on a still-finicky OS version. In due time, this will change as things do. So on that note, until at least mid-2019 I would stick to the older, more stable Ubuntu 16.04LTS. So, that's essentially all you need to do if you want to use all your standard UNIX command in the Windows Command Prompt. Only six short steps! Oh wait...

7. Run steps 1-6 from the [Linux/MacOS instalation instructions](https://github.com/mikeCplus/quickERP/wiki/Download-and-Install#linuxmacos-recommended). But this time, obviously use the newly installed Ubuntu Terminal instead of the typical Windows Command Propmt. ****(My sincere apologies, oh humble, faithful, patient, perhaps stubborn, but **persistent** Windows user, but at least we have found a way!)***** 

** DISCLAIMER: This was not meant to be a comprehensive walkthrough of setting up the UNIX subsystem for Windows: for more info, check [this link](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/). There are many more resources and if all goes well there will be much more work in this area in coming years... **