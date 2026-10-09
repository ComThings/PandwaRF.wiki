Note: It may happen that we ship new PandwaRF with more recent FW versions than what is already deployed in the field.
In the Android app, if you notice you have a "**Current** Nordic FW Version" higher than "**Last** Nordic FW Version", don't panic, there is no issue and no need to downgrade manually your PandwaRF. If needed your PandwaRF will be automatically upgraded during next FW OTA campaign.

# Nordic FW releases
[Nordic BLE FW can be downloaded here](https://github.com/ComThings/PandwaRF/tree/master/SW/releases/Nordic).

**Note:** 
Nordic release 0.10.0 is the last release with public binaries available for manual download. Starting from 0.10.1, all Nordic FW update will be made only using the Android Application. Note that FW update using Android App was already the regular way of updating your PandwaRF, but because of Nordic FW update issue, we added the [manual Nordic BLE FW update method](https://github.com/ComThings/PandwaRF/wiki/Support-Recovery-Mode). This issue is now fixed. 

If you still can't update Nordic BLE FW, please pay attention to bonding warning messages displayed when updating.
Please also have a look at [Nordic FW update issue](https://github.com/ComThings/PandwaRF/wiki/Android-Fragment-FW-Update#nordic-fw-update-issue), it may solve a FW update issue.
Please fill a defect or send us a log if anything fails.

## 0.23.0 - 3b6880fd6a08 - 6 October 2026
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Fixed the commit ID length
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fixed the commit ID length


## 0.22.0 - d8bdde87e7 - 16 September 2026
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Fixed CC1111 sometimes staying on instead of shutting down
* Fixed CC1111 sometimes failing to respond
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fixed asynchronous RX pulse measurement overflow
* Fixed CC1111 sometimes staying on instead of shutting down
* Fixed CC1111 sometimes failing to respond


## 0.21.1 - 7fb7e0778 - 11 May 2026
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Fixed missing data during asynchronous RX mode
* Fixed RX data from the same capture being split
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fixed missing data during asynchronous RX mode


## 0.20.0 - 3fab819b8 - 27 January 2026
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Fixed an issue where the device could reboot when starting RX capture
* Improved stability and reliability through enhanced memory handling
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fixed an issue where the device could reboot when starting RX capture
* Improved stability and reliability through enhanced memory handling


## 0.19.0 - 8cb052ea7 - 24 September 2025
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Fixed DFU failure
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fixed DFU failure


## 0.18.0 - 3977e948b - 19 September 2025
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Fixed CC1111 FW version reporting
### PandwaRF Marauder Basic (HW: E4,F,F2)
* Fixed CC1111 FW version reporting
* Fixed sector download failure with RX compression
* Fixed status and sector info read failure
* Fixed RX empty saved sectors
### PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fixed CC1111 FW version reporting
* Fixed sector download failure with RX compression
* Fixed status and sector info read failure
* Fixed RX empty saved sectors
* Support dual-frequency capture in Auto sampling rate mode


## 0.17.2 - dbffb598e - 26 August 2025
### PandwaRF Marauder Basic, PandwaRF Marauder Standard (HW: E4, F, F2, 4A)
* Fixed bug where data was not captured when two frequencies were configured
### PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fixed issue where the blue LED remained ON when stealth mode was activated
* Fixed bug where data was not captured when two frequencies were configured


## 0.17.1 - a8af1ed6d - 09 July 2025
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Improve battery level accuracy
* Fix setting custom battery capacity
* Add new feature factory reset
* Bug fix Auto Power Off
* Bug fix device reboot during transmission
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Improve battery level accuracy
* Fix setting custom battery capacity
* Add new feature factory reset
* Bug fix Auto Power Off


## 0.17.0 - 3558c7061 - 24 June 2025
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Improve battery level accuracy
* Fix setting custom battery capacity
* Add new feature factory reset
* Bug fix Auto Power Off
* Bug fix device reboot during transmission
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Improve battery level accuracy
* Fix setting custom battery capacity
* Add new feature factory reset
* Bug fix Auto Power Off


## 0.16.2 - 88d76e020 - 10 March 2025
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Fix LED bugs
* Fix battery level percentage
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fix LED bugs
* Fix battery level percentage


## 0.16.1 - e20b4adb2 - 03 March 2025
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Fix orange LED turning off when charging is complete
* Add a new feature to notify the application about battery charging status
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fix orange LED turning off when charging is complete
* Add a new feature to notify the application about battery charging status


## 0.16.0 - a1aefd6b5 - 07 January 2025
### PandwaRF Big, PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Fix battery percentage level
* Fix loss of bonding keys after updates
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Fix battery percentage level
* Fix loss of bonding keys after updates


## 0.15.0 - 3bced7189 - 04 July 2024
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: 4A)
* Support for a new feature limit the number of sectors per capture


## 0.14.0 - b53e61c18 - 19 June 2024
### PandwaRF Big (HW: D, DE, E, E4, F, F2, 4A)
* Support to request current RF status
### PandwaRF Marauder Basic, PandwaRF Marauder Standard (HW: E4, F, F2, 4A)
* Improvement in the storage of data captured in the sectors
* Support to request current RF status
* Improvements for asynchronous capture
### PandwaRF Marauder Ultimate (HW: E4, F, F2, 4A)
* Improvement in the storage of data captured in the sectors
* Support to request current RF status
* Improvements for asynchronous capture
* Fix blue LED blinking when stealth mode is activated
### PandwaRF Rogue Pro (HW: D, DE, E, E4, F, F2, 4A)
* Extend the size of data that can be associated with a button
* Support to request current RF status
* Improvements for asynchronous capture


## 0.13.16 - 00b105d31 - 27 February 2024
### PandwaRF Big (HW: D,DE,E,E4,F,F2)
* Disable buttons when connected via Bluetooth
* Fix advertising whitelist bypass that remains infinite when activated
* Restart advertising to fast upon button press
* Fix a bug in the transmission of data assigned to a button
### PandwaRF Marauder Basic, PandwaRF Marauder Standard (HW: E4,F,F2)
* Disable buttons when connected via Bluetooth
* Fix advertising whitelist bypass that remains infinite when activated
* Fix crash when all sectors are full
* Restart advertising to fast upon button press
* Fix incomplete transmission when transmitting asynchronous captured sectors
* Fix bug on polarity of asynchronous capture pulses
### PandwaRF Marauder Ultimate (HW: E4,F,F2)
* Disable buttons when connected via Bluetooth
* Fix advertising whitelist bypass that remains infinite when activated
* Fix crash when all sectors are full
* Restart advertising to fast upon button press
* Add RSSI RX threshold feature for Ultimate
* Fix incomplete transmission when transmitting asynchronous captured sectors
* Fix bug on polarity of asynchronous capture pulses
### PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* Disable buttons when connected via Bluetooth
* Fix advertising whitelist bypass that remains infinite when activated
* Restart advertising to fast upon button press
* Fix a bug in the transmission of data assigned to a button
* Fix bug on polarity of asynchronous capture pulses


## 0.13.15 - 4a4cd6f48 - 17 January 2024
### PandwaRF Big, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* Fix blue LED remains on after disconnection
### PandwaRF Marauder Basic, PandwaRF Marauder Standard (HW: E4,F,F2)
* Fix blue LED remains on after disconnection
* Fix the number of sectors available
* Fix failure of asynchronous ongoing RX capture when dongle is restarted
* Fix transmission sector failure for asynchronous data
### PandwaRF Marauder Ultimate (HW: E4,F,F2)
* Fix blue LED remains on after disconnection
* Fix the number of sectors available
* Fix failure of asynchronous ongoing RX capture when dongle is restarted
* Fix transmission sector failure for asynchronous data
* Increase the number of capture sectors to 2016 for Ultimate


## 0.13.14 - f692298da - 21 November 2023
### PandwaRF Big (HW: D,DE,E,E4,F,F2)
* Fix LED issues
* Fix data loss when entering rfcat
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* Fix LED issues
* Fix data loss when entering rfcat
* Fix data loss when USB is plugged in


## 0.13.13 - 0b5f51ea6 - 04 September 2023
### PandwaRF Big, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* RSSI Threshold: Add a new rfcat msg to set the freqfinder and RX threshold
* Fix CC1111 non-response when USB is plugged in
* Add configurable USB wakeup policy
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: F,F2)
* Add configurable USB wakeup policy


## 0.13.12 - b5e64488d - 25 August 2023
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* Fix device disconnection when no battery present


## 0.13.11 - 4992b320b - 23 August 2023
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* SW4: toggle red/blue LED when long press button
* fix Nordic restart when shutdown & Events not detected when USB is plugged


## 0.13.10 - 3c9e3f6c3 - 08 August 2023
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: 4A)
* Async: pulseWidths buffers now allocated from the heap
* Fix wrong storage of async pulses buffer in SPI memory sector
### PandwaRF Rogue Pro (HW: 4A)
* Async: If buffers full, restart capture only when new RF packet detected
* Async: If GPIOTE Async event missed, switch buffer to not affect new data polarity
* Use 4x120 dynamic async buffers instead of 2x240
* Async: Optimizing timeslot management during asynchronous capture
* Async: Configure timeslot to not be declined by the softDevice
* Optimize BLE params configurations modes 2/3/4 for transferring large amounts of data
* Async: pulseWidths buffers now allocated from the heap
* Async: split long pulse buffer into smaller RfCat msg
* Defer timeslot request outside interrupt context
* enable Optimize for Time for Rogue Async V4 Fab/Prod targets
* Fix the polarity of the first pulse for the current buffer in async mode
* Async: Only assert CTS if buffer overflow and Synch mode
* Configure asynchronous RX event to not miss IRQ (except pulse width less than 10us)


