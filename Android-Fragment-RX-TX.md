This tab is used to:
* capture data from your PandwaRF
* transmit data to your PandwaRF

[![PandwaRF_Android_RX_TX_1.png](https://s6.postimg.org/6nt5lwl9t/Pandwa_RF_Android_RX_TX_1.png)](https://postimg.org/image/oqm8d4h4d/)

# Parameters that need to be set up before use
* **Frequency** in Hz: the range is [300000000, 928000000] Hz
* **RX Filter BW** in KHz: Receiver Channel Filter Bandwidth: For best performance, the channel filter bandwidth should be selected so that the signal bandwidth occupies at most 80% of the channel filter bandwidth. If RX capture with Auto value gives incorrect results (lot of 0), it probably means that the **Frequency** value is not centered onto the signal you are trying to capture. Solution can be to adjust the **Frequency** or to increase the RX Filter BW (but doing so may capture also some side signals). The range is [54-750 KHz].
* **Modulation**: 2-FSK, GFSK, MSK, ASK, and OOK modulation formats are supported
* **Data rate**: do not go higher than 10000 Bits/s if you are doing data capture. Remember: it is always better to know the target device data rate. See [[Data Rate Measurement | Android-Data-Rate-Measurement]] for more information.
* **Repeat**: 0 (no repetition)
* **Desired Payload**: Indicate how many bytes you want to capture. The capture duration will be : Desired Payload x Data rate seconds. 
  * If value is too low, captured sequence may not be complete. 
  * If value is too high, PandwaRF app will not stop the capture by itself and you will have to stop it manually.
* **Captured Payload**: indicates the number of bytes already captured
* **Frame Length**: you can specifiy the size of the packet that the CC1111 transceiver needs to capture before sending it to Android

# What to do with your captured data
* **Link to button**: pressing a button will copy a previously captured data into the PandwaRF internal memory associated to a button (1 to 4 slots). You can then use this data by pressing the [[physical button on the PandwaRF board | Hardware-Architecture#button-position]] (not convenient since you have to open the enclosure, or navigate to [[Bus Service Extended page | Android-Fragment-Bus-Service-Extended]] (not very easy too since you have to enable GodMode). _Todo: make this button usage easier._
* **Post to API**: you can send the captured data to your own server for processing. Cf. [[RX Data Post Rest API | Android-RX-Data-Post-Rest-API]]
* **Save**: save captured RX data to Android data storage
* **Load**: load RX data from Android data storage
* **Delete all**: erases previously saved RX data from internal storage. Be careful if you want to keep some data...

# Capture and transmit data
* **Sniff**: send capture data order to the PandwaRF dongle, using setup parameters
* **Xmit**: transmit whatever data is shown below this button, using setup parameters
* **Clear**: erase RX/TX data buffer (Android side)
* **Display**: uncheck if you are not interested in viewing the captured data. The most useless parameter of this app.



# Details on RF data reception (aka RF sniffing)
It is important to remember that every RF data you request PandwaRF to capture will then travel to the phone using a Bluetooth Smart (BLE) connection. This connection is relatively slow and depends on what smartphone you have (see [[Measuring the throughput of the BLE link between your Android phone and PandwaRF | Android-Fragment-Ble-Perf]]).

So it is important to capture data at a _correct_ rate.
A _correct_ rate means:
* not too high as it would be a waste of bandwitdh and might overload the BLE link
* not too low as it could cause the captured data to be wrong (missing bits due to under-sampling)

To measure the data rate of the RF device you want to sniff, check [[Rx Data Rate Measurement | Android-Data-Rate-Measurement]].







