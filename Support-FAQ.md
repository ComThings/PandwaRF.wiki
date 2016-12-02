Here are some frequently asked questions:

Q: I try to sniff many RF devices and PandwaRF never see anything. Is it normal ?

A: To sniff you need to know the frequency. It is generally written on the device. Try also the specan page to have an idea of the frequency. Also the modulation needs to be known by PandwaRF. Have a look at the wiki for more details (link on PandwaRF home page)

***

Q: After selecting the PandwaRF in the Scan screen it shows a connected message and shortly after a disconnected message.

A: This kind of disconnect can occur when:
* there is a bluetooth service or characteristics change. Did you try checking the "Connect & refresh cache" checkbox in **Scan** page ? 
* when battery is low. Is your PandwaRF charged completely ?
* when BLE RSSI level is too low (your phone is too far from PandwaRF). Get closer.


***
Q: How do I power PandwaRF off ?

A: Right now, You don't. PandwaRF enters sleep mode when not connected.

***
Q: How do I power PandwaRF on ?

A: Cf [[Hardware Power Management | Hardware-Power-Management]]

***
Q: How can I know if my phone supports Bluetooth Smart (aka Bluetooth Low Energy) ?

A: We you start PandwaRF application, if you see a message: "This device does not have a Bluetooth Smart feature :-(" it means that your phone doesn't meet the [requirement for BLE connection](Project-Information-Requirements). To double check, install [System Info for Android](https://play.google.com/store/apps/details?id=com.electricsheep.asi&hl=fr) and check in System/Functionnalities and check if you see **android.hardware.bluetooth.le** ?


