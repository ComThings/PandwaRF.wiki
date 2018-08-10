This tab can be used to check the different SW and FW informations. When you connect to a PandwaRF, you will be notified by a toast message if there is a new FW version so you don't have to check here every time you start the app.

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Android_FW_update.png|alt=PandwaRF PandwaRF Android FW update]]

## Warnings
### Nordic FW update issue
**Nordic FW update may fail if device is bonded.**
Please clear bonding information and retry Nordic FW update (remember to decline bonding request on next connection).

### CC1111 FW update issue
If you encounter issues while updating the CC1111 FW (progress stuck, timeout, etc...), maybe the way PandwaRF uses your phone BLE stack has to be tweaked. You can change that from PandwaRF app Settings menu.

* In Menu/Settings/Tweaking/**BLE TX enqueue mode**, uncheck the box
* PandwaRF BLE stack is now in fallback mode
* Close the app, and retry.

The 2 options for **BLE TX enqueue mode** are:
* **Normal mode**: Enqueue all TX packets into a FIFO queue. Faster, but can freeze sometime.
* **Fallback mode**: Send one BLE packet at a time, waiting for previous packet to be sent before enqueuing new one. Safer but slower.

Note: Changes will be effective at next connection.




