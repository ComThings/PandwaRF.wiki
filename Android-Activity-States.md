# Connection status

The icon in the title bar should change according to the connection status:

* <img src="https://github.com/ComThings/PandwaRF/blob/master/resources/icons/ic_device_disconnected.png" alt="ic_device_disconnected.png" width="30"> : Disconnected. No BLE or USB connection.
* <img src="https://github.com/ComThings/PandwaRF/blob/master/resources/icons/ic_device_connected.png" alt="ic_device_connected.png" width="30"> : BLE Connected. Connection has been established, and BLE services and characteristics are being enumerated. PandwaRF is not useable yet. This state can last up to 3s.
* <img src="https://github.com/ComThings/PandwaRF/blob/master/resources/icons/ic_device_ready.png" alt="ic_device_ready.png" width="30"> : BLE Ready. PandwaRF device is ready in Bluetooth Low Energy mode. All features are available.
* <img src="https://github.com/ComThings/PandwaRF/blob/master/resources/icons/ic_device_connected_usb.png" alt="ic_device_connected_usb.png" width="30"> : USB Ready. PandwaRF device is ready in USB mode. All BLE features are not available. Almost all RF features are available.

# RF activity status

The application indicates if a RF activity is ongoing by PandwaRF by changing the text color of the title bar ("PandwaRF" in white/red text). The "PandwaRF" title can also blink alternatively between white and red to indicate intermittent RF activity.

## No RF (RX/TX) activity ongoing

If PandwaRF is doing nothing on the RF path, the "PandwaRF" title is displayed in white.
<img src="https://github.com/ComThings/PandwaRF/blob/master/resources/icons/RF_status_free.png" alt="RF_status_free.png">

## RF (RX/TX/BF/Specan/etc.) activity ongoing

If PandwaRF is doing something on the RF path, the "PandwaRF" title is displayed in white.
RF activity can be:

<img src="https://github.com/ComThings/PandwaRF/blob/master/resources/icons/RF_status_busy.png" alt="RF_status_busy.png">

* Reception
* Transmission
* Brute Force
* Spectrum Analyzer
* JavaScript execution
