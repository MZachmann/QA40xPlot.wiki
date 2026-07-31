It is easy to save the group of test results for a single piece of equipment using File Save and then open them at any time using File Open.

The file contains a tree of data as seen below. Note that all the data in each test's Get list is embedded into the full file save.


    Root --- Configuration Data
           --- All settings 
           --- The current configuration shown in each page
         --- Test Results by Page
           --- For each test/page with data->
             --- The (last) Time output data and, if averaged, the averaged frequency data
             --- The configuration for that specific test (sample rate, FFT size, voltage, DUT method, ...)
             --- The Test Result for each entry in the Get List on the page
               --- Each gotten Test Result has Time, Frequency, and Configuration info

File Get... which was added recently, loads an entire file but places the data into the first 'get' entry for each test that has data. Try it with a saved file and it's pretty clear.

Click the image below to see a discussion of File Open and File Save
[![QA40xPlot DUT Voltage Modes](https://img.youtube.com/vi/-ZUYSxcUs10/0.jpg)](https://www.youtube.com/watch?v=-ZUYSxcUs10)