## 0.13.9 - 0e21e27be - 10 July 2023
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* BUS config: add BLE param config update
* Update GPIOTE driver


## 0.13.8 - bc2123896 - 14 April 2023
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* Fix Loss of data for CC1111 at Nordic startup


## 0.13.7 - 47a1f8941 - 08 February 2023
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: D,DE,E,E4,F,F2)
* disable Stealth mode on short press
* Async RX: fix pulses discarded if pulse width measurement timer times out
### PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* Buttons: allow button erase
* Async RX: Send data to BLE only if there are pulses
* Async RX: fix pulses discarded if pulse width measurement timer times out


## 0.13.6 - 5e176bf8e-dirty - 11 January 2023
### PandwaRF Big (HW: F2)
* !!!Do not release!!!
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* !!!Do not release!!!


## 0.13.5 - d6fa0fbfb - 29 November 2022
### PandwaRF Big (HW: D,DE,E,E4,F,F2)
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: D,DE,E,E4,F,F2)
* fix button numbering mismatch between schematics & buttons board
### PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* add poss to lock SW buttons
* enable buttons short push to send SPI data from sector 2,3,4,5
* fix button numbering mismatch between schematics & buttons board


## 0.13.4 - d4b16e573 - 21 October 2022
### PandwaRF Marauder Basic, PandwaRF Marauder Ultimate (HW: D,DE,E,E4,F,F2)
* Stealth mode: re-enable BLE adv when button pushed even if already on
* remove delay computation after Auto TX
* Async TX: fix last pulse of page missing when pulse durations doesn't complete a full XMIT byte
* Async: fix data length (sizeof) not fitting on 1 byte
* Async: fixes for Async data in SPI memory
* Async: TX Async data using pulse to byte conversion
* add Async TX flag in CMD_NIC_SETUP_ASYNC_MODE
* Async TX: fast toggle of green LED when receiving Async pulses
### PandwaRF Marauder Standard (HW: 4A)
* Async TX: fix last pulse of page missing when pulse durations doesn't complete a full XMIT byte
* Stealth mode: re-enable BLE adv when button pushed even if already on
* remove delay computation after Auto TX
* Async: fix data length (sizeof) not fitting on 1 byte
* Async: fixes for Async data in SPI memory
* Async: TX Async data using pulse to byte conversion
* add Async TX flag in CMD_NIC_SETUP_ASYNC_MODE
* Async TX: fast toggle of green LED when receiving Async pulses
### PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* Async: fixes
* add Async TX flag in CMD_NIC_SETUP_ASYNC_MODE
* Async TX: fast toggle of green LED when receiving Async pulses


