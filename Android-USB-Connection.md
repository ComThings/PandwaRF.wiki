We have designed PandwaRF to be connected to an Android smartphone either using Bluetooth Smart or a USB cable.

Connecting in USB gives you more throughput than in BLE connection.
This is clearly visible in RX capture and Spectrum Analyzer mode.

But if you connect in USB, you **cannot** access some PandwaRF services that are only available in BLE.
List of features not available in USB mode:
* Bus Service:
  * Device information
  * Firmware information
  * Battery measurement
* FW update:
  * Nordic FW update
  * CC1111 FW update
* Self Test
* Bus Service Extended
* BLE throughput measurement
* BLE parameters
* BLE errors

To connect to PandwaRF using USB, your phone needs to have the [USB Host feature](https://en.wikipedia.org/wiki/USB_On-The-Go).

# Micro USB OTG Male-Male cable
If you decide to connect PandwaRF to Android using a USB cable, you need a **Micro USB OTG Male-Male cable** (provided). Both ends of the cable are not equal:
* The red end should be connected to the Smartphone
* The black end is connected to PandwaRF

Do not try to assemble 2 normal USB cables as in [#77](https://github.com/ComThings/PandwaRF/issues/77). The result is highly uncertain.

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_USB_OTG_Male_Male_cable.jpg| alt=PandwaRF_USB_OTG_Male_Male_cable.jpg]]

Note also that the PandwaRF Android app can connect either to :
* PandwaRF. This is the prefered device as it gives access to all features: RX/TX/BF/SpecAn/DRM
* [Yard Stick One](http://greatscottgadgets.com/yardstickone/). Limited features: RX/TX
* RfCat dongle ([Black version](http://int3.cc/products/rfcat) or [Texas Instruments development kit version](http://www.ti.com/tool/cc1111emk868-915)). Limited features: RX/TX

# USB status

Last USB status is with:
* Android App v1.4.21 
* Firmware Nordic v0.11.1
* CC1111 v1.1.1

USB has been tested and works fine with:
* Motorola MotoE2 on Android 6.0, API 23
* LGE Nexus 5x, Android 8.1.0, API 27
* Samsung Galaxy S5 SM-G900T, Android 6.01.1, API 23
* Xiaomi Redmi 5, Android 7.1.2, API 25

