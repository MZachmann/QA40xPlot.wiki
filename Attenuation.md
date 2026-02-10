The QA40x Audio Analyzers have programmable attenuation from 0 to 42dB to allow a range of voltages to be tested. 

At 0dB attenuation the overload is just over a volt but the noise floor is very low.

At 42dB attenuation the overload is just over 40 volts ac (RMS) but the noise floor is elevated due to the series resistance.

Click the image below to see how the attenuation block works.
[![QA40xPlot Attenuation](https://img.youtube.com/vi/jS8_nrYXLtA/0.jpg)](https://www.youtube.com/watch?v=jS8_nrYXLtA)

The noise floor is calculated only once - when the sweep run starts. Noise floor calculation takes some time so it's just done once per run.

The attenuation, when in automatic, is also calculated only once - when the sweep run starts. This gives some consistency to frequency swept data. The only test which works differently is the THD vs Amplitude test. This test recalculates the required attenuation at each voltage step and may adjust the attenuation to ensure no overload as the voltage increases during the test.

Attenuation is calculated by first calculating the gain of the device at a low input voltage (usually .001V). That voltage might be increased and retested if the gain is low. Once the gain is calculated the generator voltage is calculated (for DUT voltage output and power output settings). Finally using the gain the attenuator is set so that neither Left nor Right channels overloads the QA40x analyzer. There is a small amount of safety margin in case the voltage varies - the Safety Margin is settable in Settings.