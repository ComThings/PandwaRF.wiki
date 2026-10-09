Note: It may happen that we ship new PandwaRF with more recent FW versions than what is already deployed in the field.
In the Android app, if you notice you have a "**Current** CC1111 FW Version" higher than "**Last** CC1111 FW Version", don't panic, there is no issue and no need to downgrade manually your PandwaRF. If needed your PandwaRF will be automatically upgraded during next FW OTA campaign.

# CC1111 FW releases

## 1.11.0 - a9510274c52c - 6 October 2026
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Fixed bugs where some RF data was not handled in TX mode
* Fixed the commit ID length


## 1.10.0 - 1edd035a79 - 16 September 2026
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Fixed undesired asynchronous pulse received when starting RX activity
* Fixed lost messages when leaving low power mode


## 1.9.0 - 8dbf3fab7 - 27 April 2026
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Improved RX capture reliability across different RF parameters
* Improved RX capture reliability for long ranges


## 1.8.0 - a3972cf46 - 08 October 2025
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Improved RX capture performance at high data rates


## 1.7.0 - d69077bb5 - 17 September 2025
### PandwaRF Big, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Fixed missing RF activity at 348 MHz
* Other bug fixes and improvements
### PandwaRF Marauder Basic (HW: D,DE,E,E4)
* Fixed missing RF activity at 348 MHz
* Fixed dual-frequency RX data capture issue
### PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: F,F2,4A)
* Fixed missing RF activity at 348 MHz
* Fixed dual-frequency RX data capture issue
* Added support for dual-frequency capture in Auto sampling rate mode


## 1.6.4 - 7a51d5443 - 26 August 2025
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: F,F2,4A)
* Fixed bug where data was not captured when two frequencies were configured


## 1.6.3 - 10972afe4 - 09 July 2025
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Bug fix communication loss during transmission
* Bug fix for missing transmitted TX data
* Bug fix for being stuck in TX state after transmission finished
* Support a new command to set the deviation


## 1.6.2 - ebd559edf - 30 June 2025
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Bug fix communication loss during transmission
* Bug fix for missing transmitted TX data
* Bug fix for being stuck in TX state after transmission finished


## 1.6.1 - c6c9ca521 - 03 January 2025
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Enhance data acquisition at high data rates


## 1.6.0 - abb061714 - 18 December 2024
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Bug fix for transmitting TX data


## 1.5.0 - cbcf17d01 - 19 June 2024
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Support providing current RF status


## 1.4.16 - 87777876d - 26 February 2024
### PandwaRF Big, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Fix a bug in the transmission of data assigned to a button


## 1.4.15 - 3c411a557 - 17 January 2024
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Fix antenna power switch


## 1.4.14 - b583c5317 - 21 November 2023
### PandwaRF Big (HW: D,DE,E,E4,F,F2)
* Fix USB bugs
* Fix erroneous data sent when waking up
* Improve synchronous capture
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: F,F2,4A)
* Fix USB bugs
* Fix erroneous data sent when waking up
* Improve synchronous capture
* Improve asynchronous capture
### PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Fix USB bugs
* Fix erroneous data sent when waking up
* Fix specAn stop when changing packet interval
* Improve synchronous capture
* Improve asynchronous capture


## 1.4.13 - 021e9f7a9 - 04 September 2023
### PandwaRF Big, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Add a programmable RX threshold for RX and FREQFINDER
* USB: Update product name string
* Memory optimization
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: F,F2,4A)
* Memory optimization


## 1.4.12 - 6ba66c43e - 23 August 2023
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Fix UART desynchronization when CC1111 goes to sleep


