At last, PandwaRF has an Android SDK.
The library is called _gollum_.
You can include this library module to your Android project and develop your own application to drive your PandwaRF.

# Installation
## 1. In your **project** build.gradle, add the Repo Read URL for PandwaRF Gollum Android Lib:
```
allprojects {
    repositories {
        ...
        maven {
            // Repo Read URL for PandwaRF Gollum Android Lib
            url "http://mymavenrepo.com/repo/l8uzsKQuWwYGByPmlbZ4/"
        }
    }
}
```

## 2. In your **application Module** build.gradle, provide the gradle dependency:
```
dependencies {
    ...
    compile 'com.comthings.pandwarf:gollum:0.7.1'
    ...
}
```

## 3. Usage
All PandwaRF methods are accessible using a singleton instance of GollumDongle class.

### Scan for PandwaRF devices
```
GollumDongle.getInstance(getActivity()).searchDevice(new ScannerListener() {
	@Override
	public void onSignalNewDevice(final ExtendedBluetoothDevice device) {
...
          GollumDongle.getInstance(getActivity()).openDevice(currentDevice, true, false, bleManagerCallbacks);
...
	}

	@Override
	public void onSignalUpdateDevice(ExtendedBluetoothDevice device) {
	}

	@Override
	public void onSignalEndScan(Exception e) {     
	}
});
```

### Stop scanning for PandwaRF devices
```
GollumDongle.getInstance(getActivity()).stopSearchDevice();
```

### Open PandwaRF connection
```
GollumDongle.getInstance(getActivity()).openDevice(currentDevice, true, false, bleManagerCallbacks);
```

### Close PandwaRF connection
```
GollumDongle.getInstance(getActivity()).closeDevice();
```

### Send data

```
GollumDongle.getInstance(getActivity()).txSetup(freq, mod, drate);
GollumDongle.getInstance(getActivity()).txSend(data.getBytes(), data.getBytes().length / 2, true);
```

### Receive data

```

```

### Spectrum Analyzer
```

```

### Brute Force
```

```



## 4. Check the API documentation

[PandwaRF API documentation can be found here.](https://comthings.github.io/PandwaRF/)

## 5. Check our Sample Android Applications

* [Spectrum Analyzer sample application](https://github.com/ComThings/PandwaRF/tree/master/SW/Android/SampleApps/SpectrumAnalyzer)
* [RX/TX sample application](https://github.com/ComThings/PandwaRF/tree/master/SW/Android/SampleApps/RxTx)
* [JavaScript sample application](https://github.com/ComThings/PandwaRF/tree/master/SW/Android/SampleApps/JavaScript)


