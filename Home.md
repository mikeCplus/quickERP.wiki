## Muse EEG v.0.0.1 (18.05.08)  
##### Inspired by Brenda de Wit
##### Written by Mike Cichonski, Brad Kennedy, and Tyler Collins
##### For the Brock University Cognitive and Affective Neuroscience Laboratory (BUCANL) 
##### Under the supervision of Dr. Sidney Segalowitz, PhD
##### Copyright © 2018
___________________________________________________________

# Home
##### Table of Contents
* [Download/Install](https://github.com/mikeCplus/Muse_EEG/wiki/Download-and-Install)
  * [Requirements](https://github.com/mikeCplus/Muse_EEG/wiki/Download-and-Install#requirements)
  * [Linux/MacOS](https://github.com/mikeCplus/Muse_EEG/wiki/Download-and-Install#linuxmacos-recommended)
  * [Windows](https://github.com/mikeCplus/Muse_EEG/wiki/Download-and-Install#windows)
* [Setup](https://github.com/mikeCplus/Muse_EEG/wiki/Setup)
  * [Linux/MacOS]https://github.com/mikeCplus/Muse_EEG/wiki/Setup#linuxmacos)
  * [Windows](https://github.com/mikeCplus/Muse_EEG/wiki/Setup#windows)
* [Usage](https://github.com/mikeCplus/Muse_EEG/wiki#usage)
  * [Linux/MacOS](https://github.com/mikeCplus/Muse_EEG/wiki#linuxmacos-1)
  * [Windows](https://github.com/mikeCplus/Muse_EEG/wiki#windows-2)
* [Scripts](https://github.com/mikeCplus/Muse_EEG/wiki#scripts)
  * [study_run.py](https://github.com/mikeCplus/Muse_EEG/wiki#study_runpy)
  * [scripts/acquire.py](https://github.com/mikeCplus/Muse_EEG/wiki#scriptsacquirepy)
  * [scripts/task_skelleton](https://github.com/mikeCplus/Muse_EEG/wiki#scriptstask_skeletonpy)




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