# Nexus 5X disconnect

We have a known issue with Nexus 5X right now. After selecting the PandwaRF in the Scan screen, it shows a Connected and shortly after a Disconnected message.

We will fix the Nexus 5X issue in coming releases.

Please try to clear your phone Bluetooth device cache.

[Google Search "Android remove a Bluetooth pairing"](https://www.google.fr/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=Android+remove+a+Bluetooth+pairing)


[Google Search: "android clear bluetooth device cache"](https://www.google.fr/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=android%20clear%20bluetooth%20device%20cache)

# OnePlus
Unexpected BLE disconnect


# Samsung Galaxy Sx
Unexpected BLE disconnect

# PandwaRF app cannot find any device when pressing the "Scan" button
After upgrading to Android version 6.0 Bluetooth Low Energy (BLE) scanning will only work if Location services are enabled on the device.
Please check that you have enabled your phone GPS.

# Sending data bigger than size 250 may cause the PandwaRF to hang or disconnect
We are currently working to fix this.
Until then we recommand capturing and transmitting payload smaller than 250 bytes.
[Update 17/07/2017] Issue fixed, please wait until Nordic BLE FW 0.9.8 update is OTA-deployed.

# TX data in 2-FSK mode doesn't work
but 2-FSK RX works.
We are currently working to fix this.

# Spectrum Analyzer doesn't support sliding/zooming/pinching
We know the Specan has some issues. Please do not change the settings on the fly. Always stop the Specan before changing a setting.

# Spectrum Analyzer refresh rate is very slow
Reduce the Packet Interval. Warning: reducing packet interval too low may overflow the BLE link.
If you still experience low data rate, then it is probably because your phone policy doesn't allow BLE connection with small Connection Interval value. This implies low throughput. Please have a look at [[Measuring the throughput of the BLE link between your Android phone and PandwaRF | Android-Fragment-Ble-Perf]]