## 1.4.11 - 159946d6c - 10 July 2023
### PandwaRF Big, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Deactivate Clear Channel Assessment (CCA) in TX
* Fix duplicate STROBE TX in brute force
* fix operator precedence issue in IS_BRUTE_FORCE_FORWARD macro
* CMD_RF_BRUTE_FORCE_STOP: remove data in ACK msg
* deactivate RX/TX LED when entering TX/RX state
* BF: fix periodicity of CMD_RF_BRUTE_FORCE_STATUS_UPDATE not the same before and after BLE reconnect
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: F,F2,4A)
* Correction of the setDeviation() function: Wrong algorithm for determining deviation
* Add a configuration for each frequency range and modulation to avoid capturing noise during synchronous RX
* Fix CC1111 not responding: CTS is held high when Nordic sends two successive commands on UART
* Correction of the async RX mode for 2-FSK modulation
* Fix Spurious pulse when starting async RX: delay async pin configuration to output when entering RX state


## 1.4.10 - b576b1bdb - 17 May 2023
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* Fix CC1111 UART desynchronisation causing CC1111 not responding


## 1.4.9 - 88d86e771 - 09 May 2023
### PandwaRF Big (HW: D,DE,E,E4,F,F2)
* set interrupt priority of UART0 lower than DMA
* Clear UART0 RX Interrupt Flag when starting RX DMA, not on DMA RX ISR
* fix isCmdValid() not checking the app correctly
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: 4A)
* set interrupt priority of UART0 lower than DMA
* Clear UART0 RX Interrupt Flag when starting RX DMA, not on DMA RX ISR
* fix isCmdValid() not checking the app correctly


## 1.4.8 - 5fcc47af1 - 19 January 2023
### PandwaRF Big, PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: D,DE,E,E4,F,F2,4A)
* fix crash after button short press (TX data)


## 1.4.7 - f684ac25a - 29 November 2022
### PandwaRF Big (HW: D,DE,E,E4)
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate (HW: D,DE,E,E4)
* disable RLE/Infinite mode/DR setings only if Async mode
* Async TX: fast toggle of green LED when receiving Async pulses
### PandwaRF Rogue Pro (HW: D,DE,E,E4)
* DRM: fix DRM not working after RX capture
* Async TX: fast toggle of green LED when receiving Async pulses


## 1.4.5 - 09c29b75f - 21 October 2022
### PandwaRF Marauder Basic, PandwaRF Marauder Standard, PandwaRF Marauder Ultimate, PandwaRF Rogue Pro (HW: 4A)
* Async TX


## 1.3.4 - 9d24ffdfe - 01 December 2021
### PandwaRF Big, PandwaRF Rogue Pro (HW: D,DE,E,E4)
* Fix issue with Infinite TX mode, Repetition of first byte in TX
* Bug fix for Somfy DRM


## 1.3.2 - 29746961c - 8 July 2021
### All variants
* Fix UART transfer of last two bytes

## 1.3.1 - 7db6a9ea3 - 17 June 2021
### Rogue
* Add check of calculated data rate and retry if value below expectations                          
* Tweaks to DRM algorithm for improved accuracy                                                    
* Fixed issue with FreqFinder. Reset data rate to default before FreqFinder/SpecAn                 

### All variants
* Fix issue of CC1111 reset seen during TX when connected via USB 

## 1.3.0 - bbe656133 - 20 May 2021
### Rogue
* Add support for the reverse brute force feature

### Marauder
* BugFix: NIC message order, Send NIC_RECV_CAPTURE_STARTED before NIC_RECV                                                                                                                                       

### All variants
* Bug Fix: Data greater than 250 bytes were sent to Nordic causing an error                                                                                                                                      
* Add additional check when starting UART TX to prevent indefinite wait time when the TX interrupt flag is not set again
* Bug Fix, DMA double copy of UART RX data                                                                                                                                                                       
* CC1111 UART error fix           

## 1.2.2 - c3aae0af2  - 7 Sept 2020
### Marauder
* fix local variable rawRssiHolder shadowing outer variable

