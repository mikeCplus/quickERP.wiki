### Table of Contents
* [Linux/MacOS](https://github.com/mikeCplus/Muse_EEG/wiki/Usage#linuxmacos)
* [Windows](https://github.com/mikeCplus/Muse_EEG/wiki/Usage#windows)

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