## 0.13.3 - 9b4919d30 - 30 September 2022
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: D,DE,E,E4,F,F2)
* SPI: dynamically get max/mask info about sectors based on HW Rev and not statically
* do not transmit sector 0 when pushing button SW4
* SPI: fix wrong address for SPI Security Registers for Rev. E4/F/F2 Adesto AT25SF321
* Various SPI fixes
* Async V4: power on CC1111 before sending SYS_CMD_USB_ENABLE
* Async: do not send RLE & Infinite mode messages in Async mode
### PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2)
* Async: fix wrong check of async flag ongoing when testing for buffer overflow
* SPI: fix wrong address for SPI Security Registers for Rev. E4/F/F2 Adesto AT25SF321
* Various SPI fixes

## 0.12.8 - 19112832c - 27 July 2021 - New shipping version, deployed over OTA
### Marauder
* Bug Fix: Ensure that the CC1111 is not shutdown after sector TX when bluetooth is still connected
* Bug Fix: Remove sending redundant commands for Marauder   

## 0.12.7 - e871f8251 - 8 July 2021 - New shipping version, deployed over OTA
### Marauder
* Bug Fix: Ensure numPages is initialised to the proper value at the start of each capture     

## 0.12.6 - 2fc9aa5ae - 17 June 2021 - New shipping version, deployed over OTA
### Rogue
* Increase the duration of Advertising Fast to ensure better connectivity during short periods          
* Fix of UART HW flow control after FW update                                                           
* Store/Load the USB settings in memory after power off/reset                                                         

