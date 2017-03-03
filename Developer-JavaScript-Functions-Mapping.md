
| JavaScript Function                     | Description                           |
|-----------------------------------------|---------------------------------------|
| [[ gollumOpen | Developer-JavaScript-Functions-Mapping#gollumopen]]                                       |  opens the communication path to CC11xx and power it up |
| [[ gollumClose | Developer-JavaScript-Functions-Mapping#gollumClose]]                                     |  closes the communication path to CC11xx and power it down|
| [[ gollumRfResetRadioChip | Developer-JavaScript-Functions-Mapping#gollumRfResetRadioChip]]               |  SW reset of CC1111|
| [[ gollumRfSetFrequency | Developer-JavaScript-Functions-Mapping#gollumRfSetFrequency]]                   |  programs a frequency into CC1111|
| [[ gollumRfSetRfConfigPredefined | Developer-JavaScript-Functions-Mapping#gollumRfSetRfConfigPredefined]] |  programs the full list of RF parameter in 1 step, using a	predefined RF configuration|
| [[ gollumRfSetOutputPower | Developer-JavaScript-Functions-Mapping#gollumRfSetOutputPower]]               |  Sets the CC1111 output power         |
| [[ gollumRfSetBitRate | Developer-JavaScript-Functions-Mapping#gollumRfSetBitRate]]                       |  Sets the CC1111 Data Rate             |
| [[ gollumRfSetModulation | Developer-JavaScript-Functions-Mapping#gollumRfSetModulation]]                 |  Sets the CC1111 Modulation           |
| [[ gollumRfSetFilterBandwidth | Developer-JavaScript-Functions-Mapping#gollumRfSetFilterBandwidth]]       |  Sets the CC1111 RX filter bandwidth     |
| [[ gollumRfSend0 | Developer-JavaScript-Functions-Mapping#gollumRfSend0]]                                 |  Sends a data 0 (disabled)                   |
| [[ gollumRfSend1 | Developer-JavaScript-Functions-Mapping#gollumRfSend1]]                                 |  Sends a data 1 (disabled)                        |
| [[ gollumRfSendByte | Developer-JavaScript-Functions-Mapping#gollumRfSendByte]]                           |  Sends a data byte                |
| [[ gollumRfSendStream | Developer-JavaScript-Functions-Mapping#gollumRfSendStream]]                       |  sends an array of data to the CC11xx              |
| [[ gollumRfDelay | Developer-JavaScript-Functions-Mapping#gollumRfDelay]]                                 |  disabled                    |
| [[ gollumRfTxFlush | Developer-JavaScript-Functions-Mapping#gollumRfTxFlush]]                             |  flushes the TX FIFO                 |
| [[ gollumRfSetLed | Developer-JavaScript-Functions-Mapping#gollumRfSetLed]]                               |  sets the led                   |
| [[ gollumRfCC1111Sleep | Developer-JavaScript-Functions-Mapping#gollumRfCC1111Sleep]]                     |  sends a sleep command to the CC1111             |
| [[ gollumRfGetBuildType | Developer-JavaScript-Functions-Mapping#gollumRfGetBuildType]]                   |  return the build type of the dongle           |
| [[ gollumRfPing | Developer-JavaScript-Functions-Mapping#gollumRfPing]]                                   |  sends a ping in order to get an alive response                     |
| [[ gollumPrint | Developer-JavaScript-Functions-Mapping#gollumPrint]]                                     |  Prints a string to the output console             |
| [[ gollumRfRxStop | Developer-JavaScript-Functions-Mapping#gollumRfRxStop]]                               |  stops RX data reception                  |
| [[ gollumRfRxSetup | Developer-JavaScript-Functions-Mapping#gollumRfRxSetup]]                             |  Configures RX                 |
| [[ gollumRfTxSend | Developer-JavaScript-Functions-Mapping#gollumRfTxSend]]                               |  Send Tx message over radio interface                  |
| [[ gollumGetCC1111RfRegisters | Developer-JavaScript-Functions-Mapping#gollumGetCC1111RfRegisters]]       |  Returns the namses and values of cc1111 registers  |
| [[ gollumRfRegisterRead | Developer-JavaScript-Functions-Mapping#gollumRfRegisterRead]]                   |  read the radio registers starting at addr (first setting RF state to IDLE, then returning to RX/TX)            |
| [[ gollumRfRegisterWrite | Developer-JavaScript-Functions-Mapping#gollumRfRegisterWrite]]                 |  set the radio register 'addr' to 'data' (first setting RF state to IDLE, then returning to RX/TX)           |
| [[ gollumRfTxSetup | Developer-JavaScript-Functions-Mapping#gollumRfTxSetup]]                             |  Config radio before sending Tx message over radio interface                 |
| [[ gollumRfRxListen | Developer-JavaScript-Functions-Mapping#gollumRfRxListen]]                           |  Allocates memory, and fills the given buffer with radio data                |
| [[ gollumRfSetupConfig | Developer-JavaScript-Functions-Mapping#gollumRfSetupConfig]]                     |  Init CC1111 configuration structure             |
| [[ gollumRfInitDongle | Developer-JavaScript-Functions-Mapping#gollumRfInitDongle]]                       |  CC1111 init functions              |
| [[ gollumRfSetMaxPower | Developer-JavaScript-Functions-Mapping#gollumRfSetMaxPower]]                     |  Sets the CC1111 max transmit power            |
| [[ gollumRfXmitAsync | Developer-JavaScript-Functions-Mapping#gollumRfXmitAsync]]                         |  Asynchronous data send over Rf interface               |
| [[ gollumRfSleep | Developer-JavaScript-Functions-Mapping#gollumRfSleep]]                                 |  Sleeps during x microseconds                    |
| [[ gollumRfStartRfJamming | Developer-JavaScript-Functions-Mapping#gollumRfStartRfJamming]]               |  Sends a single msg to start frequency jamming         |
| [[ gollumRfStopRfJamming | Developer-JavaScript-Functions-Mapping#gollumRfStopRfJamming]]                 |  Sends a single msg to stop frequency jamming          |




## gollumOpen
opens the communication path to CC11xx and power it up

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumClose
closes the communication path to CC11xx and power it down

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfResetRadioChip
SW reset of CC1111

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSetFrequency
programs a frequency into CC1111

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSetRfConfigPredefined
programs the full list of RF parameter in 1 step, using a predefined RF configuration

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSetOutputPower
Sets the CC1111 output power

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSetBitRate
Sets the CC1111 Data Rate

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSetModulation
Sets the CC1111 Modulation

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSetFilterBandwidth
Sets the CC1111 RX filter bandwidth

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSend0
Sends a data 0 (disabled)   

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSend1
Sends a data 1 (disabled)   

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSendByte
Sends a data byte    

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSendStream
sends an array of data to the CC11xx

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfDelay
disabled

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfTxFlush
flushes the TX FIFO 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSetLed
sets the led    

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfCC1111Sleep
sends a sleep command to the CC1111          

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfGetBuildType
return the build type of the dongle 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfPing
sends a ping in order to get an alive response    

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumPrint
Prints a string to the output console 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfRxStop
stops RX data reception 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfRxSetup
Configures RX

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfTxSend
Send Tx message over radio interface   

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumGetCC1111RfRegisters
Returns the names and values of cc1111 registers  

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfRegisterRead
read the radio registers starting at addr (first setting RF state to IDLE, then returning to RX/TX)            

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfRegisterWrite
set the radio register 'addr' to 'data' (first setting RF state to IDLE, then returning to RX/TX)           

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfTxSetup
Config radio before sending Tx message over radio interface

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfRxListen
Allocates memory, and fills the given buffer with radio data 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSetupConfig
Init CC1111 configuration structure 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfInitDongle
CC1111 init functions      

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSetMaxPower
Sets the CC1111 max transmit power  

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfXmitAsync
Asynchronous data send over Rf interface

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfSleep
Sleeps during x microseconds  

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfStartRfJamming
Sends a single msg to start frequency jamming 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

## gollumRfStopRfJamming
Sends a single msg to stop frequency jamming

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |