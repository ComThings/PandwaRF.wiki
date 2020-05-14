You just received your PandwaRF and want to check if everything is working as expected? This page will guide you through all the steps to check if your PandwaRF is functional or not.

# Pre-requesite
* [Install the PandwaRF application](https://play.google.com/store/apps/details?id=com.comthings.pandwarf&hl=fr) and launch it
* Go to the **Settings** menu. You should see **Enable Dev Mode** in the **Feature** category:

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Test_Enable_Dev_Mode.png|alt=PandwaRF Test Enable Dev Mode]]

* Click on **Enable Dev Mode**. This will give you access to Self-test status, performance measurement, LED checks, etc.

# Test 1: Scanning
* The app will automatically start scanning for PandwaRF devices nearby
* You should see your device in the scan list, with the MAC address, the model version (PandwaRF/Rogue Pro), and the RSSI level

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Test_Scanning.png|alt=PandwaRF Test Scanning]]

* If you have multiple PandwaRF, they will all appear in the list

_==> If success, continue to next test_

# Test 2: Connecting
* Click on the device (leave the **Connect & refresh cache** checked and **AutoConnect** unchecked)
* The app should display _Connecting..._, then immediately after _Ready_
[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Test_Connecting.png|alt=PandwaRF Test Connecting]]

If the Status remains on _Connected_, press **Disconnect** and retry connection
* Once device is _Ready_, the Bus Service page is displayed. This page will summarize some useful information

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Test_BUS_Service.png|alt=PandwaRF Test Bus Service]]

You should see the PandwaRF MAC address and the Nordic and CC1111 FW versions

_==> If success, continue to next test_

# Test 3: Self Test
* Go to the **Self Test** in **Dev Mode** section

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Test_Power_On_Self_Test.png|alt=PandwaRF Test Power On Self Test]]

* Is there any test marked as FAILED (in red)?
Everything should be PASS. Whitelist mode or Whitelist bypass mode might be Disabled, this is OK 

_==> If success, continue to next test_

# Test 4: CC1111 registers read
* Go to the **CC1111 RF** page
* This page will allow you to test if you can read bulk data from CC1111, which is the RF chip of PandwaRF.
* Press **Read all**. All the RF registers should be displayed, with their current value.
* If you have a timeout, then something is wrong

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Test_CC1111_Registers.png|alt=PandwaRF Test CC1111 Registers]]

_==> If success, continue to next test_

# Test 5: BLE loopback mode
* Go to the **BLE Perf** page
* This page will help you measure the BLE throughput of your phone connection to the PandwaRF.
* The PandwaRF is automatically set in loopback mode for the duration of the test.
* Leave the parameters to default:
* Interval between each packet to 100ms
   * TX data size: 20 bytes
   * BLE write response disabled
   * Path: Android
   * To: BLE
* Then press **Measure**
* The number of packets sent and received should increase. If there are less received packets than transmitted packets, it is OK, don't worry.

The important point in this test is to verify that the BLE link is OK in both directions.  
[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Test_BLE_Perf.png|alt=PandwaRF Test BLE Perf]]

**Don't forget to disable loopback mode when you have finished with BLE throughput measurement**

_==> If success, continue to next test_

# Test 6: LEDs
* Go to **Bus Service Extended** page
* Check all the LEDs are working by clicking on each ON/OFF button

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Test_Bus_Service_extended.png|alt=PandwaRF Test Bus Service extended]]

_==> If success, continue to next test_

# Test 7: Spectrum Analyzer
* Grab one of your own devices (remote control, keyfobs, etc...), and find its approximate frequency band (315/433/868/915) MHz
* Enter this frequency into the **Start Freq** field and press **Start**
* Press the button of your remote control to trigger a transmission.
* You should see some peaks on the Spectrum Analyzer graph.
* If there is no visible signal on the graph, check the Amplifier Mode: it should be Off, or with RX amplifiers ON. If RF amplifiers are set to TX, this is probably why you don't see anything. Change them to **Turn on RX amplifiers always**.

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Test_Specan.png|alt=PandwaRF Test Spectrum Analyzer]]
  
_==> If success, continue to next test_

# Ok, enough for now, maybe we can agree that your PandwaRF is working, no?
Please email us if:
* your PandwaRF is still not functional, or
* you feel there is still another check we can do

Thanks