### All variants
* RX: fix Automatic frequency calibration not set when going from IDLE to RX
* fix no TX after Specan due to MCSM0 calibration mode kept to Never
* TX: limit the number of byte to transmit in NIC XMIT/XMIT_RLE
* UART: force RX DMA start if UART bytes have already been received when arming the RX DMA
* Keil: optimize for size for RogueDebugRevD, RogueDebugRevF & RogueUnitTestRevF due to program size exceeded
* fix mutliple TX blocked due to CTS staying high and TX FIFO never emptied
* fix wrong calculation of TX FIFO size when R > W
* TX FIFO status: move temporary payload array from global to local
* Always enable enable UART0 RX once for all on startup
* use txdata_noDma instead of appReturn to avoid using potentially corrupted uart0.OUTapp & uart0.OUTcmd
* fix detected datarate sent in big endian in ack of CMD_NIC_STOP_DATARATE_DETECTION
* Minor fixes on marauderfreqFinderBandScan() function
* do not clear UART U0CSR.RX_BYTE to avoid potential overflow caused by RTS asserted
* MAJOR fix: Disable UART RX interrupt (URX0IE = 0) until main loop process the message
* UART: always clear UART buffer after uart0 struct for main loop is filled
* RLE: switch UART buffer if more than PKTLEN in RLE encoded buffer
* do not use DMA to send RfCat UART ACK message to Nordic
* if UART msg length is too big, start a DMA, but mark the message as garbage to throw it away
* fix end of NIC XMIT response with UART TX FIFO status being corrupted with next UART transmission
* TX FIFO status: fix local variable respPayload shadowing outer variable

## 1.2.1 - 382c928e8-dirty - 26 Aug 2020
### Rogue
* USB: use different VID/PID for Rogue

### Marauder
* Clear freqFinder.rfFreqBase array at the beginning of every Marauder Start Capture
* Update processMsgSetFreqFinderFreqs() function to enable FreqFinder band scanning
* Minor fixes and refactors
* Update number of bands to scan to 2 (max currently supported)
* Update RSSI break threshold to -50 dB on marauderfreqFinderBandScan() function
* Remove unnecessary channelSpacing parameter from marauderFreqFinderFreqScan() function
* Organize FreqFinder variables into structures
* Get rid of unused variables
* Add CMD_FREQFINDER_SET_FREQS to isCmdValid() function

### All variants
* Make P2 interrupt handler independent of GOLLUM_USE_USB flag

## 1.2.0 - 382c928e8-dirty - 18 Aug 2020 - New shipping version, deployed over OTA
### Marauder
* Send frequency detected by FreqFinder to host once Rx started
* Add new command to configure the FreqFinder frequencies
* Fix FreqFinder RSSI break threshold
* Fix scanning bug within the first call of the function: perform a SIDLE command before starting the scan
* integrate MarauderFreqFinder to the application state machine
* Add MarauderFreqFinderScan function: scan 2 fixed frequencies (315/433)
* FreqFinder before Rx: go to MAC_STATE_FREQFINDER_BEFORE_RX_PREP state only when the frequency = 0
* FreqFinder optimization: break round 2 when detecting a decreasing RSSI value
* FreqFinder: Add freqfinder fast version: stop first round's scanning as soon as a frequency is found
* Add FreqFinder before RX: Scan and set the frequency before entering RX mode to receive data
* FreqFinder: Fix scanning bug due to the insufficient RSSI waiting time when entering RX mode
* FreqFinder: Fix frequency calculation bug by casting to char
* FreqFinder: Blink during Freq Finder before RX
* FreqFinder Fix: read PKTSTATUS register value to verify carrier sense

### Rogue
* Jamming: add delay between jamming channel spacing: make the noise evenly distributed over the frequency band
* Add new DRM implementation                     
* Freq Scan: fix false freq found detection

### All variants
* Fix TX/BF/Jam after specan: Re-enable the charge pump calibration after a SPECAN
* Fix return codes for Rf process functions
* Update setFreq() function to validate when frequency range limits is correct
* Fix LED green blinking with BLINK_ALIVE flag
* Make UART interrupt priority greater than RF interrupt priority
* Define respPayload globally for appReturnTxFifoStatus function
* Apply more robust verification for RfCat header bytes received on UART

