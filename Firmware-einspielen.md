
(/ Myrgued / sensor-instructions / wiki / Reference Source Items) - next page: [Myrgued / sensor-instructions / wiki / Assembling Components Circuit))

## Installing firmware and deleting configuration
  
Variant 1:
* Download and install Arduino IDE at https://www.arduino.cc/en/Main/Software.
* Install extension for ESP8266. Instructions at https://github.com/esp8266/Arduino.
* The files of the firmware version to be installed (currently: https://github.com/opendata-stuttgart/sensors-software/tree/master/esp8266-arduino/ppd42ns-wificonfig-ppd-sds-dht) Copy the directory. Caution, Github first displays an HTML version in the browser. First, click on "Raw" in the top right above the source code, then save the result.
* Install all libraries listed in Readme.md, paying attention to the specified versions.
* Customize the ext_def.h to your own requirements (Wi-Fi settings, sensors, where to put the data...)
* After restarting the IDE, the INO file should be uploaded to the NodeMCU without error.

Variant 2:
* Install the Arduino IDE and enhancement for ESP8266 as above.
* Download the firmware version of <https://www.madavi.de/sensor/update/data/latest.bin>  
* Open the command line (Windows) or a terminal (Linux / MacOS)
* Windows:% USERPROFILE% \ AppData \ Local \ Arduino15 \ packages \ esp8266 \ tools \ esptool \ 0.4.8 \ esptool.exe -vv -cd nodemcu -cb 57600 -ca 0x00000 -cp COM11 -cf _path_to_downloaded_firmwarefile_ (the port behind ' -cp 'must be adapted if necessary)
* Linux / MacOS: ~ / Library / Arduino15 / packages / esp8266 / tools / esptool / 0.4.8 / esptool -vd -cd nodemcu -cb 57600 -ca 0x00000 -cp /dev/cu.wchusbserial1410 -cf _path_to_downloaded_firmwarefile_ (the port behind '-cp' must be adjusted if necessary). For Linux (MacOS untested, possibly with path matching), there is a script in [sensors-software / utils / flash /] (https://github.com/opendata-stuttgart/sensors-software/tree/master/utils/flash ), Which can also delete the configuration (see below).

* The appropriate port is learned, for example, by connecting the NodeMCU to the desired port and then starting the Arduino IDE. Under 'Tools -> Port' the available port can be seen, usually the port with the NodeMCU is quite easy to recognize. Then close the IDE again because otherwise this port is blocked.

Deleting the configuration:
  
Variant 1:

Via the Arduino IDE, the stored configuration can be deleted with the plugin ["ESP8266 Sketch data upload"] (https://github.com/esp8266/arduino-esp8266fs-plugin). Install the plugin according to instructions. When you run the plugin, a message stating that the data directory is empty and whether you want to upload an empty SPIFFS image. Answer this message with "Yes". The upload of the 3 MB can then take some time. When the upload is finished, the NodeMCU can be restarted.
  
Variant 2:
  
The procedure corresponds to variant 2 of the firmware import. As a "firmware" file, the file [ppd42ns-wificonfig-ppd-sds-dht.spiffs.bin] (https://github.com/opendata-stuttgart/sensors-software/raw/master/esp8266-arduino/ppd42ns- Wificonfig-ppd-sds-dht / ppd42ns-wificonfig-ppd-sds-dht.spiffs.bin). The call of the esptool must then be changed to "-ca 0x00000" to "-ca 0x100000" and the path to the "firmware" file to the downloaded download. Implemented in (Linux / bash-) script under [sensors-software / utils / flash /] (https://github.com/opendata-stuttgart/sensors-software/tree/master/utils/flash).