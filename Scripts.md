## Table of Contents
* [study_run.py](https://github.com/mikeCplus/Muse_EEG/wiki/Scripts#study_runpy)
* [scripts/acquire.py](https://github.com/mikeCplus/Muse_EEG/wiki/Scripts#scriptsacquirepy)
* [scripts/task_skelleton.py](https://github.com/mikeCplus/Muse_EEG/wiki/Scripts#scriptstask_skeletonpy)

## Scripts

### *study_run.py*
##### **PROCEDURE** #####
* Creates a parallel process, such that one process acquires/aligns the data, and the other runs the task, both of which have access to the same UNIX timestamps and can thus record EEG data at a stable rate along with timestamps in parallel. 
##### **OUTPUT** #####
* Output files from scripts/acquire.py      
* Output file from scripts/task_skeleton.py

### scripts/acquire.py
##### **PROCEDURE** #####
* Acquires the cortical (and artefact) data
##### **OUTPUT** #####
* EEG amplitude data for each sample/time point (_acq.csv)
* Aligned to be within microsecond accuracy of the original data

### scripts/task_skeleton.py
##### **PROCEDURE** #####
* This is the file that defines the task
* This file can potentially be changed to fit different paradigms
##### **OUTPUT** #####
* Presents the task on the screen
* List of behavioral (button press) response types and latencies (_tsk.csv) 