Yes I know, this release is dirty, will fix this in next one.

## 1.1.15 - fd2900f50 - 29 Nov 2019 - New shipping version, deployed over OTA
### Marauder
* fix: send RF data detected CMD_NIC_RECV_CAPTURE_STARTED to UART without DMA

### All variants
* UART TX: fix: Wait until previous UART byte has been sent before sending new byte

## 1.1.14 - 16650349b - 29 Oct 2019 - New shipping version, deployed over OTA
### Marauder
* RX remaining data: stay in RX after sending remaining bytes
* send message indicating that RX capture has started

### All variants
* Brute Force: fix regression causing BF codewords not repeated
* RX: fix remaining data not sent over UART
* always re-enable UART interrupts when we are NOT in TX state      
* DRM: disable RX infinite mode
* TX FIFO overflow: De-assert UART CTS when TX Fifo is full to prevent filling TX FIFO faster than RF output
* Fix inconsistent TX FIFO status message by disabling all interrupts during when building message
* fix wrong fifo size check when putting byte into TX FIFO
* Inform Nordic about CC1111 just waking up from interrupt 
* do not use DMA finished timer to allow entering PM
* set Sync mode to No preamble/sync, CS above threshold when receiving CMD_RF_SEND_CONFIG
* add CMD to stop all RF by entering directly in MAC state IDLE
* UART: do not send useless random byte in RfCat ACK message

## 1.1.13 - 99f045ca6 - 7 Oct 2019 - New shipping version, deployed over OTA
* Rogue: enabled RX infinite mode by default
* Rogue: Set Rx Infinite mode and handle it in rfTxRxIntHandler
* disable preamble/sync in TX by default
* add 5 missing messages to check list (BF/DRM/RLE)
* Fix lost byte in RX when ping pong buffer are switched

## 1.1.12 - c595e87e0 - 01 Oct 2019 - New shipping version
* UART send: do not send payload if data ptr is null               
* add CMD_NIC_RECV_CAPTURE_STARTED message                         
* add messages to request and receive un-transmitted data          
* TX: RLE decode: handle CMD_NIC_XMIT_RLE message                  
* TX: RLE decode: fix RLE decoding function                        
* TX: handle repeat parameter                                      

## 1.1.11 - 417c12b6b - 13 Sept 2019 - New shipping version, deployed over OTA
* TX: fix deadloop in TX w/o Infinite mode due to MARCSTATE set to TX while waiting for first byte to transmit

## 1.1.10 - 2345a2e88 - 12 Sept 2019 - New shipping version, deployed over OTA
### Rogue
* DRM: do not allow bit duration caused by noise to stop the DRM process
* DRM/RX: add auto DRM before RX if data rate is set to 0
* Auto DRM: save requested packet length before auto DRM and restore when starting RX
* Auto RX: set default RX filter bandwidth to 150 KHz when receiving CMD_RF_SET_RX_MODE_AUTO
* DRM: handle amplifier and remove superflous startRx
* Auto RX: remove unnecessary setAgc
* TX: do not exit TX infinite mode if TX FIFO is empty
* RLE encoding: prevent buffer overflow if next byte to encode results in 8 bytes (worst case)
* fix register overlap due to MDMCTRL0H
* fix RX buffer 1 not cleared when starting RX
* minimize intermediate frequency and remove modifications outside idle mode
* clean RF registers in idle
* increase FILTER_LENGTH and MAGN_TARGET for better RSSI update rate
* do no set RF amplifiers immediatly upon CMD_RF_SET_TXRX_POWER_AMP_MODE
* handle IdleMode()/RxMode() in MAC_STATE_XX, not when processing messages
* on transition from RX to Idle, send already captured bytes not yet send
* RFIF/RFIM cleaning: enable RF interrupts based on RX/TX state
* remove RFIF_IRQ_TIMEOUT RX timeout RF Interrupt handling
* remove RFIF_IRQ_SFD Start of Frame Delimiter RF Interrupt handling
* save received RX byte only if enough space in RfCat frame (< 250 bytes)