### Marauder
* Update message version to V6 for MarauderReadStatusInfo                                                         
* Increase the duration of Advertising Fast to ensure better connectivity during short periods                    
* Fix of UART HW flow control after FW update                                                                                                                                                                                           

### PandwaRF
* Increase the duration of Advertising Fast to ensure better connectivity during short periods          
* Fix of UART HW flow control after FW update                                                           
* Store/Load the USB settings in memory after power off/reset      

## 0.12.5 - 6ebc81a25 - 20 May 2021 - New shipping version
### Rogue
* Advertising name not updated to default when reset using android app (Reset using empty name)         
* Advertising name reset to default mapped to PB 4 on RogueGov variant. Removed from PB 3               
* Bug Fix: Erasing default configuration before performing the initial configuration                    
* Bug fix: Using correct parameters to configure button long press in default mode                      

### Marauder
* Advertising name not updated to default when reset using android app (Reset using empty name)                                                       
* Bug Fix: Erasing default configuration before performing the initial configuration                                                                  
* Bug fix: Using correct parameters to configure button long press in default mode                                                                    
* Proper handling of numPagesIn variable                                                                                                              
* Add new field 'Number of pages in sector' in android message for each sector info                                                                   
* Handle last sector page number correctly to prevent overwrite of data                                                                               
* Prevent unnecessary sector allocation, overwrite to store last page of previous capture, inc number of captures only when valid sector found        
* Decrement number of captures each time a sector is erased else the number of captures increases beyond valid value                                  
* Fix bug with Marauder Read Status Info                                                                                                              
* Reconfiguring button 4 for Exit Stealth. Removing any other functionality with button 4                                                             

## 0.12.4 - 641fb7f15 - 24 Sept 2020 - New shipping version, deployed over OTA
### Rogue
* fix autonomous Brute Force not restarting after reset

### Marauder
* Allow BLE advertizing disable only for Marauder Ultimate 

## 0.12.3 - cf13c5421 - 15 Sept 2020 - New shipping version, deployed over OTA
* FW update issue fix: correct Nordic image safety-check

## 0.12.2 - cf13c5421 - 7 Sept 2020 - New shipping version, deployed over OTA
### Marauder
* TX: adjust inter-frame delay with duration of RLE compressed frame when it will be un-compressed by CC111
* reduce packet data size from 250 to 240 bytes
* SWA: add a delay before CMD_NIC_ENCODING_MODE to allow CC1111 process previous CMD_RF_SET_RXFILTERBW
* SPI memory: do not save more than 250 bytes from NIC recv message
* reduce default RF frame capture length from 250 to 240 to comply with max RfCat frame
* fix delay too short after CC1111 reset for CC1111 to be ready: wait 100ms instead of 10ms
* update ble_gollum_autonomous_rx_s to version 4 (addition of scanType)
* TX: fix delay between each UART transmission using incorrect datarate
* send RfCat RX Filter BW message after after CMD_RF_SEND_CONFIG

### PandwaRF
* fix Undefined behavior in byteArrayToHexString() due to p_output used as parameter and destination in sprintf()

