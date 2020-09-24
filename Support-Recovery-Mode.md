If your PandwaRF LEDs keep blinking without any possibility to connect, even after pressing the reset button then you can choose to force a Nordic BLE FW update.

# Warning 
[Provided FW are only for PandwaRF version](https://github.com/ComThings/PandwaRF/tree/master/SW/releases/Nordic)
, not Rogue or Marauder. 

* Flashing a PandwaRF FW on a Rogue or Marauder HW will **revert your device back to a PandwaRF** !
* If you own a Rogue or Marauder, please contact us before updating the FW.
* We sometime ship PandwaRF with Nordic FW version more recent than what is currently available for OTA FW update. If you use the recovery procedure to downgrade a PandwaRF, you may have to wait until a new OTA FW update is triggered or we provide latest .hex FW.


# Preferred Method
* Download [Nordic Semiconductor nRF Connect for Android](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp&hl=fr)
* Download the [latest PandwaRF BLE Nordic binary (zip file)](https://github.com/ComThings/PandwaRF/tree/master/SW/releases/Nordic)
* In nRF Connect Android app, press Scan.
* You shall see your device called **PandwaRF**, **Rogue Pro**, **Marauder Standard**, etc...
* Connect to the device
* Click on the DFU button <img src="https://github.com/ComThings/PandwaRF/blob/master/resources/DFU_icon_2.jpg" width="48"> on the top right of the screen
* Choose "Distribution packet (ZIP)"
* Select the PandwaRF BLE Nordic zip file you have downloaded
* Nordic FW update shall begin...

# Alternate Method
* Download [Nordic Semiconductor nRF Connect for Android](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp&hl=fr)
* Download the [latest PandwaRF BLE Nordic binary (zip file)](https://github.com/ComThings/PandwaRF/tree/master/SW/releases/Nordic)
* Open the case
* Press the [SW4 button](Hardware-Architecture#button-position) and keep it pressed
* While the SW4 button is down, **press and release** the [Reset button](Hardware-Architecture#button-position) **without releasing SW4** 
* Orange and Red LEDs shall stay ON
* Release SW4 button
* PandwaRF is now in **bootloader mode**
* In nRF Connect Android app, press Scan.
* You shall see a device called **DfuTarg**
* Connect to device **DfuTarg**
* Click on the DFU button <img src="https://github.com/ComThings/PandwaRF/blob/master/resources/DFU_icon_2.jpg" width="48"> on the top right of the screen
* Choose "Distribution packet (ZIP)"
* Select the PandwaRF BLE Nordic zip file you have downloaded
* Nordic FW update shall begin...

**Note:**

[nRF Connect also exists for iOS](https://itunes.apple.com/fr/app/nrf-connect/id1054362403?mt=8)
, but we have not tested it. The procedure above should be exactly the same.



