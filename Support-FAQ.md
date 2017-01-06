Here are some frequently asked questions. If you have a specific question, ask it through the [PandwaRF Forum](http://pandwarf.boards.net/) and we will update both forum and this wiki section.



# I try to sniff many RF devices and PandwaRF never sees anything. Is it normal ?         
To sniff you need to know the frequency. It is generally written on the device. Try the specan page too to have an idea of the frequency. Also, the modulation needs to be known by PandwaRF. Have a look at the [[Rx/Tx wiki section| Android-Fragment-RX-TX]] for more details.
                              
# After selecting the PandwaRF in the Scan screen it shows a connected message and shortly after a disconnected message.

This kind of disconnect can occur when:
* there is a bluetooth service or characteristics change. Did you try checking the "Connect & refresh cache" checkbox in **Scan** page ? 
* when battery is low. Is your PandwaRF charged completely ?
* when the BLE RSSI level is too low (your phone is too far from PandwaRF). Get closer. 

# How do I power off PandwaRF ?       
Right now, you don't. PandwaRF enters sleep mode when not connected.              

# How do I power on PandwaRF ?   
Cf [[Hardware Power Management | Hardware-Power-Management]]        

# How can I know if my phone supports Bluetooth Smart (aka Bluetooth Low Energy) ?
When you start the PandwaRF app, if you see the message: "This device does not have a Bluetooth Smart feature :-(" it means that your phone doesn't meet the [requirement for BLE connection](Project-Information-Requirements). To double check, install [System Info for Android](https://play.google.com/store/apps/details?id=com.electricsheep.asi&hl=fr) and check in System/Functionnalities and check if you see **android.hardware.bluetooth.le** ?
                                  
# Unexpected BLE disconnect
It can be due to a low battery voltage, not providing enough juice for a correct BLE/CC1111 functionning. Check that PandwaRF battery is charged.
