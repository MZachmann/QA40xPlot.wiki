QA40xPlot has the ability to use any WAV file as the source signal through your QA40x analyzer. This is (almost) as simple as just entering it into the dialog. In fact, in Spectrum, and Oscilloscope, you get a waveform choice.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/2ada93ec-35c3-4d0e-a8b1-ac90287aa243" />

Select WaveFile from the list then click the Eighth-Note button and select a WAV file. Then it will look like this->

<img width="231" alt="image" src="https://github.com/user-attachments/assets/04c8bff0-19c2-4ece-a59e-9a2dfe01891e" />

There is some processing done to the file to make it fit into your selected FFT Size and Sample Rate. The wave is resampled to your sample rate and the size is either trimmed to fit the FFT Size or padded with silence to fill the FFT Size. Also, the waveform is scaled so that the maximum RMS amplitude is your selected generator voltage.

Remember the total sweep time is FFT Size / Sample Rate seconds.

To try this out it is probably simplest to use the Oscilloscope where you can see the waveform.

Click the image below to see a WAV file in use.
[![QA40xPlot WaveFile](https://img.youtube.com/vi/kkk/0.jpg)](https://www.youtube.com/watch?v=kkk)
