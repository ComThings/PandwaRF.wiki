The following guidelines have been tested with Ubuntu 16.04 LTS on a physical machine.
We didn't test it on an Ubuntu image on a virtual machine running on Windows.

## Download PandwaRF custom RfCat version
To use RfCat with PandwaRF, you need to use our [custom RfCat version](https://github.com/ComThings/PandwaRF/tree/master/SW/rfcat).

## Enable USB on PandwaRF
Using PandwaRF Android application, connect to PandwaRF device in BLE.
In BUS Service tab, make sure the Enable USB switch is in ON position.

## Disconnect from BLE

## Unplug then re-plug USB in

## Check if PandwaRF is detected by Linux

Use **lsusb** to check if device is correcly enumerated:

    [2132|08:31:38] djamil@ComThingsDjam2:~/ism/droids/bitbucket/PandwaRF/SW/rfcat$ lsusb   
    Bus 002 Device 022: ID 1d50:60ff OpenMoko, Inc.
    Bus 002 Device 021: ID 1a40:0801 Terminus Technology Inc.
    Bus 002 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub

You shall see **1d50:60ff OpenMoko, Inc.** somewhere. PID:**60ff** is for PandwaRF.

If you don't see OpenMoko, then try **dmesg**:

    [2141|08:36:14] djamil@ComThingsDjam2:~/ism/droids/bitbucket/PandwaRF/SW/rfcat$ dmesg 
    [9590773.957862] usb 2-1.6.4: new full-speed USB device number 32 using ehci-pci
    [9590779.051822] usb 2-1.6.4: device descriptor read/64, error -110

If you see **device descriptor read/64, error -110**
then just reset the dongle while still connected to USB by pressing the PandwaRF reset button. This is an issue we will fix asap.

When everything works you should see:

    [2143|08:37:57] djamil@ComThingsDjam2:~/ism/droids/bitbucket/PandwaRF/SW/rfcat$ dmesg
    [9590888.844866] usb 2-1.6.4: device not accepting address 42, error -32             
    [9590889.205286] usb 2-1.6.4: new full-speed USB device number 44 using ehci-pci
    [9590889.314205] usb 2-1.6.4: not running at top speed; connect to a high speed hub
    [9590889.317081] usb 2-1.6.4: New USB device found, idVendor=1d50, idProduct=60ff
    [9590889.317086] usb 2-1.6.4: New USB device strings: Mfr=1, Product=2, SerialNumber=3
    [9590889.317089] usb 2-1.6.4: Product: GollumRF Hack Dongle
    [9590889.317091] usb 2-1.6.4: Manufacturer: ComThings
    [9590889.317094] usb 2-1.6.4: SerialNumber: 0824

## Have fun with RfCat
I recommend to not use use the setup.py to install rfcat, since you may want to have multiple rfcat versions on your PC.
Instead just run rfcat from the directory PandwaRF/SW/rfcat

### RfCat in research mode

    ./rfcat -r

Here is what you should get:

    [2131|08:27:38] djamil@ComThingsDjam2:~/ism/droids/bitbucket/PandwaRF/SW/rfcat$ ./rfcat -r
    'RfCat, the greatest thing since Frequency Hopping!'

    Research Mode: enjoy the raw power of rflib

    currently your environment has an object called "d" for dongle.  this is how 
    you interact with the rfcat dongle:
        >>> d.ping()
        >>> d.setFreq(433000000)
        >>> d.setMdmModulation(MOD_ASK_OOK)
        >>> d.makePktFLEN(250)
        >>> d.RFxmit("HALLO")
        >>> d.RFrecv()
        >>> print d.reprRadioConfig()

### RfCat Spectrum Analyser (SpecAn):
    ./rfcat -s -f 433e6 -c 25000 -n 51
    ./rfcat -s -f 868e6 -c 25000 -n 51
