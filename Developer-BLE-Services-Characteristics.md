# PandwaRF BLE Services & characteristics

This page describes how PandwaRF organizes its features and can be accessed through BLE services and characteristics.
[Refer here for a tutorial on how Bluetooth low energy Services.](https://devzone.nordicsemi.com/nordic/short-range-guides/b/bluetooth-low-energy/posts/ble-services-a-beginners-tutorial)

## Nordic UART Service (NUS)

This is the most important service used by PandwaRF. It is a **serial port emulated over BLE**.

"_BLE NUS is a proprietary BLE service, which has a service named "UART service" to mimic the older Bluetooth classic RFCOMM profile (UART over BT)._
_NUS sets up one "RX" (characteristic with "write" properties) and one "TX" (characteristic with "notify" properties) data channel, to fit basic UART communication needs._"

Refer [here](https://devzone.nordicsemi.com/f/nordic-q-a/10567/what-is-nus-nordic-uart-service/39318#39318) for more details.


| UUID                  | Value                                                                                          |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| Base                  | 0x9E, 0xCA, 0xDC, 0x24, 0x0E, 0xE5, 0xA9, 0xE0, 0x93, 0xF3, 0xA3, 0xB5, 0x00, 0x00, 0x40, 0x6E |
| NUS Service           | 0x0001 - 6e400001-b5a3-f393-e0a9-e50e24dcca9e                                                  |
| NUS TX Characteristic | 0x0002 - 6e400002-b5a3-f393-e0a9-e50e24dcca9e                                                  |
| NUS RX Characteristic | 0x0003 - 6e400003-b5a3-f393-e0a9-e50e24dcca9e                                                  |

**NUS Service is the bearer for all RF messages, to and from PandwaRF.**

To see how a message is transmitted over NUS, refer to [Sending RfCat
messages over BLE link](ble_commands)

-----

## Battery Service (BAS)

Standard service, cf
<https://developer.bluetooth.org/TechnologyOverview/Pages/BAS.aspx>

| UUID | Value  |
| ---- | ------ |
| Base | 0x180F |

-----

## Device Information Service (DIS)

Standard service, cf
<https://developer.bluetooth.org/TechnologyOverview/Pages/DIS.aspx>

| UUID | Value  |
| ---- | ------ |
| Base | 0x180A |

-----

## BUS Service (BUS)
| UUID | Value  |
| ---- | ---------------------------------------------------------------------------------------------- |
| Base | DEADxxxx-2DBB-4D90-91D7-BDC47B265643                                                           |
| Base | 0x43, 0x56, 0x26, 0x7B, 0xC4, 0xBD, 0xD7, 0x91, 0x90, 0x4D, 0xBB, 0x2D, 0x00, 0x00, 0xAD, 0xDE |

| UUID                         | Value (xxxx) |                                                                 | Smartphone - Dongle | Size (bytes) |
| ---------------------------- | ------------ | --------------------------------------------------------------- | ------------------- | ------------ |
| BUS Service                  | 0x0001       |                                                                 |                     |              |
| Button pushed Characteristic | 0x1524       | Indicate a button has been pushed                               | 	⇐                   | 1            |
| LED Characteristic           | 0x1525       | Control the LED. byte 1: Led id(1,2,3), byte 2: led value (0,1) | 	⇒                   | 2            |
| Push Button Characteristic   | 0x1526       | Equivalent to physically pushing a button                       | 	⇒                   | 1            |
| Config Characteristic        | 0x1527       | Write a config value or launch a self test OR read status       | 	⇐⇒                  | 4            |
| BLE Error Characteristic     | 0x1529       | Read BLE errors from SPI memory                                 |	⇐⇒                 | \-           |

### BUS Config characteristic

#### BUS Config Write

Used by Gollum Config Write characteristic

BLE Payload is:

| bytes | 0                 | 1,2,3,4,5                   |
| ----- | ----------------- | --------------------------- |
|       | Command \[0..10\] | Payload for related command |

| Command                                      | Code | Value                      | Description                                                                                       |
| -------------------------------------------- | ---- | -------------------------- | ------------------------------------------------------------------------------------------------- |
| CMD\_CONFIG\_SET\_LOOPBACK\_MODE             | 0    | 00 or 01                   | if set to 1, put dongle in loopback mode. BLE received data is sent back to smartphone            |
| CMD\_CONFIG\_RESET\_CC1111                   | 1    | \-                         | Force a CC1111 reset using RESETn pin                                                             |
| *CMD\_CONFIG\_RUN\_SELF\_TEST*               | 2    | \-                         | Force a self-test to be run (not implemented)                                                     |
| *CMD\_CONFIG\_GET\_LAST\_SELF\_TEST\_RESULT* | 3    | \-                         | Read the last self-test verdict (not implemented: use a read on BUS Config Characteristic 0x1527) |
| CMD\_CONFIG\_SET\_USB\_COMMUNICATION         | 4    | 00 or 01                   | Set CC1111 USB communication using BT\_CC\_GPIO\_ENABLE\_USB pin                                  |
| CMD\_CONFIG\_SET\_TX\_RETRY\_MODE            | 5    | 00 or 01                   | Set to true to retry a BLE transmission when no TX buffer is available                            |
| CMD\_CONFIG\_SET\_SPI\_HW\_REVISION          | 6    | HW revision code (1 byte)  | Set HW revision in SPI memory. Rev.D: 0x44, Rev.DE: 0x30, Rev.E: 0x45, Rev.F: 0x46                |
| CMD\_CONFIG\_SET\_BATTERY\_CAPACITY          | 7    | Battery capacity (2 bytes) | Set Battery capacity in SPI memory                                                                |
| CMD\_CONFIG\_RESET\_NORDIC                   | 8    | \-                         | Force a nRF51 reset                                                                               |
| CMD\_CONFIG\_SLEEP\_NORDIC                   | 9    | \-                         | Force nRF51 to enter sleep mode                                                                   |
| CMD\_CONFIG\_SET\_DELAY\_POWER\_OFF          | 10   | Delay in mn (2 bytes)      | Set delay in SPI memory before powering off Gollum                                                |

#### BUS Config Notify/Read

| bytes | 5,4                             | 3,2,1,0                           |
| ----- | ------------------------------- | --------------------------------- |
|       | Auto Power Off Time value in mn | Power On Self Test bitmask result |

Used by Gollum Config Notify/Read characteristic

| Status                        | Code | Value       | Description |
| ----------------------------- | ---- | ----------- | ----------- |
| POWER\_ON\_SELF\_TEST\_RESULT | 0    | result      | XXX         |
| CODE\_ERROR                   | 1    | error\_code | XXX         |

Power On Self Test bitmask (bytes 3,2,1,0) signification

| bit number | Code                                                 | Description                                                                           |
| ---------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 0          | GOLLUM\_PO\_ST\_BSP\_LED\_BUTTONS\_INIT\_ERROR       | Status of buttons and LED I/O init                                                    |
| 1          | GOLLUM\_PO\_ST\_SPI\_MASTER\_INIT\_ERROR             | Status of SPI master driver initialization                                            |
| 2          | GOLLUM\_PO\_ST\_SPI\_MEM\_COMM\_ERROR                | Status of SPI memory communication                                                    |
| 3          | GOLLUM\_PO\_ST\_UART\_FIFO\_INIT\_ERROR              | Status of UART module                                                                 |
| 4          | GOLLUM\_PO\_ST\_RFCAT\_NOT\_RUNNING\_ERROR           | Status of CC1111 RfCat running                                                        |
| 5          | GOLLUM\_PO\_ST\_I2C\_MASTER\_INIT\_ERROR             | Status of I2C port and Battery Gas Gauge                                              |
| 6          | GOLLUM\_PO\_ST\_I2C\_COMM\_ERROR                     | Status of I2C nRF \<--\> LTC2941 communication                                        |
| 7          | GOLLUM\_PO\_ST\_SPI\_MEM\_R\_W\_ERROR                | Status of SPI nRF \<--\> memory R/W                                                   |
| 8          | GOLLUM\_PO\_ST\_DIS\_TIMEOUT                         | Status of CC1111 Device Information procedure                                         |
| 24         | GOLLUM\_PO\_ST\_STATUS\_USB\_POWERED                 | If set to 1, USB power is detected                                                    |
| 25         | GOLLUM\_PO\_ST\_STATUS\_BLE\_WHITELIST\_BYPASS\_MODE | If 1, whitelist bypass mode is active                                                 |
| 26         | GOLLUM\_PO\_ST\_STATUS\_BLE\_WHITELIST\_MODE         | If 1, Whitelist mode is active. If 0: Whitelist mode is inactive                      |
| 27         | GOLLUM\_PO\_ST\_STATUS\_FW\_LOCKED\_TO\_MAC\_ADDRESS | If 1, FW is locked to a MAC address                                                   |
| 28         | GOLLUM\_PO\_ST\_STATUS\_NRF\_BOOTLOADER\_DETECTED    | If 1, nRF bootloader has been detected, 0 if no bootloader present                    |
| 29         | GOLLUM\_PO\_ST\_STATUS\_LOOPBACK\_MODE               | If set to 1, dongle is in loopback mode. BLE received data is sent back to smartphone |
| 30         | GOLLUM\_PO\_ST\_STATUS\_USB\_ALLOWED                 | If set to 1, USB is allowed for CC1111 using BT\_CC\_GPIO\_ENABLE\_USB pin            |
| 31         | GOLLUM\_PO\_ST\_STATUS\_TX\_RETRY\_MODE              | If set to 1, TX retry mode is enabled                                                 |

### BLE Error Characteristic

#### BLE Error Write

| Command                                             | Code | Description                                                                              |
| --------------------------------------------------- | ---- | ---------------------------------------------------------------------------------------- |
| BUS\_SERVICE\_BLE\_ERROR\_CHAR\_RESET\_ERROR\_TABLE | 0    | Erase the error table                                                                    |
| BUS\_SERVICE\_BLE\_ERROR\_CHAR\_RESET\_READ\_INDEX  | 1    | Reset the read counter                                                                   |
| BUS\_SERVICE\_BLE\_ERROR\_CHAR\_PREPARE\_NEXT\_READ | 2    | Increment the read counter & update the characteristic with data for next BLE error read |

#### BLE Error Read

Read the characteristic with data prepared at previous write. We use a
GATTS Read Request without Authorization, so data to read is updated
when a BLE Error Write is made.

-----

## Device Firmware Update Service (DFU)

Nordic specific, cf
<https://developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v7.x.x/doc/7.0.1/s110/html/a00071.html#ota_spec_sec>

| UUID        | Value                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------------- |
| Base        | 0x9E, 0xCA, 0xDC, 0x24, 0x0E, 0xE5, 0xA9, 0xE0, 0x93, 0xF3, 0xA3, 0xB5, 0x00, 0x00, 0x40, 0x6E |
| NUS Service | 0x0001                                                                                         |

| Description                | Number Base                                                                                    |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| Company Identifier:        | 0x0059                                                                                         |
| UUID Base:                 | 0x23, 0xD1, 0xBC, 0xEA, 0x5F, 0x78, 0x23, 0x15, 0xDE, 0xEF, 0x12, 0x12, 0x00, 0x00, 0x00, 0x00 |
| Service UUID start:        | 0x1530                                                                                         |
| Characteristic UUID start: | 0x1531                                                                                         |

-----
