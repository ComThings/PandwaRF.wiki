LEDs indication states
======================

PandwaRF Big Rev.D (1.04)
-------------------------

|       |        |            | ISP130301 |                 | CC1111 |            |
|-------|--------|------------|-----------|-----------------|--------|------------|
| Eye   | LED id | Color      | Pin       | Used for        | Pin    | Used for   |
| Right | 2      |  <img src="https://gifyu.com/images/led_orange_on.png" alt="led_orange_on.png" width="20"> Orange | 2         | Charging status | P1_3   | USB        |
| Right | 4      | <img src="https://gifyu.com/images/led_blue_on.png" alt="led_blue_on.png" width="20"> Blue  | 8         | BLE state       | P1_0   | Do not use |
| Left  | 1      | <img src="https://gifyu.com/images/led_green_on.png" alt="led_green_on.png" width="20"> Green | 1         | Do not use      | P1_2   | RX/TX      |
| Left  | 3      | <img src="https://gifyu.com/images/led_red_on.png" alt="led_red_on.png" width="20"> Red   | 0         | Error           | P1_1   | Error      |

------------------------------------------------------------------------


| Mode            | Phase                                 | Blue LED                                     | Green LED                   | Red LED                | Orange LED     |
|-----------------|---------------------------------------|----------------------------------------------|-----------------------------|------------------------|----------------|
| ISP130301       |                                       | BLE activity                                 |                             | Error                  | Battery status |
| CC1111          |                                       |                                              | TX/RX activity        | Error                  | USB            |
|||||||
| CCTL Bootloader | Waiting trigger to enter upgrade mode |                                              | Blink                       | Blink                  |
| CCTL Bootloader | Waiting in upgrade mode               |                                              | <img src="https://gifyu.com/images/led_green_on.png" alt="led_green_on.png" width="20">    | <img src="https://gifyu.com/images/led_red_on.png" alt="led_red_on.png" width="20">    |
| CCTL Bootloader | Error                                 |                                              |                             | <img src="https://gifyu.com/images/led_red_on.png" alt="led_red_on.png" width="20">   |
| CCTL Bootloader | CCTL not needed, entering PM3         |                                              | <img src="https://gifyu.com/images/led_green_blink_300ms.gif" alt="led_green_blink_300ms.gif" width="20"> Toggle 10 times every 300ms | <img src="https://gifyu.com/images/led_red_blink_300ms_delay_off_phase.gif" alt="led_red_blink_300ms_delay_off_phase.gif" width="20"> Same in opposite phase |
| BLE Bootloader  | OTA DFU ongoing                       | <img src="https://gifyu.com/images/led_blue_on.png" alt="led_blue_on.png" width="20">    |         | <img src="https://gifyu.com/images/led_red_on.png" alt="led_red_on.png" width="20">    |
| BLE Firmware    | Waiting for BL response               | <img src="https://gifyu.com/images/led_blue_600ms.gif" alt="led_blue_600ms.gif" width="20"> (T:0.6 sec, duty cycle: 50%) |                             |                        |
| BLE Firmware    | Waiting                               | <img src="https://gifyu.com/images/led_blue_blink_1Hz.gif" alt="led_blue_blink_1Hz.gif" width="20"> 1 Hz  |                             |                        |
| BLE Firmware    | BLE Advertising                       | <img src="https://gifyu.com/images/led_blue_0.2Hz.gif" alt="led_blue_0.2Hz.gif" width="20"> 0.2 Hz       |                             |                        |
| BLE Firmware    | BLE Connected                         | <img src="https://gifyu.com/images/led_blue_on.png" alt="led_blue_on.png" width="20">        |          |      |
| BLE Firmware    | Battery Charging                      |                                              |                             |              | <img src="https://gifyu.com/images/led_orange_blink_1Hz.gif" alt="led_orange_blink_1Hz.gif" width="20"> 1 Hz  |
| BLE Firmware    | Battery Charged                       |                                              |                             |                        | <img src="https://gifyu.com/images/led_orange_on.png" alt="led_orange_on.png" width="20"> |
| BLE Firmware    | Battery Low                           |                                              |                             |                        | <img src="https://gifyu.com/images/led_orange_blink_0.2Hz.gif" alt="led_orange_blink_0.2Hz.gif" width="20"> 0.2 Hz  |
| BLE Firmware    | Battery Critical                      |                                              |                             | <img src="https://gifyu.com/images/led_red_blink_0.1Hz.gif" alt="led_red_blink_0.1Hz.gif" width="20"> 0.1 Hz          | <img src="https://gifyu.com/images/led_orange_blink_0.1Hz.gif" alt="led_orange_blink_0.1Hz.gif" width="20"> 0.1 Hz   |
| rfcat Firmware  | Rfcat Alive                           |                                              |                             |                        |
| rfcat Firmware  | Rfcat RX activity                     | <img src="https://gifyu.com/images/led_blue_on.png" alt="led_blue_on.png" width="20"> | <img src="https://gifyu.com/images/led_green_blink_300ms.gif" alt="led_green_blink_300ms.gif" width="20"> when RX            |                        |
| rfcat Firmware  | Rfcat TX activity                     | <img src="https://gifyu.com/images/led_blue_on.png" alt="led_blue_on.png" width="20"> |            | <img src="https://gifyu.com/images/led_red_blink_300ms.gif" alt="led_red_blink_300ms.gif" width="20"> when TX                        |
| rfcat Firmware  | Spectrum Analyzer                     | <img src="https://gifyu.com/images/led_blue_on.png" alt="led_blue_on.png" width="20"> | <img src="https://gifyu.com/images/led_green_blink_300ms.gif" alt="led_green_blink_300ms.gif" width="20">                            |            |
| rfcat Firmware  | RF Jamming                            | <img src="https://gifyu.com/images/led_blue_on.png" alt="led_blue_on.png" width="20"> |              | <img src="https://gifyu.com/images/led_red_blink_300ms.gif" alt="led_red_blink_300ms.gif" width="20">  |

