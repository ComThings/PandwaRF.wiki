PandwaRF is shipped in shutdown mode.

If it is the first use after unpacking the device, you need to wake up PandwaRF. 

# PandwaRF wake-up
PandwaRF will awaken if a button is pushed or if USB is plugged in.

To wake up PandwaRF :
* Preferred method: Plug PandwaRF onto an USB power source (the Orange & Blue lights will blink slowly to indicate charging & BLE advertising), or
* Alternative method: Open the plastic enclosure and press any button (the Blue light will blink slowly to indicate BLE advertising).

Starting at Rev.F, the SW5 power switch is now a ON/OFF power switch replacing the reset push button.
If your PandwaRF LEDs are off even while powered with USB, you should open the enclosure and check that **SW5 switch is in the ON position**.

# Charging
Several LEDs are used to indicate power status. Cf. [[LEDs Indication States | Hardware-LEDs-Indication-State]]

* While charging, the orange LED will blink slowly.
* When charged, the orange LED remains on.

# PandwaRF low power mode
When not plugged onto USB and not connected in BLE, PandwaRF enters low power mode and only advertises to allow BLE connection. 
In this mode the Blue LED blinks every 5s: <img src="https://github.com/ComThings/PandwaRF/blob/master/resources/LED/led_blue_0.2Hz.gif" alt="led_blue_0.2Hz.gif" width="20">

# PandwaRF shutdown
In case you need to shut down PandwaRF completely, you can:
* force a full power off from the BUS Service page. 
* open the enclosure and press SW1 button (the button close to the USB connector) for 2s.

PandwaRF will awaken if a button is pushed or if USB is plugged in.

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Big_Legend.jpg | alt=Pandwa_RF_Big_Legend.jpg]]

PandwaRF will shut down completely and will stop advertising.

**Warning**: in this mode, your smartphone will not be able to discover or connect to your PandwaRF.

Pressing any of the 5 buttons will wake up the PandwaRF.

# Battery charging
PandwaRF has an integrated Battery Gas Gauge, allowing to precisely measure the remaining battery capacity.
For the measurement to be precise, PandwaRF needs to be fully charged at least once. It will then initialize its coulomb counter to 100%. Once unplugged from power source, it will start monitoring its own consumption.
* When charging, PandwaRF Orange LED blinks once per second: <img src="https://github.com/ComThings/PandwaRF/blob/master/resources/LED/led_orange_blink_1Hz.gif" alt="led_orange_blink_1Hz.gif" width="20"> 
* When charged, PandwaRF Orange LED remains ON: <img src="https://github.com/ComThings/PandwaRF/blob/master/resources/LED/led_orange_on.png" alt="led_orange_on.png" width="20"> 

