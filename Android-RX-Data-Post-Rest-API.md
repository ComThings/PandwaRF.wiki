You can send the captured RX data to your own server for processing.

When pushing captured data, the following formats are supported:
* ip
* ip:port
* http://hostUrl
* http://hostUrl:port
* http://ip:port
* https://hostUrl
* https://hostUrl:port
* https://ip:port


The content of the JSON data pushed is:

```
{
"nameOfGate": String const = "fromAPI",
"Frequency": Int,
"Modulation": Int,
"Data rate": Int,
"Repeat": String,
"Desired Payload": String,
"Captured Payload": String,
"Frame length": Int,
"Data": String,
"key_Size":Int
}
```