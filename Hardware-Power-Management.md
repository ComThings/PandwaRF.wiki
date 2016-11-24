PandwaRF is shipped in shutdown mode.

If it is first use after unpacking the device, you need to wake up PandwaRF. 

# PandwaRF wake-up
To wake up PandwaRF :
* Prefered method: Plug PandwaRF onto an USB power source (Orange & Blue lights shall blink slowly to indicate charging & BLE advertising), or
* Alternate method: Open the plastic enclosure and press any button (Blue light shall blink slowly to indicate BLE advertising).

Several LEDs are used to indicate power status. Cf. [[LEDs Indication States | Hardware-LEDs-Indication-State]]

While charging, orange LED will blink slowly.
When charged, orange LED remains on.

# PandwaRF low power mode
When not plugged onto USB and not connected in BLE, PandwaRF enters low power mode and only advertise to allow BLE connection. 
In this mode Blue LED blinks every 10s.

# PandwaRF shut down
In case you need to shut down PandwaRF completely, the only method now is to open the enclosure and press any of the 4 buttons (not the reset button) for 2s.

[![PandwaRF Big   Legend_buttons.jpg](https://s6.postimg.org/cexko8ecx/Pandwa_RF_Big_Legend_buttons.jpg)](https://postimg.org/image/5bpp8m8x9/)

PandwaRF will shut down completely and will stop advertising.

**Warning**: in this mode, your smartphone will not be able to discover or connect to your PandwaRF.

Pressing any of the 5 buttons will wake up the PandwaRF.

**Note**: we will soon release a new feature allowing to shut down PandwaRF from your smartphone.



