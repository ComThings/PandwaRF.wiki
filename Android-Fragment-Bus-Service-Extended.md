This is where you can have a minimum control on the Bus characteristic that PandwaRF uses internally to control its internal mess (non RF related).

[![PandwaRF_Android_Bus_Service_Extended.png](https://s6.postimg.org/cvisao241/Pandwa_RF_Android_Bus_Service_Extended.png)](https://postimg.org/image/77chjrxrh/)


You can switch on and off the LEDs. This can be usefull in case you have several phones connected to several PandwaRF and want to find out who's married with who. 
Useless otherwise since PandwaRF will reclaim (and obtain) [[control of the LEDs | Hardware-LEDs-Indication-State]] again as soon as you initiate an action from the smartphone.

You can also simulate a button push, exactly the same way as if you were pushing the physical button on the board.
Buttons must have been programmed using the [[Link to button | Android-Fragment-RX-TX#what-to-do-with-your-captured-data]].

# Bus Service drop down menu
Don't mess with that, you really don't need to.
Mainly because it will initiate the device self destruct mode.
