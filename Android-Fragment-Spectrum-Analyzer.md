# Android Spectrum Analyzer:
## Parameters:
* RSSI: real time RSSI value, in dBm
* Max RSSI: highest RSSI value observed for the last X measurements, in dBm
* Avg RSSI: Average RSSI, computed from the last X measurements, in dBm
* Max Ever RSSI: highest RSSI value observed sinc ebeginning of the capture, in dBm
* RSSI Auto Scale: if setn RSSI range is automatically computed from min/max RSSI observed. Use this mode in case of very low signals.
* Start Freq: base frequency, in MHz
* Number of channels: number of RSSI samples captured, starting at Start Freq
* Increment: channel spacing (separation between each measure), in Hz.
* Packet interval: delay between each capture of a full frequency range, in ms. Only used in BLE mode.

Note: End Freq = Start Freq + (Number of channels * Increment)



## Spectrum Analyzer in BLE mode
[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Specan_BLE.png|alt=PandwaRF Spectrum Analyzer BLE mode]]

BLE has a limited bandwidth so some constraints are set:
* the number of channels is fixed to 52 to optimize BLE bandwidth
* the packet interval is set to default to 100 ms to not saturate the BLE link. You can change this value if you think you have a much better BLE connection with your phone.


## Spectrum Analyzer in USB mode
[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Specan_USB.png|alt=PandwaRF Spectrum Analyzer USB mode]]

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