### Rogue + PandwaRF
* fix register overlap due to MDMCTRL0H
* fix RX buffer 1 not cleared when starting RX
* minimize intermediate frequency and remove modifications outside idle mode
* clean RF registers in idle
* increase FILTER_LENGTH and MAGN_TARGET for better RSSI update rate
* do no set RF amplifiers immediatly upon CMD_RF_SET_TXRX_POWER_AMP_MODE
* handle IdleMode()/RxMode() in MAC_STATE_XX, not when processing messages
* on transition from RX to Idle, send already captured bytes not yet send
* RFIF/RFIM cleaning: enable RF interrupts based on RX/TX state
* remove RFIF_IRQ_TIMEOUT RX timeout RF Interrupt handling
* remove RFIF_IRQ_SFD Start of Frame Delimiter RF Interrupt handling
* save received RX byte only if enough space in RfCat frame (< 250 bytes)

## 1.1.9 - fd80c6b31 - 01 August 2019 - New shipping version, deployed over OTA
### Rogue
* Infinite Mode: handle Amplifier setup after strobe cmd
* RLE encoding: force sending CMD_NIC_RECV_RLE messages if size reaches max RfCat frame
* RLE encoding: remove usage of rfTxRleDecodingMode from CMD_NIC_ENCODING_MODE message
* RLE encoding: add CMD_NIC_XMIT_RLE message to transmit compressed frames
* RLE Decoding: Add flag for RLE Decoding which allow to decompress data from SPI memory
* RLE Decoding: Decompress RLE data and store in new buffer with a fix size
* RLE Decoding: Add new function to decode compressed data

### Rogue + PandwaRF
* RxStart, SpecanPrep: Rf status updated after strobe cmd
* FreqFinder: update rf_status and handle amplifier before capturing RSSI
* Specan: Rf_status updated and ampli handle
* setRfAmplifiers: shutdown Amplifiers when Idle mode and when we don't know their state
* create temporary state MAC_STATE_XMIT_NIC
* handle IdleMode during gollum Idle state
* fix position of DATA_SIZE field in CMD_RF_SEND_CONFIG message

## 1.1.8 - 25b098c06 - 09 July 2019 - New shipping version, deployed over OTA
### Rogue + PandwaRF
* FreqFinder: remove old scanning algorithm
* FreqFinder: decrease scanning time & improve precision
* FreqFinder: fix bad cast
* Blink the green LED to indicate RX ongoing
* Data rate detection: fix DR detection not working after FreqFinder
* factorize SpecAn and FreqFinder setup functions

## 1.1.7 - 9317de108 - 14 May 2019 - New shipping version, deployed over OTA
### Rogue
* FreqFinder: add bands 315/433/434/867/868/869/915 MHz
* FreqFinder: simplify: remove parameter and constants for bitmap of the bands to be scanned
* FreqFinder: compute found frequency directly and send result in CMD_FREQFINDER_RESULT message
* FreqFinder: Check if any frequency detected before starting to narrow the channels
* FreqFinder: Scan frequency to a more narrow channel which near to the channel detected during the previous scan
* FreqFinder: Change Power Amplifier Action register to ON RX instead of OFF
* FreqFinder: Shutdown RF RX power amp after frequency is found
* Jamming: larger Jamming BW
* Jamming: blink faster when jamming

### Rogue + PandwaRF
* USB: Add USB_DESC_DEBUG for descriptor type with a fixed length so that host can know the exact desc type when launch lsusb
* USB: Fix USBCS0 EP0 Control and Status register so that read only the csReg not the previous value of the USBCS0
* USB: Wait for a received data to be ready in FIFO before read it

