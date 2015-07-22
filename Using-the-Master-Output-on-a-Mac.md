On a mac one cannot directly capture the master output unfortunately. However, there is a good Open-Source project called [Soundflower](https://github.com/RogueAmoeba/Soundflower/) that creates a virtual Output which can also record. 

To set everything up (only once):

1. Download and install soundflower. Restart your Mac.
1. Open "Audio-Midi-Setup" (search it using spotlight, its on every Mac).
1. If the audio window is not visible, select Window > Show audio window
1. Click "+" in the bottom left, choose "Create multi-output device"
1. Select your new device from the menu on the left. Do a slow double click and rename it to "Loop Output"
1. Enable the checkboxes for "Output (built-in)" and "Soundflower (2ch)" in the settings on the right 

Now, each time you want to see the XY-Plot of an application: 

1. Start playing your thing. Adjust the volume to a nice level
1. Alt+Click on the OS X speaker icon, top right in the menu bar. Select "Loop Output"
1. Start the oscilloscope application, select "Soundflower (2ch)" as input device. 