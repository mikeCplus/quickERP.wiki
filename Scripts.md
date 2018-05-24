## Table of Contents
* [study_run.py](https://github.com/mikeCplus/quickERP/wiki/Scripts#study_runpy)
* [muse-io](https://github.com/mikeCplus/quickERP/wiki/Scripts#muse-io)
* [scripts/acquire.py](https://github.com/mikeCplus/quickERP/wiki/Scripts#scriptsacquirepy)
* [scripts/task_skelleton.py](https://github.com/mikeCplus/quickERP/wiki/Scripts#scriptstask_skeletonpy)

## Scripts

### *study_run.py*
##### **PROCEDURE** #####
* Creates a parallel process, such that one process syncs with the muse device (muse-io) and acquires/aligns the data (acquire.py), and the other runs the task (task_skeleton.py), both of which have access to the same UNIX timestamps and can thus record EEG data at a stable rate along with timestamps in parallel. 
##### **OUTPUT** #####
* Output files from scripts/acquire.py      
* Output file from scripts/task_skeleton.py

### *muse-io*
##### **PROCEDURE** #####
* Here is the [**main Muse website**](http://developer.choosemuse.com/) for anyone interested.
* One of the two parallel processes run by study_run.py. This one ensures consistent signal reception from the Muse device, and its output ends up as each of the lines in each participant's *_acq.csv file. This script is what collects the raw, acquired EEG data in just the way we want it.
##### **OUTPUT** #####
* Output files that end up in task/participants/[pid]/*_acq.csv

### scripts/acquire.py
##### **PROCEDURE** #####
* Acquires the cortical (and artefact) data
##### **OUTPUT** #####
* EEG amplitude data for each sample/time point (*_acq.csv)
* Aligned to be within microsecond accuracy of the original data

### scripts/task_skeleton.py
##### **PROCEDURE** #####
* This is the file that defines the task
* This file can potentially be changed to fit different paradigms
##### **OUTPUT** #####
* Presents the task on the screen
* List of behavioral (button press) response types and latencies (*_tsk.csv)