## 1.1.6 - df64194fc - 29 Mar 2019 - New shipping version, deployed over OTA 
* UART: remove all possible baud rates except 230400bps
* Return USB serial number in CMD_STATUS message
* Start the UART TX DMA session by applying a manual DMA trigger instead of sending very first byte
* Do not enable EA Enable All interrupts dynamically
* Do not enable/disable DMA Interrupt dynamically
* prevent possible missing DMA interrupts by using Write-0 design of interrupt flag bits
* Add missing prototype for setRfAmplifiers()
* Fix FW_VERSION string too short
* Remove obsolete code for COMTHINGS_GOLLUM_DONGLE_V1, COMTHINGS_GOLLUM_DONGLE_V2, REV_B

## 1.1.5 - b7336e2b0 - 04 Mar 2019 - New shipping version, deployed over OTA 
* set RF switches to bypass mode instead of shutdown at startup
* fix RF amplifiers not shutdown after jamming stopped
* Jamming: make Red LED blink more often (Duty 1/2 instead of 1/10)
* fix RF amplifiers not shutdown when set to auto mode in Idle
* shutdown TX RF amplifiers after Brute Force
* exit TX infinite mode before starting a Brute Force

## 1.1.4 - 863218edf - 25 Feb 2019 - New shipping version, deployed over OTA 
* remove redondant RF registers init to save flash
* RX sensitivity: All DVGA gain settings can be used
* RX sensitivity: disable Absolute carrier sense threshold to avoid capturing saturated data (0xFF)
* fix Close-in Reception by changing Receiver Dynamic Range on CS interrupt
* remove unused code
* disable UART interrupt to protect the clearing of UART buffer from being filled in UART RX interrupt
* fix some warnings with SDCC 3.7.0
* fix build for SDCC 3.7.0 migration
* fix invert parameter value of function setModulation
* prevent possible missing interrupt by using Write-0 design of interrupt flag bits
* Brute Force: send BF state in RfCat BF status message
* UART: wait until previous DMA has finished before sending UART data
* Brute Force: Always send a BF status update for each attempt
* Brute Force: Make sure attempt_per_status_update is different from zero before BF

## 1.1.3 - 54e2a46b0 - 19 Dec 2018 - New PandwaRF shipping version, deployed over OTA   
* Brute Force Stop: Remove all data pending to be transmitted
* fix wrong registers used for FEC and Data Whitening

## 1.1.1 - 957d15d - 31 Oct 2018 - New PandwaRF shipping version, deployed over OTA   
* factorize stop jamming and stop BF message handling to save flash
* add FEATURE_TX_INFINITE_MODE for Rogue
* fix TX data overwritten by new data in regular PandwaRF (without TX FIFO)

## 1.1.0 - 5c93b06 - 15 Oct 2018
* RX RLE encoding: add config msg and mode to send RX frame with RLE encoding   
* RX: add RLE encoding of RX frame from RF to UART
* add on-the-fly RLE encoding function
* BF: fix wrong masking of function Value Word caused by expr without effect     
* add deviation parameter to setRfParams() and CMD_RF_SEND_CONFIG message
* add setDeviation function
* do not enter RF Idle mode in MAC_STATE_IDLE
* Infinite mode: set RF amplifiers
* Infinite mode: Inform about TX FIFO status
* Infinite mode: add NIC_XMIT_INFINITE_MODE msg
* Infinite mode: add TX FIFO functions

## 1.0.25 - 874dfea - 03 Sept 2018 - New PandwaRF shipping version, deployed over OTA   
* return RfCat error message if unsupported app/cmd
* use txdata_uart() for awake and sleep informations from CC1111
* do not awake or asleep CC1111 on USB enable or disable command from Nordic
* fix watchdog timer for CMD_RESET command
* fix RX sniff on USB after a specan
* fix specan on USB after a RX sniff
* remove useless strncmp() function to reduce the binary size
* fix watchdog timer for EP0_CMD_RESET command
* modify the sleep function to be only in PM3 mode
* remove USB code when no USB Stack is needed
* No USB mode: wait in transmit() until TX is finished
* DRM: do not send NIC_DATARATE_DETECTED msg if data rate is invalid
* use 4 bytes for start and stop values in CMD_RF_BRUTE_FORCE_START command
* save RX/TX amp status in SPI memory for the link to button
* FW preparation for Meddler: FreqFinder/Reactive Jamming

