next page: [Where to buy](/Myrgued/sensor-instructions/wiki/Where-to-buy)

# About this wiki
This is a translation of https://github.com/opendata-stuttgart/meta/wiki, a citizen science project located in Stuttgart, run by Stuttgart Open Knowledge Lab.


# Goal
The goal is to build up a sensor network for measuring particulate matter (PM10.0/2.5) in order to obtain a better data coverage of the environmental PM load. This DIY sensor is affordable, easy to assemble, and comes with a preconfigured firmware. Once activated, it sends measured values every 60 seconds to a server via "Freifunk" (https://freifunk.net/en/) or any other Wi-Fi. [Maps, graphics and csv of the sensor's data.](/Myrgued/sensor-instructions/wiki/Links-(graphics,-sensor-infos))


# Content 
* [Where to buy] (/Myrgued/sensor-instructions/wiki/Bezugsquellen-Einzelteile)  
* [Loading firmware] (/Myrgued/sensor-instructions/wiki/Firmware-einspielen)
* [Assembly (wiring)] (/Myrgued/sensor-instructions/wiki/Zusammenbau-der-Komponenten-(Schaltung))  
* [Assembly (individual parts)] (/Myrgued/sensor-instructions/wiki/Zusammenbau-der-Komponenten-(Montage-Einzelteile))
* [Sensor configuration] (/Myrgued/sensor-instructions/wiki/Konfiguration-der-Sensoren)
* [Data base entry] (/Myrgued/sensor-instructions/wiki/Eintrag-in-unsere-Datenbank)
* [Links (graphics, sensor infos)](/Myrgued/sensor-instructions/wiki/Links-(Grafiken,-Sensor-Infos))
* [APIs] (/Myrgued/sensor-instructions/wiki/APIs)
* [NodeMCU pin-outs v2, v3] (/Myrgued/sensor-instructions/wiki/Pinouts-NodeMCU-v2,-v3)
* [Data sheets, specifications] (/Myrgued/sensor-instructions/wiki/Datenbl%C3%A4tter-Spezifikationen)
* [Research studies] (/Myrgued/sensor-instructions/wiki/Studien)
* [Similar projects] (/Myrgued/sensor-instructions/wiki/%C3%A4hnliche-Projekte)


# Status
https://github.com/opendata-stuttgart/meta/issues


# Required electronics
* ESP8266 (WiFi, processor)  
* ~~PPD42NS (measuring particulate matter)~~  
* SDS011 (measuring particulate matter), replaces PPD42NS for higher accuracy 
* Power supply (micro-USB, power supply of mobile phone or battery)
* Voltage control (3.3V & 5V)
* Bits and pieces (wires, plugs, breadboard...)


# Optionally
* DHT22/SHTxx (temperature, humidity)
* BMP180 (barometric pressure, temperature, altitude)
* MQ135 (gas sensor for CO2 etc.)


# For programming
* FTDI (3.3V/5V, source: USB & serial)

