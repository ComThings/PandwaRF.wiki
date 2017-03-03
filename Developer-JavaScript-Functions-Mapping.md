
| JavaScript Function                     | Description                           |
|-----------------------------------------|---------------------------------------|
| [[ gollumRfResetRadioChip | Developer-JavaScript-Functions-Mapping#gollumrfresetradiochip]]               |  SW reset of CC1111|
| [[ gollumRfSetFrequency | Developer-JavaScript-Functions-Mapping#gollumrfsetfrequency]]                   |  programs a frequency into CC1111|
| [[ gollumRfSetRfConfigPredefined | Developer-JavaScript-Functions-Mapping#gollumrfsetrfconfigpredefined]] |  programs the full list of RF parameter in 1 step, using a	predefined RF configuration|
| [[ gollumRfSetOutputPower | Developer-JavaScript-Functions-Mapping#gollumrfsetoutputpower]]               |  Sets the CC1111 output power         |
| [[ gollumRfSetBitRate | Developer-JavaScript-Functions-Mapping#gollumrfsetbitrate]]                       |  Sets the CC1111 Data Rate             |
| [[ gollumRfSetModulation | Developer-JavaScript-Functions-Mapping#gollumrfsetmodulation]]                 |  Sets the CC1111 Modulation           |
| [[ gollumRfSetFilterBandwidth | Developer-JavaScript-Functions-Mapping#gollumrfsetfilterbandwidth]]       |  Sets the CC1111 RX filter bandwidth     |
| [[ gollumRfSend0 | Developer-JavaScript-Functions-Mapping#gollumrfsend0]]                                 |  Sends a data 0 (disabled)                   |
| [[ gollumRfSend1 | Developer-JavaScript-Functions-Mapping#gollumrfsend1]]                                 |  Sends a data 1 (disabled)                        |
| [[ gollumRfSendByte | Developer-JavaScript-Functions-Mapping#gollumrfsendbyte]]                           |  Sends a data byte                |
| [[ gollumRfSendStream | Developer-JavaScript-Functions-Mapping#gollumrfsendstream]]                       |  sends an array of data to the CC11xx              |
| [[ gollumRfDelay | Developer-JavaScript-Functions-Mapping#gollumrfdelay]]                                 |  disabled                    |
| [[ gollumRfTxFlush | Developer-JavaScript-Functions-Mapping#gollumrftxflush]]                             |  flushes the TX FIFO                 |
| [[ gollumRfSetLed | Developer-JavaScript-Functions-Mapping#gollumrfsetled]]                               |  sets the led                   |
| [[ gollumRfCC1111Sleep | Developer-JavaScript-Functions-Mapping#gollumrfcc1111sleep]]                     |  sends a sleep command to the CC1111             |
| [[ gollumRfGetBuildType | Developer-JavaScript-Functions-Mapping#gollumrfgetbuildtype]]                   |  return the build type of the dongle           |
| [[ gollumRfPing | Developer-JavaScript-Functions-Mapping#gollumrfping]]                                   |  sends a ping in order to get an alive response                     |
| [[ gollumPrint | Developer-JavaScript-Functions-Mapping#gollumprint]]                                     |  Prints a string to the output console             |
| [[ gollumRfRxStop | Developer-JavaScript-Functions-Mapping#gollumrfrxstop]]                               |  stops RX data reception                  |
| [[ gollumRfRxSetup | Developer-JavaScript-Functions-Mapping#gollumrfrxsetup]]                             |  Configures RX                 |
| [[ gollumRfTxSend | Developer-JavaScript-Functions-Mapping#gollumrftxsend]]                               |  Send Tx message over radio interface                  |
| [[ gollumGetCC1111RfRegisters | Developer-JavaScript-Functions-Mapping#gollumgetcc1111rfregisters]]       |  Returns the namses and values of cc1111 registers  |
| [[ gollumRfRegisterRead | Developer-JavaScript-Functions-Mapping#gollumrfregisterread]]                   |  read the radio registers starting at addr (first setting RF state to IDLE, then returning to RX/TX)            |
| [[ gollumRfRegisterWrite | Developer-JavaScript-Functions-Mapping#gollumrfregisterwrite]]                 |  set the radio register 'addr' to 'data' (first setting RF state to IDLE, then returning to RX/TX)           |
| [[ gollumRfTxSetup | Developer-JavaScript-Functions-Mapping#gollumrftxsetup]]                             |  Config radio before sending Tx message over radio interface                 |
| [[ gollumRfRxListen | Developer-JavaScript-Functions-Mapping#gollumrfrxlisten]]                           |  Allocates memory, and fills the given buffer with radio data                |
| [[ gollumRfSetupConfig | Developer-JavaScript-Functions-Mapping#gollumrfsetupconfig]]                     |  Init CC1111 configuration structure             |
| [[ gollumRfInitDongle | Developer-JavaScript-Functions-Mapping#gollumrfinitdongle]]                       |  CC1111 init functions              |
| [[ gollumRfSetMaxPower | Developer-JavaScript-Functions-Mapping#gollumrfsetmaxpower]]                     |  Sets the CC1111 max transmit power            |
| [[ gollumRfXmitAsync | Developer-JavaScript-Functions-Mapping#gollumrfxmitasync]]                         |  Asynchronous data send over Rf interface               |
| [[ gollumRfSleep | Developer-JavaScript-Functions-Mapping#gollumrfsleep]]                                 |  Sleeps during x microseconds                    |
| [[ gollumRfStartRfJamming | Developer-JavaScript-Functions-Mapping#gollumrfstartrfjamming]]               |  Sends a single msg to start frequency jamming         |
| [[ gollumRfStopRfJamming | Developer-JavaScript-Functions-Mapping#gollumrfstoprfjamming]]                 |  Sends a single msg to stop frequency jamming          |


-------

## gollumRfResetRadioChip
SW reset of CC1111
 
| Parameter | Type | Role |
|--------------|------|------|
| None       | -  | - |

| Return value | Type | Role |
|--------------|------|------|
| None       | -  | - |

Usage:  
```
gollumRfResetRadioChip();     
```

-------

## gollumRfSetFrequency
programs a frequency into CC1111

| Parameters | Type | Role |
|------------|------|------|
| freq      | unsigned int  | Frequency in Hz |


| Return value | Type | Role |
|--------------|------|------|
| None       | -  | - |


Usage:  
```
gollumRfSetFrequency(435000000);
```

-------

## gollumRfSetRfConfigPredefined
programs the full list of RF parameter in 1 step, using a predefined RF configuration

| Parameters | Type | Role |
|------------|------|------|
| configId      | unsigned int  | Id of the predefined RF configuration to use |

| Return value | Type | Role |
|--------------|------|------|
| None       | -  | - |


Usage:  
```
gollumRfSetRfConfigPredefined(0);
```

-------

## gollumRfSetOutputPower
Sets the CC1111 output power

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfSetOutputPower(10);
```

-------

## gollumRfSetBitRate
Sets the CC1111 Data Rate

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfSetBitRate(2500);
```

-------

## gollumRfSetModulation
Sets the CC1111 Modulation

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
  //MOD_2FSK = 0x00
  //MOD_4FSK = 0x40
  //MOD_GFSK = 0x10
  //MOD_ASK_OOK = 0x30
  //MOD_MSK = 0x70
  gollumRfSetModulation(0x30);
```

-------

## gollumRfSetFilterBandwidth
Sets the CC1111 RX filter bandwidth

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfSetFilterBandwidth(90);
```

-------

## gollumRfSend0
Sends a data 0 (disabled)   

| Parameters | Type | Role |
|------------|------|------|
| duration      | int  | duration of the data (us) |


| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```

```

-------

## gollumRfSend1
Sends a data 1 (disabled)   

| Parameters | Type | Role |
|------------|------|------|
| duration      | int  | duration of the data (us) |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```

```

-------

## gollumRfSendByte
Sends a data byte    

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```

```

-------

## gollumRfSendStream
sends an array of data to the CC11xx

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfSendStream("test");
```

-------

## gollumRfDelay
disabled

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfDelay(100);
```

-------

## gollumRfTxFlush
flushes the TX FIFO 

| Parameter | Type | Role |
|--------------|------|------|
| None       | -  | - |  

| Return value | Type | Role |
|--------------|------|------|
| None       | -  | - |
  
Usage:  
```
gollumRfTxFlush();
```

-------

## gollumRfSetLed
sets the led    

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfSetLed(2, 1); // Set LED 2 to ON
```

-------

## gollumRfCC1111Sleep
sends a sleep command to the CC1111          

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfCC1111Sleep(3); // Enters PM mode 3
```

-------

## gollumRfGetBuildType
Return the build type of the dongle 

| Parameter | Type | Role |
|--------------|------|------|
| None       | -  | - |  

| Return value | Type | Role |
|--------------|------|------|
| BuildType       | String  | build type of the dongle |

Usage:  
```
gollumPrint("Build type is: " + gollumRfGetBuildType());
```

-------

## gollumRfPing
sends a ping in order to get an alive response    

| Parameter | Type | Role |
|--------------|------|------|
| None       | -  | - |  

| Return value | Type | Role |
|--------------|------|------|
| None       | -  | - |
  
Usage:  
```
gollumRfPing();
```

-------

## gollumPrint
Prints a string to the output console 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
var a = gollumRfGetBuildType();

	gollumPrint("Build version is: " + a);
```

-------

## gollumRfRxStop
stops RX data reception 

| Parameter | Type | Role |
|--------------|------|------|
| None       | -  | - |  

| Return value | Type | Role |
|--------------|------|------|
| None       | -  | - |
  
Usage:  
```
gollumRfRxStop();
```

-------

## gollumRfRxSetup
Configures RX

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfRxSetup(433913879, 0, 3200, 50);
```

-------

## gollumRfTxSend
Send Tx message over radio interface   

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
  var string = "\x88\x8e\x88";
  var size = 20;
  var freq = 433920000;
  var mod = 0x30;
  var drate = 3200;

  gollumRfTxSetup(freq, mod, drate);

  gollumRfTxSend("" + string);
```

-------

## gollumGetCC1111RfRegisters
Returns the names and values of cc1111 registers  

| Parameter | Type | Role |
|--------------|------|------|
| None       | -  | - |  

| Return value | Type | Role |
|--------------|------|------|
| data[0]       | String[]  | Register Names |
| data[1]       | String[]  | Register Values |

Usage:                
```
var values, names, i;
var res = gollumGetCC1111RfRegisters();
names = res[0];
values = res[1];
for (i = 0; i < names.length; i++) {
  gollumPrint("" + names[i] + " - " + values[i]);
}
```

-------

## gollumRfRegisterRead
read the radio registers starting at addr (first setting RF state to IDLE, then returning to RX/TX)            

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| Object array       | Object array  | object containing the data read |


Usage:  
```
  var s = gollumRfRegisterRead(0xDF01, 5); // we start to read registers a "0xDF01",
                                           // and we finally read 5 registers
  var i;
  for(i = 0; i < s.length; i++){
    gollumPrint("Value read - "+ s[i].toString(16));
  }
```

-------

## gollumRfRegisterWrite
set the radio register 'addr' to 'data' (first setting RF state to IDLE, then returning to RX/TX)           

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
  gollumPrint("---------- Before writting registers --------- ");
  var before =
      gollumRfRegisterRead(0xDF01, 5); // we start to read registers a "0xDF01",
                                       // and we finally read 5 registers

  for (var z = 0; z < before.length; z++) {
    gollumPrint("Value read - " + before[z].toString(16));
  }

  var values = [ 0xAB, 0xEF, 0xFF ]; // values in hexa

  gollumRfRegisterWrite(values, 0xDF01); // we start to write a value at
                                         // register which has address "0xDF01",
                                         // We write in 3 registers

  gollumPrint("---------- After writting registers --------- ");
  var after =
      gollumRfRegisterRead(0xDF01, 5); // we start to read registers a "0xDF01",
                                       // and we finally read 5 registers

  for (var i = 0; i < after.length; i++) {
    gollumPrint("Value read - " + after[i].toString(16));
  }
```

-------

## gollumRfTxSetup
Config radio before sending Tx message over radio interface

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfTxSetup(433913879, 0, 3200);
```

-------

## gollumRfRxListen
Allocates memory, and fills the given buffer with radio data 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```    
data = gollumRfRxListen(100); // 100 is the size to allocate to the buffer
```

-------

## gollumRfSetupConfig
Init CC1111 configuration structure 

| Parameter | Type | Role |
|--------------|------|------|
| None       | -  | - |  

| Return value | Type | Role |
|--------------|------|------|
| None       | -  | - |
  
Usage:  
```
gollumRfSetupConfig();
```

-------

## gollumRfInitDongle
CC1111 init functions      

| Parameter | Type | Role |
|--------------|------|------|
| None       | -  | - |  

| Return value | Type | Role |
|--------------|------|------|
| None       | -  | - |
  
Usage:  
```
gollumRfInitDongle();
```

-------

## gollumRfSetMaxPower
Sets the CC1111 max transmit power  

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
gollumRfSetMaxPower(0);
```

-------

## gollumRfXmitAsync
Asynchronous data send over Rf interface

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```

```

-------

## gollumRfSleep
Sleeps during x microseconds  

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```

```

-------

## gollumRfStartRfJamming
Sends a single msg to start frequency jamming 

| Parameters | Type | Role |
|------------|------|------|
| AAAAA      | ZZZ  | EEEE |
| aaa        | ddd  | fff  |

| Return value | Type | Role |
|--------------|------|------|
| RRRRR       | TTTTTT  | RTRTRTRT |


Usage:  
```
 var baseFreq = 434000000;
 var rate = 25449;
 var mod = 0x30;

 gollumPrint("-- Start RF jamming --");
 gollumRfStartRfJamming(baseFreq, rate, mod);

 gollumRfSleep(6000000); // in microseconds

 gollumRfStopRfJamming();
 gollumPrint("-- Stop RF jamming --");
```

-------

## gollumRfStopRfJamming
Sends a single msg to stop frequency jamming

| Parameter | Type | Role |
|--------------|------|------|
| None       | -  | - |  

| Return value | Type | Role |
|--------------|------|------|
| None       | -  | - |
  
Usage:  
```
 var baseFreq = 434000000;
 var rate = 25449;
 var mod = 0x30;

 gollumPrint("-- Start RF jamming --");
 gollumRfStartRfJamming(baseFreq, rate, mod);

 gollumRfSleep(6000000); // in microseconds

 gollumRfStopRfJamming();
 gollumPrint("-- Stop RF jamming --");
```

-------