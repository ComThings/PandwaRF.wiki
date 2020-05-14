Once connected to your PandwaRF Marauder (same procedure as for a regular PandwaRF), you can configure the Marauder for correct scanning and recording.

The following information applies to all variants of PandwaRF Marauder (Basic, Standard & Ultimate), but some fields may change (number of available slots, number of frequency bands, etc...).

![f](https://github.com/ComThings/PandwaRF/blob/master/resources/Marauder_Android_Config.png)

**Note on Marauder memory usage:**

The Marauder records data in slots of 1 second. Each 1s capture consume one slot, whatever the sampling rate is. If Marauder detects a transmission of more than 1s, it will keep storing data in memory slots for as long as the transmission lasts. Eg. for a 3s transmission, 3 slots will be consumed.

The Marauder Basic has 256 slots, and the Standard and Ultimate variants have 512 slots.

Most key fobs transmission do not last more than 1s, so generally 1 slot is enough for storing all the information.

The sampling rate has an impact on the speed at which the slots are consumed. The higher the data rate, the more data is generated, the faster the slot gets filled.

This means a 1s capture at 20000 bits/s will generate twice more data than a 1s capture at 10000 bits/s.

# Parameters that need to be set up before use

- **Frequency**

  - You can either:
    - choose one the predefined frequencies (433.92, 868.8, etc...)
    - set a custom frequency value in Hz: the range is [300000000, 928000000] Hz

- **Modulation**: 2-FSK, GFSK, MSK, ASK, and OOK modulation formats are supported

- **Deviation**: When FSK/GFSK modulation is used the DEVIATN register specifies the expected frequency deviation of incoming signal in RX and should be the same as the TX deviation for demodulation to be performed reliably and robustly.

- **Sampling Rate**: do not go higher than 10000 Bits/s if you are doing data capture. Remember: it is always better to know the target device data rate. See [Data Rate Measurement](https://github.com/ComThings/PandwaRF/wiki/Android-Data-Rate-Measurement) for more information.

- **RX compression**: if the sampling rate is much higher than data rate of incoming signal, the captured data will contain redundant information and more data bits than required. This additional bits will fill the 1s slot faster than when sampling rate and data rate are the same. Using RX compression can reduce the amount of data to be saved in the 1s slot. Enabling RX compression is only useful when sampling at high sampling rates (more than 10000 bits/s). if you enable RX compression while sampling at the same rate as transmission data rate, PandwaRF will generate more data than without RX frame compression. Recommendation is to **enable RX frame compression when sampling more than 10x times faster than data rate of incoming transmission**.

- **RF Power amplifiers**: Choose to enable RX RF power amplifiers as explained in [Android Fragment RF Power Amplifiers](Android-Fragment-RF-Power-Amplifiers). Only RX amplifier will be enabled, which correspond to Power Mode 2

Once configuration is complete, press Start capture button and Marauder will start RF capture.

You can now disconnect Marauder app from Marauder device. Marauder will continue to record RF data.

The internal battery shall allow the Marauder to operate between 10h to 20h, based on configuration. You can supply additional power to the Marauder by plugin a USB power bank.

To see how to retrieve captured data, jump to [Android Marauder Fragment Captured Data](Android-Marauder-Fragment-Captured-Data)