## 0.12.1 - 8ba9e1e25 - 26 Aug 2020 - New shipping version, deployed over OTA
### Marauder
* Set channel filter BW on Start Capture
* Add MARAUDER_CMD_SET_FREQ_FINDER_SCAN_MODE command to receive FreqFinder scan type parameter from Android
* Configure FreqFinder before RX
* Ignore enable and disable USB functions on Marauder builds (GOLLUM_USE_USB not defined on CC1111)
* Update payload for CMD_FREQFINDER_SET_FREQS to send scan type byte
* Create version TAG 3 with new byte indicating the scan type for FreqFinder before RX

### PandwaRF
* SPI memory: fix security register address mask

## 0.12.0 - a2cc5fe65 - 18 Aug 2020 - New shipping version, deployed over OTA
### Rogue
* Add support for DeBruijn byte encoding

### PandwaRF
* Fuel Gauge: adapt fuel gauge to support Rev F2 boards (500mAh battery) 
* Fix sleep_mode_enter() function [Power OFF by App and Timer OK] 
* fix RF amplifiers mode not saved into SPI memory
* SPI memory: fix wrong address used depending on memory IC used

## 0.11.12 - 7e96e16da - 29 Nov 2019 - New shipping version, deployed over OTA
### Rogue
* SPI: fix wrong address mask used for security registers  
* increase UART RX buffer size to 4096, RAM usage: 21344 (debug), 20092 (release)
* disconnect BATT_STAT after detection of no battery present

### Marauder
* set default deviation to 41016 at init
* when erasing memory, write the Free sector bitmap Length according to FW flavor
* Mem: fix inverted logic in sector bitmap set status function
* update sector bitmap when sector is used/cleared        
* handle new message MARAUDER_CMD_READ_SECTOR_BITMAP to read all sectors status in a bitmap
* Mem: add API to read sector bitmap from security registers
* Mem: add API to R/W/Clear sector bitmap area in Security registers
* SPI: add 8/16/32/64 bits functions to update Security registers
* optim: remove un-needed write of numCapture to SPI memory
* Save NIC_RECV frames even if received outside a 1s capture slot
* save data even if received outside 1s timer
* fix RfCat SYSTEM/SYSTEM_GOLLUM frame not sent on BLE link if RX is ongoing
* fix: on connect, do not reset CC1111 if autonomous is ongoing (BF/TX/RX)
* use stop all message to fix RX capture not stopping
* SPI: fix wrong address mask used for security registers  
* increase UART RX buffer size to 4096, RAM usage: 21344 (debug), 20092 (release)
* disconnect BATT_STAT after detection of no battery present

### PandwaRF
* SPI: fix wrong address mask used for security registers  
* increase UART RX buffer size to 4096, RAM usage: 21344 (debug), 20092 (release)
* disconnect BATT_STAT after detection of no battery present

## 0.11.11 - 80feb12ab - 29 Oct 2019 - New shipping version, deployed over OTA
### Rogue
* BLE connection: increase BLE throughput

### Marauder
* BLE connection: increase BLE throughput
* use empty sector finder to find next sector
* use structure tag versions when filling read_result
* add version tag to status info & sector info/data
* Send 1 MarauderMemoryCleared notification every 2x Block erase
* enable TX/RX RLE encoding for all data frames
* do not save RX data in SPI if 1s timer has elapsed
* start 1s timer on NIC_RECV_CAPTURE_STARTED and request remaining data on timeout

### All variants
* create new CMD_RF_STOP_ALL to stop all RF by entering directly in MAC state IDLE
* update TX API to send RLE encoded data to CC1111
* UART: allow sending RF frames with null payload

## 0.11.10 - b16ce1e1a - 7 Oct 2019 - New shipping version, deployed over OTA
* Rogue: create a new command message to setup the RX infinite mode
* Marauder: do not save RX captured data into SPI if data is all-0

## 0.11.9 - 2560baa19 - 30 Sept 2019 - New shipping version
* Bug fixes

## 0.11.8 - e2bb1497b - 18 Sept 2019 - New shipping version, deployed over OTA
* Rogue: SW3 button push: reset auto power off timer, alt. adv. name, auto status when clearing bonding info
* Rogue: Memory: fix possible buffer overflow when writing Alt. Adv. name to SPI memory
* Marauder: Put Blue LED back in the correct state after memory erase

