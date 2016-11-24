Before trying to capture RF data, you need to know what is the data rate of the RF data being sent by your device.

# Setup the data rate measurement

In RX/TX tab:
* Setup the frequency your device is using to transmit.
* Enter a data rate, used as a sampling rate. For example if you think your device is transmitting at 3000 Bits/s, you must sample at least at twice this rate, which is at least 6000 Bits/s. Let's enter 10000 Bits/s just to have enough precision.
* Click on the **Measure** button

[![PandwaRF_Android_Data_Rate_Meas_Start.png](https://s6.postimg.org/be1xcumr5/Pandwa_RF_Android_Data_Rate_Meas_Start.png)](https://postimg.org/image/6s5t4i17x/)



# Result of the data rate measurement

* Data capture indication shall display "Data rate meas setup" and the progress bar shall be animated
* Force a transmission on the device you want to measure, eg. if it is a remote control, press the button
* Data rate shall slowly go down from 10000 to whatever the data rate of your device is, in our case: 1554 Bits/s

[![PandwaRF_Android_Data_Rate_Meas_End.png](https://s6.postimg.org/7gennfzxt/Pandwa_RF_Android_Data_Rate_Meas_End.png)](https://postimg.org/image/5olosjgkt/)

You can now use this optimized data rate as a basis for capturing RF data for your device.
Of course you can always use a higher data rate, but it will be use more bandwidth of the BLE link.
If you want correct RF data capture, do not use a data rate lower than the measured value.




