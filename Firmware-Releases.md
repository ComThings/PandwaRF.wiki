Note: It may happen that we ship new PandwaRF with more recent FW versions than what is already deployed in the field.
In the Android app, if you notice you have a "**Current** [Nordic/CC1111] FW Version" higher than "**Last** [Nordic/CC1111] FW Version", don't panic, there is no issue and no need to downgrade manually your PandwaRF. If needed your PandwaRF will be automatically upgraded during next FW OTA campaign.

# Nordic
[Nordic BLE FW can be downloaded here](https://github.com/ComThings/PandwaRF/tree/master/SW/releases/Nordic).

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

***

# CC1111
## 1.0.20 - 12 Dec 2017 - New PandwaRF shipping version, deployed over OTA   
* Brute Force: add support for long symbols
* memory cleaning: remove unused functions: 2KB flash spared
* RF power: set amplifiers and antenna power with the same messsage

## 1.0.19 - 29 Nov 2017 - New PandwaRF shipping version, deployed over OTA   
* Brute Force: remove freq/drate/mod from BF messages
* Fix power settings based on modulation format
* Jamming: add stop frequency to jam a frequency range

## 1.0.18 - 10 Oct 2017 - New PandwaRF shipping version, deployed over OTA   
* Brute Force: send a BF status update at each attempt if connected in USB
* Data Rate Measurement: send meas report only if data detected
* Data Rate Measurement: pass in DRM start message the number of occurence needed for a duration to be elected as the winner
* add message to get the amplifier mode (RF amp external to CC1111)
* remove duplicate USB init when deprecated CMD_USB_ENABLE msg is received

## 1.0.17 - 10 Oct 2017 - New PandwaRF shipping version, deployed over OTA   
* fix missing USB init if USB unplugged when booting

## 1.0.16 - 29 Sept 2017 - New PandwaRF shipping version, deployed over OTA   
* brute force: always activate TX power amplifier
* RF jamming: always activate TX power amplifier

## 1.0.15 - 22 Sept 2017 - New PandwaRF shipping version, deployed over OTA   
* set AGC before entering RX mode

## 1.0.14 - 15 Sept 2017 - New PandwaRF shipping version, not deployed over OTA   
* add settings to automatically enable TX/RX power amplifiers

## 1.0.13 - 14 Sept 2017 - New PandwaRF shipping version, not deployed over OTA  
* Sleep mode: disable TX/RX amplifiers and force RF switches into shutdown mode on sleep

## 1.0.12 - 31 August 2017 - New PandwaRF shipping version, **deployed over OTA**    
* USB fixes

## 1.0.11 - 29 June 2017 - New PandwaRF shipping version, not deployed over OTA    
* Brute Force: change start/stop/status variable from 16 to 32 bits
* Rogue specific code
* Marauder specific code

## 1.0.10 - 19 June 2017 - New PandwaRF shipping version, not deployed over OTA    
* update freq/mode/datarate common data structure
* update TESTx registers to improve low data rate sensitivity
* fix wrong freq and mode endianness format of RF_SEND_CONFIG and PARSE_EXEC_BUTTON msg
* Rogue specific code
* Marauder specific code

## 1.0.9 - 16 May 2017 - New PandwaRF shipping version, not deployed over OTA    
* Minor changes

## 1.0.8 - 12 May 2017    
* update I2S bootloader presence flag to match CCTL
* fix wrong return value in CMD_RFMODE ack frame
* add helper function for RX config (SYNC/PKT/DW/FEC/CRC)
* Rogue specific code

## 1.0.7 - 6 Apr 2017    
* Brute Force: replace Sync/Tail words local copy by direct copy to byte table
* Brute Force: fix wrong TX data sent when delay between frame > 0
* minor bit macro replacement for RX/TX/Idle mode entering

## 1.0.6 - 31 Mar 2017 
* Brute Force: re-arrange Brute Force structure field order
* fix minor warnings and add comments
* Brute Force: add security checks on code length size
* Brute Force: add Brute Force structure init
* Brute force: code simplification & refactor
* Brute Force: avoid sending twice BRUTE_FORCE_STATUS_UPDATE message + remove un-needed status global variable
* Brute Force: copy full sync and tail words instead of storing pointers
* Brute Force: reduce flash memory usage by replacing memcpy

## 1.0.5 - 29 Mar 2017 
* remove unused code to reduce flash usage
* fix wrong computation of number of BF updates per seconds
* Brute Force: apply Function mask and value to the data to be sent
* handle Brute Force Function Setup message
* Brute force: add support for Little-Endian/Big-Endian transmission
* Brute force: add frame repetition support for SC and SCT patterns
* minor refactor of modulation constants

## 1.0.4 - 10 Feb 2017 
* fixes for Brute Force tail word support
* use optimized RAM version for macro to generate 16/32 bits value from little endian
* use common data structure for freq/mod/datarate
* add Brute Force setup and start Variable/Fixed support
* fix synchro word sent only for first code word
* Brute force: add ternary and quaternary encoding
* fix wrong bit rate computed - Do not divide by 2

## 1.0.3 - 22 Nov 2016
* Initial release