## 0.11.7 - 0ec8db372 - 13 Sept 2019 - New shipping version, deployed over OTA
* Rogue: Auto RX: do not send CMD_RF_SET_RXFILTERBW when starting Auto RX mode
* Rogue: removes useless specan stop cmd when rx autonomous stopped
* Rogue: TX infinite: make function independant of DeBruijn sequence length
* increase heap size from 2048 to 4096 bytes (Total RAM used: 17608)
* UART: Send data, but do not reset if failure to transmit data
* UART: force reset if failed to send RfCat control message
* UART: Do not transmit if UART TX FIFO cannot contain data
* UART: increase UART FIFOs to 4096 (TX) and 1024 (RX)
* Timers: fix NRF_ERROR_NO_MEM when starting timer by allowing up to 2 more timers than expected
* save CC1111 RF power amplifiers to SPI memory when receiving CMD_RF_SET_TXRX_POWER_AMP_MODE
* memory: add functions to R/W CC1111 RF power amplifiers to SPI memory

## 0.11.6 - 375fde018 - 01 August 2019 - New shipping version, deployed over OTA
* RLE encoding: create function to set RX RLE mode
* Auto RX: Disable RLE Decoding when starting autonomous RX
* Auto RX: RLE Decoding: allow RLE encoded RfCat frames to be saved to SPI memory
* fix position of DATA_SIZE field in CMD_RF_SEND_CONFIG message
* Auto RX/TX: factorize AutoCapture structure init
* RX/TX autonomous: align autonomous structure on 32-bits to save memory
* DFU: Fix DFU update error when bonded
* UART: Fix possible deadloop caused by index on 8 bits while length on 16 bits

## 0.11.5 - e5a54d42f - 10 May 2019 - New shipping version, deployed over OTA
* fix: centralize and export all extern variables into corresponding module headers
* fix CC1111 FW version string overflow
* centralize non-static timers into ble_gollum_bsp module and header
* fix un-initialized frame length variable when processing response frame
* DIS: fix possible memcpy overflow if FW revision string is longer than allocated buffer
* Auto power off: disable auto power off timer if value is outside range [3..1440] mn
* Bus Config: add auto power off timer value in Bus config read
* change LED interval to 1s when advertising slow
* do not clear POST verdict when BUS config cmd RUN_SELF_TEST (0x02) is sent
* DIS: not send CMD_GET_FW_VERSION after CMD_GET_SERIAL_NUMBER response
* Rev.F: use LTC2941 accumulated charge at power-on
* avoid false battery 0% indication: do not set battery level to reserved value in SPI memory
* LTC2941: check if I2C is enabled before reading/writing LTC2941 registers
* Battery: shut down LTC2941 analog section before writing accumulated charge registers when battery is full
* Auto power off: only read timer value from SPI memory once at startup

## 0.11.4 - 0a6cad8 - 04 Mar 2019 - New shipping version, deployed over OTA
* fix APP_RF RfCat messages wrongly intercepted by ble_gollum_rf_process()
* DeBruijn: fix sequence not transmitted due to infinite mode entered immediatly after last NIC_XMIT message
* DeBruijn: fix datarate not set when computing delay between UART data frames

## 0.11.3 - 484b10f - 25 Feb 2019 - New shipping version, deployed over OTA
* Add support for BLE buffer enqueuing when no TX application buffer is available  
* Only recover by reset when not booting to avoid booting dead loop
* SPI Memory: Sector copy improvement
* BLE TX: Do not send data over BLE while disconnected
* RX: Do not crash when BLE enqueue buffer is full
* RX: fix wrong size check of BLE enqueue application buffer

## 0.11.2 - 3e9a86c - 19 Dec 2018 - New PandwaRF shipping version, deployed over OTA
* fix High Power consumption when power off with SW3 due to CC1111 already asleep
* fix High Power consumption: shutdown CC1111, then Nordic once CMD_PM_CC1111_WILL_SLEEP has arrived
* fix hardfault on USB unplug: increase size of queues holding timer operations
* Add support for timed Auto Power Off
* fix double declarations issues of variable m_battery_timer_id
* DeBruijn: fix infinite mode not exited after De Bruijn, preventing other RF data to be transmitted

