# Nordic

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


## CC1111