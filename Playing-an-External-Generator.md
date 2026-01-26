If you are testing a DAC or other signal source then it is easy to have QA40xPlot use that signal source instead of (or in addition to) the QA40x signal generators. It takes a bit of setup in the Settings page and remember to turn it off when you're done.

## Setup

To use the signal generator it must be supported by Windows as a sound device. There are a few relevant Settings->

<img width="600" alt="image" src="https://github.com/user-attachments/assets/9d534761-9106-4760-b38d-8dba27695f98" />

Play Audio With: select from only the QA40x, both devices, or only the selected sound device. If you select only the selected device then the QA40x generator is turned off. If you select the QA40x then all other Play Device options are ignored.

Play Device Channels: because QA40xPlot has to synchronize the sound device differently than an internal generator it's important to tell the program which channels use sound device input. The options include None, Left, Right, and Both. **If you select None then the external device will not be synchronized**.

Play Device Name: this is a dropdown with all recognized Windows sound devices. Pick the one you want.

Play Device Delay: this helps QA40xPlot by indicating how long to wait for the Windows device to actually generate the waveform. You can enter a positive number (in ms) that QA40xPlot will use for the delay or a negative number (in -ms) that tells QA40xPlot to use at most that delay while trying to figure out the correct delay.




