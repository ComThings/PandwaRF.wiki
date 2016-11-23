Before you can use your PandwaRF device, you need to connect it to your smartphone.
First scan for all nearby PandwaRF devices using the "SCAN" tab of the application.

If there is a PandwaRF nearby, you shall have a something like this:

![Pandwa_RF_Android_Scan](https://s6.postimg.org/6298mwwj5/Pandwa_RF_Android_Scan.png)

In this snapshot, we can see 2 PandwaRF advertising and available for connection.

You have 2 options for connection: 
* **Reconnect if link loss**: will automatically attempt to reconnect the dongle if there is a disconnect (eg. due to app going in background).
* **Connect refreshing the cache**: the Android Bluetooth device cache will be cleared before reconnection forcing all BLE services and characteristics to be re-fetched from PandwaRF. Use this option in case you have some spurious disconnections just after you connect the PandwaRF. This option is _in theory_ longer than connecting using the Android cache.

Once you have decided which PandwaRF to connect, click on it.

You will be automatically prompted to the [Bus Service tab](https://github.com/ComThings/PandwaRF/wiki/Android-Fragment-Bus-Service).

Note: You can stop & restart the scanning at any time.