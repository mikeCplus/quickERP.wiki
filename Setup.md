### Setup
#### Linux/MacOS
1. Turn on BlueTooth discovery on both your computer and the Muse headset (by pressing and holding the button on the Muse device for about 5 seconds, and you should be able to see Muse with some number under your available bluetooth devices. For now, the Muse will be 'paired' but will not be able to remain connected.
![Muse device is "paired' in BlueTooth but does not stay connected.](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/BlueTooth_MuseSettings.png)<br />
This is a shame. If you'd like to give up at this point, be my guest! :) <br /> <br /> <br /> <br />
   ## [[But this is nothing literally a few bits of code cannot fix!]] <br />
   #### Therefore, we must run a simple one-line application in the Terminal that will run in the background and allow us to capture every sample from each channel. At 500Hz+, this is accurate enough to capture accurate and reliable (and in time, hopefully replicable) EEG data. Incredible? You be the Judge... <br />
2. But, first things first. We must determine the IP address of your Muse headset. To do this in Ubuntu, find the Bluetooth Setting Panel. Here is one way to do it: <br />
3. Access the Bluetooth Settings from the little bluetooth icon at the top right in Ubuntu 16.04.
![BluetoothSettings](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/bluetooth_settings.png)
4. In this new menu, once you click on the paired Muse device, the address should appear at the right side.
![IPAddressExample](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/IP_example.png)
5. Once you have the Muse Device's IP address, you can type the following command into your Terminal window. Here is an example of a muse-io command that will work for acquiring up to 8 channels of EEG data at known 10/20 sites.
![muse_io_cmd](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/bluetooth_before_muse.png) <br />
Typically, the form will be something like this: <br />
`>> muse-io --no-dsp --lsl-eeg EEG --preset AB --device XX:XX:XX:XX:XX:XX` <br />
Simply replace the XX's above with the Muse device's IP address you have located earlier.
6. Once you run this command, muse-io will take a moment to search for the Muse device, and once it finds it, you should get a screen similar to this: <br />
![Muse_connected](https://github.com/mikeCplus/Muse_EEG/blob/master/wiki/img/Muse_connected.png)
This screen displays live stats about different parameters of your Muse device. Leave this process running (You can even minimize it if you'd like) for the duration of the recording.

#### Windows
1. Turn on BlueTooth discovery on both your computer and the Muse headset (by pressing and holding the button on the Muse device for about 5 seconds, and you should be able to see Muse with some number under your available bluetooth devices. For now, the Muse will be 'paired' but will not be able to remain connected.
2. [[[WE NEED TO FIGURE OUT THE REST - [LEAVE AN ISSUE](https://github.com/mikeCplus/Muse_EEG/issues) IF A QUICK, EASY, AND ELEGANT SOLUTION IS AVAILABLE]]]
3. Chances are, it's not too different from Linux/MacOS. Fingers Crossed.