LEDs indication states
======================

PandwaRF Big Rev.D (1.04)
-------------------------

[BSP indication states](https///developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v7.x.x/doc/7.2.0/s110/html/a00041.html)


LEDs used are 1, 2, 3, 4

|       |                |        |            |            | ISP130301 |                 | CC1111 |            |
|-------|----------------|--------|------------|------------|-----------|-----------------|--------|------------|
| Eye   | Android LED id | LED id | BSP LED id | Color      | Pin       | Used for        | Pin    | Used for   |
| Right | 2              | LED_2  | BSP_LED_1  | Orange LED | 2         | Charging status | P1_3   | USB        |
| Right | 4              | LED_4  | BSP_LED_3  | Blue LED   | 8         | BLE state       | P1_0   | Do not use |
| Left  | 1              | LED_1  | BSP_LED_0  | Green LED  | 1         | Do not use      | P1_2   | RX/TX      |
| Left  | 3              | LED_3  | BSP_LED_2  | Red LED    | 0         | Error           | P1_1   | Error      |

------------------------------------------------------------------------

| BSP state                             | Nordic PCA10028                                                      | PandwaRF     |
|---------------------------------------|---------------------------------------------------------------|--------------------------|
| BSP\_INDICATE\_IDLE                   | All LEDs are off                                              | X                        |
| BSP\_INDICATE\_SCANNING               | LED 1 is blinking (period 2 sec, duty cycle: 10%)             |                          |
| BSP\_INDICATE\_ADVERTISING            | LED 1 is blinking (period 2 sec, duty cycle: 10%)             | X                        |
| BSP\_INDICATE\_ADVERTISING\_WHITELIST | LED 1 is blinking fast (period 1 sec, duty cycle: 20%)        | X                        |
| BSP\_INDICATE\_ADVERTISING\_SLOW      | LED 1 is blinking slowly (period 4.4 sec, duty cycle: 10%)    |                          |
| BSP\_INDICATE\_ADVERTISING\_DIRECTED  | LED 1 is blinking very fast (period 0.6 sec, duty cycle: 50%) | WAIT\_CC1111\_CONNECTION |
| BSP\_INDICATE\_BONDING                | LED 1 is blinking (period 200 msec, duty cycle: 50%)          |                          |
| BSP\_INDICATE\_CONNECTED              | LED 1 is on                                                   | X                        |
| BSP\_INDICATE\_SENT\_OK               | LED 2 is inverted for 100 msec                                |                          |
| BSP\_INDICATE\_SEND\_ERROR            | LED 2 is inverted for 500 msec                                | CC1111\_DIS\_ERROR       |
| BSP\_INDICATE\_RCV\_OK                | LED 2 is inverted for 100 msec                                |                          |
| BSP\_INDICATE\_RCV\_ERROR             | LED 2 is inverted for 500 msec                                |                          |
| BSP\_INDICATE\_FATAL\_ERROR           | All LEDs are on                                               |                          |
| BSP\_INDICATE\_USER\_STATE\_OFF       | All LEDs are off                                              |                          |
| BSP\_INDICATE\_USER\_STATE\_0         | LEDs 2, 3, and 4 are off, LED 1 is on                         |                          |
| BSP\_INDICATE\_USER\_STATE\_1         | LEDs 1, 3, and 4 are off, LED 2 is on                         |                          |
| BSP\_INDICATE\_USER\_STATE\_2         | LEDs 3 and 4 are off, LEDs 1 and 2 are on                     |                          |
| BSP\_INDICATE\_USER\_STATE\_3         | All LEDs are on                                               |                          |
| BSP\_INDICATE\_USER\_STATE\_ON        | All LEDs are on                                               | X                        |

| Mode            | Phase                                 | Blue LED                                     | Green LED                   | Red LED                | Orange LED     |
|-----------------|---------------------------------------|----------------------------------------------|-----------------------------|------------------------|----------------|
| ISP130301       |                                       | BLE activity                                 |                             | Error                  | Battery status |
| CC1111          |                                       |                                              | rfcat TX/RX activity        | Error                  | USB            |
| CCTL Bootloader | Waiting trigger to enter upgrade mode |                                              | Blink                       | Blink                  |
| CCTL Bootloader | Waiting in upgrade mode               |                                              | ON                          | ON                     |
| CCTL Bootloader | Error                                 |                                              |                             | ON                     |
| CCTL Bootloader | CCTL not needed, entering PM3         |                                              | Toggle 10 times every 300ms | Same in opposite phase |
| BLE Bootloader  | OTA DFU ongoing                       | ON                                           |                             | ON                     |
| BLE Firmware    | Waiting for BL response               | Blink very fast (T:0.6 sec, duty cycle: 50%) |                             |                        |
| BLE Firmware    | Waiting                               | Blink slowly (1 Hz)                          |                             |                        |
| BLE Firmware    | BLE Advertising                       | Blink (T:2 sec, duty cycle: 10%)             |                             |                        |
| BLE Firmware    | BLE Connected                         | On                                           |                             |                        |
| BLE Firmware    | Battery Charging                      |                                              |                             | Blink fast             |
| BLE Firmware    | Battery Charged                       |                                              |                             |                        | On             |
| BLE Firmware    | Battery Low                           |                                              |                             |                        | Blink slowly   |
| BLE Firmware    | Battery Critical                      |                                              |                             | Blink slowly           | Blink slowly   |
| rfcat Firmware  | Rfcat Alive                           |                                              |                             |                        |
| rfcat Firmware  | Rfcat RX or TX activity               |                                              | Blink when TX/RX            |                        |
| rfcat Firmware  | Spectrum Analyzer                     |                                              |                             | Blink fast             |
| rfcat Firmware  | RF Jamming                            |                                              | Blink very fast             |                        |

Cf also [Gollum V2 Battery Charging](gollum_v2_battery_charge_leds_indication) for charging / charge complete pins meaning