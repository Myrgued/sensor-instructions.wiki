previous page: [Zusammenbau der Komponenten (Montage-Einzelteile)](/Myrgued/sensor-instructions/wiki/Zusammenbau-der-Komponenten-(Montage-Einzelteile)) - nächste Seite: [Eintrag in die Datenbank](/Myrgued/sensor-instructions/wiki/Eintrag-in-unsere-Datenbank)  

[Für alle, die einen fertig programmierten Sensor haben](#per-wificonfig)  
[Für diejenigen, die ihre NodeMCU selber flashen](#im-software-sourcecode)  
[Löschen der Konfiguration](#löschen-der-konfiguration)  
[Ablaufschema der Konfiguration](#ablaufschema-der-konfiguration)

### WifiConfig
  
[PC / notebook (Windows)](#auf-pc--notebook-windows)  
[PC / notebook (MacOS)](#auf-pc--notebook-macos)  
[Mobile phone (Android)](#mit-dem-handy-android)  
  
If the PM sensor can not connect to the preconfigured WLAN, the sensor itself becomes the hotspot. The name of this hotspot is "Feinstaubsensor-chipID". The chipID (number on yellow post-it) should be recorded on this occasion, as this is necessary for the entry in the sensor database. With this hotspot, any WLAN-enabled device (tablet, mobile phone, ...) can connect.

#### PC / notebook (Windows)
For the configuration, the sensor should be located near the router in order for the WiFi to be detected safely. After configuration, the sensor should then remain active for about half an hour at this location, in order to be able to supply itself with any available updates.  
  
For configuration on PC / notebook with Windows please follow these steps:
* Open browser (if there is no internet connection, this sometimes blocks)
* Restart the PM sensor by briefly withdrawing and reinserting power supply
* Wait approx. 1 minute (sometimes sensor's start takes longer)
* Connect PC / notebook to the hotspot "Feinstaubsensor-chipID", wait until connection is established
* Browse http://192.168.4.1, configure the sensor, save configuration
  
#### PC / Notebook (MacOS)
As with Windows, the sensor should be close to the router so that WiFi is detected securely.
Carry out the following steps:
* Restart the PM sensor by briefly withdrawing and reinserting power supply
* Wait approx. 1 minute (sometimes sensor's start takes longer)
* Connect PC / notebook to the hotspot "Feinstaubsensor-chipID", wait until connection is established
* After a connection has been established, a window with the sensor's configuration page should automatically open. Configure the sensor, save configuration.
  
#### Mobile phone (Android)
For Android, like this:  
Über den Status Bar:  
![Android WLAN über Taskbar](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/WLAN%20Auswahl%201.png)  
  
Über Einstellungen -> WLAN  
![Android über Einstellungen->WLAN](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/WLAN%20Auswahl%202.png)  
  
Nach dem Verbinden mit dem WLAN kann die Konfigurationsseite im Browser über die Adresse http://192.168.4.1/ geöffnet werden. Es sollte die folgende Seite angezeigt werden, auf der auch noch einmal die Chip-ID erscheint (spätestens jetzt notieren für den Eintrag in der Datenbank):  
![Startseite WifiKonfig](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/Startbild%20WLAN%20Config.png)  

Nach dem Klick auf "Config Wifi" kann es einen Moment dauern (es wird nach verfügbaren Netzwerken gesucht) und es öffnet sich folgende Seite:  
![Konfiguration Sensor](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/Konfiguration%20Sensor.png)  

Dort können die Zugangsdaten für das WLAN eingetragen werden. Die restlichen Felder konfigurieren die eingebauten Sensoren und sollten nicht ausgefüllt werden müssen. Leere Felder behalten die vorkonfigurierten Standardwerte. Nach dem Speichern der Konfiguration verbindet sich der Sensor dann mit dem eingetragenen WLAN.
###  sinnvolle Voreinstellungen sind (mit SDS011 "der neue" und DHT Sensor):
1 "Senden an luftdaten.info (0/1) ?"<br>
1 "Senden an madavi.de (0/1) ?"<br>
0 "Seriell als CSV (0/1) ?"<br>
1 "DHT Sensor (0/1) ?"<br>
0 "PPD42NS Sensor (0/1) ?"<br>
1 "SDS Sensor (0/1) ?"<br>
0 "BMP Sensor (0/1) ?"<br>
1 "Auto-Update (0/1) ?"<br>
0 "Display (0/1) ?"<br>
3 "Debug output (0-5) ?"<br>
0 "Senden an eigene API (0/1)?"<br>


### Im Software-Sourcecode  
  
In der Datei ext_def.h können die Parameter für den WLAN-Zugang und die verwendeten Sensoren konfiguriert werden.  
Die Parameter-Bezeichnungen sollten eigentlich selbsterklärend sein.  
Voreingestellt ist:  
- Freifunk wird als WLAN-Zugang verwendet, dies sollte auf das eigene WLAN geändert werden, wenn Freifunk nicht verfügbar ist.  
- Gesendet werden die Daten an api.luftdaten.info (SEND2DUSTI)
- Ausgelesen wird der Feinstaubsensor SDS011 (SDS_READ) und der Temperatursensor DHT22 (DHT_READ)


### Löschen der Konfiguration  
  
Sollte die Konfiguration doch einmal zurückgesetzt werden müssen, folgende Schritte durchführen:  
  
I. Installation [ESP8266 filesystem uploader] (https://github.com/esp8266/arduino-esp8266fs-plugin)

* Download des Plugins von [https://github.com/esp8266/arduino-esp8266fs-plugin/releases/tag/0.2.0]
* Entpacken nach <home_dir>/Arduino/tools/ESP8266FS/tool/esp8266fs.jar), die Verzeichnisse unter Arduino müssen evtl. noch angelegt werden.
* Neustart Arduino IDE
* Unter dem Menüpunkt "Werkzeuge" sollte es jetzt einen Eintrag "ESP8266 Sketch Data upload" geben
  
  
II. Konfiguration löschen  
* Öffnen Sie den Sensor-Sketch, im entsprechenden Verzeichnis sollte sich kein Ordner data befinden, bzw. sollte der Ordner leer sein
* Unter "Werkzeuge" "ESP8266 Sketch Data upload" auswählen, die Meldung, daß keine Daten gefunden wurden, mit Ja/Yes bestätigen
* Die IDE sollte jetzt Daten auf den ESP8266 schreiben. Sollte eine Fehlermeldung erscheinen, den Vorgang wiederholen, evtl nochmals mit gedrücktem Flash-Button

### Ablaufschema der Konfiguration  
  
![Ablaufschema der Konfiguration](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/images/wificonfig/wificonfig_schema.png)