## 0.11.1 - 0da37a1 - 31 Oct 2018 - New PandwaRF shipping version, deployed over OTA
* fix array overflow when converting byte array to hex string
* do not clear Fuel gauge accumulated charge register when Alert raised by LTC2941

## 0.11.0 - d928631 - 17 Oct 2018
* fix UART message not sent completely to CC1111      
* add pass-through for messages NIC_RECV_RLE and NIC_ENCODING_MODE   
* DeBruijn: remove RF parameters from DeBruin start message
* DeBruijn: add deviation parameter to DeBruijn start message
* add deviation parameter to ble_gollum_rfcat_trx_setup()
* DeBruijn: add delay between each UART TX data frame to CC1111  
* DeBruijn: enter CC1111 Infinite mode before DeBruijn Brute Force
* DeBruijn: Turn on/off TX amplifiers before/after the transmission   
* DeBruijn: Exit UART No-Ack mode on init
* DeBruijn: Add a delay to not saturate nRF UART when CC1111 is busy sending RF data and give time to CC1111 to output data to RF
* DeBruijn: save datarate before DeBruijn Brute Force
* DeBruijn: send num bits transmitted in DB BF status message
* DeBruijn: add UART No Ack mode where data received shall be discarded to not saturate the UART FIFO
* DeBruijn: delay DB process once setup Ack has been received
* DeBruijn: Send the status over BLE to Smartphone to inform it about progress
* DeBruijn: fix array out of bound in initialization

## 0.10.4 - bf5e2e3 - 03 Sept 2018 - New PandwaRF shipping version, deployed over OTA
* do not awake or asleep CC1111 on USB enable or disable command from Nordic
* dequeue all Rfcat data on disconnect
* reset packet counter when packet reassembly failed
* set CC1111 FW version to UnknownVersion during FW update or if update fails
* free RfCat msg buffer if error in packet segmentation numbering
* CC1111 FW update: free RfCat msg if CCTL timeout
* blink green LED when a CC1111 FW update page is received
* save RX/TX amp status in SPI memory for the link to button
* fix cmd size endianness on 16 bits
* FW preparation for Rogue/Marauder and Meddler: FreqFinder/Reactive Jamming/Autonomous BF/DeBruijn

## 0.10.3 - 46a8b34 - 07 June 2018 - New PandwaRF shipping version, deployed over OTA
* enable UART when USB is plugged
* fix CMD_PARSE_EXEC_BUTTON command for replay
* change names of sleep command and awake information
* disable UART after command from CC1111 when it will sleep
* Only put a UART event handler in the scheduler queue if there is not already one present
* remove system off when advertising timeout occurs (fast to slow)
* add advertising fast for 30s before slow advertising
* save battery accumulated charge in flash memory to keep the value after a reset
* fix LED bug on the first long press of SW2 and SW3 buttons
* fix false short press detection during a long press on a button
* modify buttons behavior, no whitelist off neither clear bonding data in connection mode
* fix UART transmission to CC1111 on short button press to avoid high current consumption

## 0.10.2 - 08a2404 - 26 Apr 2018 - New PandwaRF shipping version, deployed over OTA
* disable UART when USB is unplugged
* fix battery level bug at 100% on USB unplug by increasing delay to check USB_PRES
* disable UART on BLE_GAP_EVT_DISCONNECTED event
* reset CC1111 during BSP init
* fix BT_CC_RESET_CC1111 initialization when debugger is allowed
* fix enable and disable functions for I2C
* fix green LED initialization as output
* fix slow advertising interval to 1 second
* add leds test at startup

## 0.10.1 - c554c4e - 21 Feb 2018 - New PandwaRF shipping version, deployed over OTA
* Self test: add USB power status
* BUS config: add command to force Nordic SW sleep mode
* BUS config: add command to force Nordic SW reset
* add support for HW rev E4
* disconnect BATT_STAT if battery capacity is set to 0 in BUS Config
* add memory functions for handling battery capacity
* add SPI memory R/W/Update functions for security registers
* add battery capacity write in BUS config
* pass full data (4 bytes) to BUS config write handler
* add Adesto 32 Mbit AT25SF321 in supported SPI memory for Rev.E batch 4
* keep LTC2941 fuel gauge always on except in sleep mode
* disconnect input GPIOs that shall not awaken the chip from sleep mode

