PandwaRF embeds the [[SpiderMonkey | https://developer.mozilla.org/fr/docs/SpiderMonkey]] JavaScript engine from Mozilla.
It is running on the Android host, in our PandwaRF Android application. 
You can access it using a dedicated page.

[![PandwaRF_Android_JavaScript.png](https://s6.postimg.org/olih3g9td/Pandwa_RF_Android_Java_Script.png)](https://postimg.org/image/y623qbz59/)

I emphasize again that SpiderMonkey engine runs on the host, you need to understand this to correctly use this feature.
Running on the host means:
* the script is hosted on the host (pleonasm)
* SpiderMonkey process the JavaScript file normally, so you have access to all JavaScript keywords, functions, etc...
* Each time SpiderMonkey find of [[these custom Gollum function |Developer-JavaScript-Functions-Mapping]], it calls the underlying gollumXXX() RF function (C language) still located on the host
* this gollumXXX() RF function is internally translated into a set of custom RF commands, send in BLE (or USB) to the PandwaRF dongle.
* PandwaRF receives this command, executes it, and may return a result or not.
* Note that the Gollum JavaScript functions are blocking functions, that will not return until completed
* The full loop, from Android to PandwaRF and back, can take several ms, so it is not well suited for realtime application. 


For example to do a Brute Force using JavaScript, you would need a big loop running on the host and sending RF data, then incrementing the data, then sending it again, etc... This would be particularily long and un-effective. This is why we developped dedicated native functions on the PandwaRF app. 
Doing the Brute Force entirely on the PandwaRF HW removes totally this loop bottleneck.


