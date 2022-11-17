# Opening the PandwaRF enclosure
You can access the buttons after opening the PandwaRF enclosure.
Use a coin or similar tool as shown in the picture below.

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_How_to_open_enclosure.jpg| alt=PandwaRF_How_to_open_enclosure.jpg]]


# Button position of PandwaRF V3

[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Big_Legend_buttons.jpg| alt=PandwaRF_Big_Legend_buttons.jpg]]

# Button position of PandwaRF V4
[[https://github.com/ComThings/PandwaRF/blob/master/resources/PandwaRF_Big_buttons_v4.jpg| alt=PandwaRF_Big_buttons_v4.jpg]]


| PandwaRF V3 | PandwaRF V4 | Short press | Long press (>2s)                                                  |
|-------------|-------------|-------------|-------------------------------------------------------------------|
| SW1         | Button 3    |             | Shutdown PandwaRF                                                 |
| SW2         | Button 1    |             | Whitelist bypass mode                                             |
| SW3         | Button 4    |             | Factory reset + Whitelist clear procedure                         |
| SW4         | Button 2    |             |                                                                   |
| SW5         |  ON/OFF     |  Reset      |                                                                   |


## Whitelist bypass mode
Temporarily turn off usage of the whitelist until next connection.
Pressing SW2 for 2s allows to connect to a phone which is not in whitelist. This is valid for a single connection. 
To be granted access to PandwaRF permanently, this phone must then bond.

## Reset to default settings (factory reset)
To reset PandwaRF HW settings to factory values:
- Press SW3 for 2s or
- Press SW3 and press/release SW5 reset at the same time

Factory reset will: 
* Delete all bonding information. This allows any phone to connect to PandwaRF.
* Disable Auto power off
* Stop autonomous action (brute force, etc...) (Rogue Pro/Rogue Gov only)
* Clear Alternative Advertizing Device name (Rogue Gov only)



  