## 0.10.0 - cccd1c5/d4f1034 - 17 Jan 2018 - New PandwaRF shipping version, deployed over OTA
* set whitelist flags in BUS config status bitmap
* add led blinking fast when clearing bond or enabling whitelist bypass mode
* allow 2s press on SW3 to delete bonds and restart advertizing without whitelist
* change LED advertising duration for whitelist/slow
* **enable advertising whitelist**
* add BUS command to set HW revision

## 0.9.21 - 12 Dec 2017 - New PandwaRF shipping version, deployed over OTA
* Brute Force: add support for long symbols
* allow RF Power amps get message to go through BLE
* remove un-needed LED set clearing on BLE disconnect

## 0.9.20 - 26 Oct 2017 - New PandwaRF shipping version, deployed over OTA
* do not rise immediate USB enable GPIO to CC1111 when USB is enabled in BUS config (BLE has priority over USB)
* enable CC1111 USB at boot if USB power source detected
* remove duplicate CC1111 GPIO wakeup
* add param in USB disable function to not generate rising edge on BT_CC_GPIO_ENABLE_USB
* fix wrong advertizing name used, model name instead of adv. device name

## 0.9.19 - 17 Oct 2017 - New PandwaRF shipping version, not deployed over OTA
* fix self test value not cleared before set, causing wrong USB enable status
* fix wrong returned length in SPI read function of alt device name
* Rogue fixes

## 0.9.18 - 29 Sept 2017 - New PandwaRF shipping version, not deployed over OTA
* remove spurious BLE_GATTS_EVT_WRITE trace
* handle device name write event and update memory in scheduler context
* Rogue fixes

## 0.9.17 - 22 Sept 2017 - New PandwaRF shipping version, deployed over OTA
* do not reset chip upon failure to put an UART byte in scheduler
* enqueue RfCat packet when there is no TX application buffer and dequeue upon BLE_EVT_TX_COMPLETE event

## 0.9.16 - 14 Sept 2017 - New PandwaRF shipping version, not deployed over OTA
* when USB plugged-in, shut down CC1111 only if no RF activity is ongoing
* do not power down fuel gauge
* do not shut down CC1111 if boot is ongoing
* use UART PM sleep message to shut down CC1111 on USB unplug or BLE disconnect
* remove CC_BT_GPIO_BL_RUNNING from pin calling the GPIOTE event handler
* change BT_CC_RESET_CC1111 GPIO pin to no pull

## 0.9.15 - 4 August 2017 - New PandwaRF shipping version, not deployed over OTA
* make NVM write while SD is disabled

## 0.9.14 - 29 June 2017 - New PandwaRF shipping version, not deployed over OTA
* avoid making SPI self tests that will fail or block due to previous SPI error
* remove duplicate CCTL FSM init when connected event received
* Marauder specific code

## 0.9.13 - 16 May 2017 - New PandwaRF shipping version, not deployed over OTA
* Watchdog enabled
* fix wrong BUS config read value
* add support for Rev. DE & E
* Read the UART RXD HW register only if the RX FIFO is not full
* do not try to transmit UART data if TX FIFO is full
* Marauder specific code

## 0.9.12 - 29 Mar 2017
* add Brute Force Setup Function Mask/Value message to supported message list

## 0.9.11 - 13 Mar 2017
* change battery capacity and Q_LSB based on HW revision
* fix wrong max size for CC1111 FW version string
* use HW revision from SPI memory for DIS service
* regroup DIS data into single structure
* update HW revision from rev. D to rev. DE
* store HW revision in SPI memory if not already present
* add SPI memory commands for Security Registers
* update memory address macro to fit 16 Mbytes SPI memory
* fix R/W rolling code data in SPI memory

## 0.9.10 - 13 Feb 2017   
* report battery level immediatly after notification enabled

## 0.9.9 - 10 Feb 2017
* add support for Brute Force Setup/Start SyncCodeTail message

## 0.9.8 - 17 Jan 2017
* increase UART TX buffer size to 1024 bytes
* increase max number of events in the scheduler queue (20 to 40)

## 0.9.7 - 15 Nov 2016
* Initial release
