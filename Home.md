next page: [Bezugsquellen Einzelteile](/Myrgued/sensor-instructions/wiki/Bezugsquellen-Einzelteile)

# Citizen Science network for measuring particulate matter

Our goal is to build up a network for measuring particulate matter (pm 10.0 / 2.5). The DIY PM sensor sends its measured values to a central server via "Freifunk" or via any other WiFi, in order to obtain a better data coverage of the PM load of our environment. http://luftdaten.info/
  
# Content 

* [Bezugsquellen Einzelteile] (/Myrgued/sensor-instructions/wiki/Bezugsquellen-Einzelteile)  
* [Firmware einspielen] (/Myrgued/sensor-instructions/wiki/Firmware-einspielen)
* [Zusammenbau der Komponenten (Schaltung)] (/Myrgued/sensor-instructions/wiki/Zusammenbau-der-Komponenten-(Schaltung))  
* [Zusammenbau der Komponenten (Montage Einzelteile)] (/Myrgued/sensor-instructions/wiki/Zusammenbau-der-Komponenten-(Montage-Einzelteile))
* [sensor configuration] (/Myrgued/sensor-instructions/wiki/Konfiguration-der-Sensoren)
* [Eintrag in der Datenbank] (/Myrgued/sensor-instructions/wiki/Eintrag-in-unsere-Datenbank)
* [Links (Grafiken, Sensor-Infos)](/Myrgued/sensor-instructions/wiki/Links-(Grafiken,-Sensor-Infos))
* [APIs] (/Myrgued/sensor-instructions/wiki/APIs)
* [NodeMCU Pinouts v2, v3] (/Myrgued/sensor-instructions/wiki/Pinouts-NodeMCU-v2,-v3)
* [Datenblätter, Spezifikationen] (/Myrgued/sensor-instructions/wiki/Datenbl%C3%A4tter-Spezifikationen)
* [Studien] (/Myrgued/sensor-instructions/wiki/Studien)
* [ähnliche Projekte] (/Myrgued/sensor-instructions/wiki/%C3%A4hnliche-Projekte)

# Status

->  https://github.com/opendata-stuttgart/meta/issues

# Required electronics

* ESP8266 (WLAN, Prozessor)  
* ~~PPD42NS (Feinstaub messen)~~  
* SDS011 (Feinstaub messen), ersetzt PPD42NS da bessere Ergebnisse  
* Stromversorgung (MicroUSB/Handy-Netzteil oder Akku)
* Spannungsregelung (3.3V & 5V)
* Kleinkram (Käbelchen, Stecker, Lochrasterplatine, Breadboard, ...)

# Optionally

* DHT22/SHTxx o.ä. (Temperatur & Luftfeuchtigkeit)
* BMP180 (Luftdruck, Temperatur(?), Feuchtigkeit(?))
* MQ135 (Gas-Messung (CO2, etc))

# For programming

* FTDI (3.3V/5V Quelle aus USB + Serial)

