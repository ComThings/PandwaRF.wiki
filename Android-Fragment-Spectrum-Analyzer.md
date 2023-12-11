# Android Spectrum Analyzer:
## Parameters:
* **RSSI**: Real-time Received Signal Strength Indication (RSSI) value, measured in dBm.
* **Max RSSI**: The highest observed RSSI value among the last X measurements, expressed in dBm.
* **Avg RSSI**: Average RSSI, computed from the last X measurements, in dBm
* **Max Ever RSSI**: highest RSSI value observed sinc ebeginning of the capture, in dBm
* **RSSI Auto Scale**: When enabled, the RSSI range is automatically computed based on the observed minimum and maximum RSSI values. This mode is recommended for very low signal scenarios.
* **Auto frequency finder**:  When enabled, the spectrum analyzer is not initiated **until a frequency is detected**. Data corresponding to the detected frequency are then displayed on the view.
* **Start Freq**: base frequency, in MHz.
* **Number of channels**: Indicates the count of RSSI samples captured, starting at the specified **Start Freq**
* **Increment**: Represents the channel spacing, which is the separation between each measurement, measured in Hz.
* **Packet interval**:  Represents the delay between each capture of the full frequency range, measured in milliseconds. This parameter is applicable only in BLE mode.

Note: End Freq = Start Freq + (Number of channels * Increment)


## Highest RSSI selection
When SpecAn is started, it will automatically select the frequency with the highest RSSI value (Received signal strength indication).
No need to setup the frequency manually, it is done for you on-the-fly while RF band is scanned. Each highest RSSI peak detected also updates the frequency in the other pages (RX/TX, Brute Force, De Bruijn, etc…) and you can directly receive or transmit on this frequency.

Clicking on the graph will disable automatic highest RSSI selection, allowing you to set the frequency manually.

## Automatic frequency finder
The PandwaRF Rogue also has an automatic frequency finder integrated into the spectrum analyser.
When “Auto frequency finder” is enabled in the SpecAn page, the graph will automatically detect the frequency used and switch to the band (315/433/868/915, …) with highest RF activity.
This is very useful when you want to quickly find the frequency used by your remote.

## Spectrum Analyzer in BLE mode
<img src="https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Specan_BLE.png" width="400">

BLE has a limited bandwidth so some constraints are set:
* the number of channels is fixed to 52 to optimize BLE bandwidth
* the packet interval is set to default to 100 ms to not saturate the BLE link. You can change this value if you think you have a much better BLE connection with your phone.


## Spectrum Analyzer in USB mode
If you connect to your PandwaRF using an USB OTG cable, you will notice that the SpecAn refresh rate is much higher than in Bluetooth.

While connected in BLE, we have observed (depending on your phone) an average of 10 packets / second, with 52 points per packet.
In USB the measurement rate can go up to 25 packets per second, with up to 200 points per packet.

<img src="https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Specan_USB.png" width="400">

Since USB has a much higher thoughput rate than BLE, the number of channels can be adjusted from 10 to 200.
The Packet interval is also reduced to 0 ms.



## Troubleshooting
### SpecAn graph is empty
When I select the "SpecAn" tab and press "Start" button, nothing is happening?
If SpecAn graph is empty, not even a flat line, there is a problem with PandwaRF Spectrum Analyzer.
* the word "PandwaRF" must be flashing white and red in the title bar of the app to indicate a RF activity. If no, kill the app and try again.
* the PandwaRF left eye shall blink green to indicate RF measurement. If no, disconnect from the app and reconnect.
* If it still doesn't work, reset the PandwaRF

### SpecAn graph is flat
If the SpecAn shows a flat line with constant RSSI level, around -80dBm, it means no RF activity is detected on the selected band.
* check that the chosen frequency band is correct, eg. has some RF activity on it.



