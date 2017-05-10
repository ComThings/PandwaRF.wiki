If your PandwaRF LEDs keep blinking without any possibility to connect, even after pressing the reset button then you can choose to force a Nordic BLE FW update:

* Download [Nordic Semiconductor nRF Connect for Android](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp&hl=fr)
* Download the [latest PandwaRF BLE Nordic binary (zip file)](https://github.com/ComThings/PandwaRF/tree/master/SW/releases/Nordic)
* Open the case
* Press the [SW4 button](Hardware-Architecture#button-position) and keep it pressed
* While the SW4 button is down, **press and release** the [Reset button](Hardware-Architecture#button-position) **without releasing SW4** 
* Orange and Red LEDs shall stay ON
* Release SW4 button
* In nRF Connect Android app, press Scan.
* You shall see a device called **DfuTarg**
* Connect to device **DfuTarg**
* Click on the DFU button <img src="https://s6.postimg.org/3vl1bi7n5/DFU_icon_2.jpg" width="48"> on the top right of the screen
* Choose "Distribution packet (ZIP)"
* Select the PandwaRF BLE Nordic zip file you have downloaded
* Nordic FW update shall begin...


**Note:**

[nRF Connect also exists for iOS](https://itunes.apple.com/fr/app/nrf-connect/id1054362403?mt=8)
, but the procedure above has not been tested with it. Though above procedure will be exactly the same.



