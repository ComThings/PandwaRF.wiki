This tab is used to:
* capture data from your PandwaRF
* transmit data to your PandwaRF

Parameters that need to be setup before use are:
* Frequency in Hz: range is [300000000, 928000000] Hz
* Modulation: 2-FSK, GFSK, MSK, ASK, and OOK modulation formats are supported
* Data rate: do not go higher than 10000 Bits/s if you are doing data capture. If you are doing [[Data rate measurement | Android-Data-Rate-Measurement]], you can go as high as 100000 Bits/s
* Repeat: 0 (no repetition)
* Desired Payload: Indicate how many bits you want to capture. Capture duration will be : Desired Payload x Data rate seconds
* Captured Payload: indicates the number of bits already captured
Frame Length: you can specifiy the size of the packet the CC1111 transceiver needs to capture before sending it to Android
* 






