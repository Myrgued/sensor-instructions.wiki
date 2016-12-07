previous page: [Assembly (individual parts)](/Myrgued/sensor-instructions/wiki/Zusammenbau-der-Komponenten-(Montage-Einzelteile)) - next page: [Database entry](/Myrgued/sensor-instructions/wiki/Database-entry)  

[Your sensor is programmed already?](#wificonfig)  
[You would like to flash the NodeMCU by yourself?](#source-code)  
[Delete configuration](#delete-configuration)  
[Configuration schema](#configuration-schema)

### WifiConfig
[PC / notebook (Windows)](#auf-pc--notebook-windows)  
[PC / notebook (MacOS)](#auf-pc--notebook-macos)  
[Mobile phone (Android)](#mit-dem-handy-android)  
  
If the PM sensor can not connect to the preconfigured Wi-Fi, the sensor itself becomes the hotspot. The name of this hotspot is "Feinstaubsensor-chipID". The chipID (number on yellow post-it) should be recorded on this occasion, as this is necessary for the entry in the sensor database. With this hotspot, any Wi-Fi-enabled device (tablet, mobile phone, ...) can connect.

#### PC / notebook (Windows)
For the configuration, the sensor should be located near the router in order for the Wi-Fi to be detected safely. After configuration, the sensor should then remain active for about half an hour at this location, in order to be able to supply itself with any available updates.  
  
For configuration on PC / notebook with Windows please follow these steps:
* Open browser (if there is no internet connection, this sometimes blocks)
* Restart the PM sensor by briefly withdrawing and reinserting power supply
* Wait approx. 1 minute (sometimes sensor's start takes longer)
* Connect PC / notebook to the hotspot "Feinstaubsensor-chipID", wait until connection is established
* Browse http://192.168.4.1, configure the sensor, save configuration
  
#### PC / Notebook (MacOS)
As with Windows, the sensor should be close to the router so that Wi-Fi is detected securely.
Carry out the following steps:
* Restart the PM sensor by briefly withdrawing and reinserting power supply
* Wait approx. 1 minute (sometimes sensor's start takes longer)
* Connect PC / notebook to the hotspot "Feinstaubsensor-chipID", wait until connection is established
* After a connection has been established, a window with the sensor's configuration page should automatically open. Configure the sensor, save configuration.
  
#### Mobile phone (Android)
Via status bar: <br>
![Android Wi-Fi via task bar](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/WLAN%20Auswahl%201.png)  
  
Settings -> Wi-Fi <br>
![Android via Settings -> Wi-Fi](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/WLAN%20Auswahl%202.png)  
  
After connecting to Wi-Fi, the configuration page in the browser can be opened via http://192.168.4.1/. You should see the following page, which also shows the chipID (record now for the entry in our data base): <br>
![WifiConfig](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/Startbild%20WLAN%20Config.png) 
 
After clicking "Config Wi-Fi" it may take a moment (searching for available networks), then the following page should be opened: <br>
![Configuration sensor](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/Konfiguration%20Sensor.png)  

The access data for the Wi-Fi can be entered there. The remaining fields configure the built-in sensors and should not be filled out. Empty fields retain the preconfigured default values. After saving the configuration, the sensor then connects to the entered Wi-Fi.

###  Recommended presets (with SDS011 and DHT sensors):
1 -- "Senden an luftdaten.info (0/1) ?" -- Send to luftdaten.info API? <br>
1 -- "Senden an madavi.de (0/1) ?" -- Send to madavi.de API? <br>
0 -- "Seriell als CSV (0/1) ?" -- Generate serial csv? <br>
1 -- "DHT Sensor (0/1) ?" <br>
0 -- "PPD42NS Sensor (0/1) ?" <br>
1 -- "SDS Sensor (0/1) ?"<br>
0 -- "BMP Sensor (0/1) ?"<br>
1 -- "Auto-Update (0/1) ?"<br>
0 -- "Display (0/1) ?"<br> -- Display installed? <br>
3 -- "Debug output (0-5) ?"<br>
0 -- "Senden an eigene API (0/1)?"<br> -- Send to your own API? <br>


### Source code
Parameters for Wi-Fi access as well as sensors can be configured in the ext_def.h file. Parameter names should actually be self-explanatory.

Default is:
- "Freifunk" is used as Wi-Fi access. This should be changed to your own Wi-Fi, if "Freifunk" is not available.
- The data are sent to api.luftdaten.info (SEND2DUSTI)
- Read PM sensor SDS011 (SDS_READ) and temperature sensor DHT22 (DHT_READ)


### Delete configuration
If the configuration has to be reset, please perform the following steps:

I. Installation [ESP8266 filesystem uploader] (https://github.com/esp8266/arduino-esp8266fs-plugin)
* Download plugin from https://github.com/esp8266/arduino-esp8266fs-plugin/releases/tag/0.2.0
* Extract to <home_dir>/Arduino/tools/ESP8266FS/tool/esp8266fs.jar, the directories under Arduino may have to be created.
* Restart the Arduino IDE
* If successful, you will find a new item in the menu: Tools -> ESP8266 Sketch Data upload
  
II. Delete configuration  
* Open sensor sketch, there should be no folder data in the corresponding directory, or the folder should be empty
* In the menu select Tools -> ESP8266 Sketch Data upload, confirm the message that no data was found (Yes / Yes)
* The IDE should now write data to the ESP8266. If an error message appears, repeat the process. If necessary, press the flash button again.

### Configuration schema
![Configuration's schema](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/wificonfig_schema.png)