## 1.0.24 - 8141218/94e710c - 07 June 2018 - New PandwaRF shipping version, deployed over OTA   
* Send acknowledge for PARSE_EXEC_BUTTON command before RF transmit
* Do not enter sleep mode if UART RX buffer is not empty
* Do not enter sleep mode if RF RX or TX ongoing
* Do not transmit garbage data if TX buffer index out of bound
* Fix CMD_PARSE_EXEC_BUTTON command for replay
* Disable UART after command from CC1111 when it will sleep

## 1.0.23 - 08a2404 - 26 Apr 2018 - New PandwaRF shipping version, deployed over OTA   
* Fix high power consumption due to ANT_PWR_EN pull-up
* Set BT_CC_WAKE_UP_CC1111 input in tristate mode to keep low level at startup
* Do not transmit garbage data if TX buffer is not populated

## 1.0.22 - 60a7c93 - 7 Feb 2018 - New PandwaRF shipping version, deployed over OTA   
* SpecAn: run calibration on center frequency at startup
* Change SpecAn LED blinking interval to 2/6 instead of 2/10

## 1.0.21 - db62bf4 - 31 Jan 2018
* Specan: fix wrong RSSI value read due to CHANNR changed while in RX mode
* set TEST0 register to SmartRF value when setting frequency

## 1.0.20 - 1ac99a2 - 12 Dec 2017 - New PandwaRF shipping version, deployed over OTA   
* Brute Force: add support for long symbols
* memory cleaning: remove unused functions: 2KB flash spared
* RF power: set amplifiers and antenna power with the same messsage

## 1.0.19 - a371f27 - 29 Nov 2017 - New PandwaRF shipping version, deployed over OTA   
* Brute Force: remove freq/drate/mod from BF messages
* Fix power settings based on modulation format
* Jamming: add stop frequency to jam a frequency range

## 1.0.18 - a808c75 - 10 Oct 2017 - New PandwaRF shipping version, deployed over OTA   
* Brute Force: send a BF status update at each attempt if connected in USB
* Data Rate Measurement: send meas report only if data detected
* Data Rate Measurement: pass in DRM start message the number of occurence needed for a duration to be elected as the winner
* add message to get the amplifier mode (RF amp external to CC1111)
* remove duplicate USB init when deprecated CMD_USB_ENABLE msg is received

## 1.0.17 - 84c954a - 10 Oct 2017 - New PandwaRF shipping version, deployed over OTA   
* fix missing USB init if USB unplugged when booting

## 1.0.16 - 29 Sept 2017 - New PandwaRF shipping version, deployed over OTA   
* brute force: always activate TX power amplifier
* RF jamming: always activate TX power amplifier

## 1.0.15 - 52781c6 - 22 Sept 2017 - New PandwaRF shipping version, deployed over OTA   
* set AGC before entering RX mode

## 1.0.14 - 5f977d2 - 15 Sept 2017 - New PandwaRF shipping version, not deployed over OTA   
* add settings to automatically enable TX/RX power amplifiers

## 1.0.13 - 3e77e7a - 14 Sept 2017 - New PandwaRF shipping version, not deployed over OTA  
* Sleep mode: disable TX/RX amplifiers and force RF switches into shutdown mode on sleep

## 1.0.12 - b4d8ed0 - 31 August 2017 - New PandwaRF shipping version, **deployed over OTA**    
* USB fixes

## 1.0.11 - d961934 - 29 June 2017 - New PandwaRF shipping version, not deployed over OTA    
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
