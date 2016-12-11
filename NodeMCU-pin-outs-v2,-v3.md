previous page: [APIs] (/Myrgued/sensor-instructions/wiki/APIs) - next page: [Data sheets, specifications] (/Myrgued/sensor-instructions/wiki/Data-sheets,-specifications)
##
**Supplement:**<br>
For the NodeMCUs v3, VIN is actually an input. The NodeMCU can be supplied with 5V. It is no longer possible to write the USB port's voltage, as it was with version 2. For our project, the sensor's 5V line (PPD42NS or SDS011) has to be connected to VU (next to soldered ESP8266).

# NodeMCU v2  
![Pin-out NodeMCU v2](/opendata-stuttgart/meta/raw/master/files/esp8266-nodemcu-dev-kit-v2-pins.jpg)  
  
# NodeMCU v3
I just realized, that all my LoLin boards (NodeMCU v3) are broken: they don't provide 5V to VIN, but something between 0.5V and 1.5V. "Ver 0.1" is written on the broken ones, which come with ch34dg usb2serial chips (ch341-uart converter) and are slightly larger than the v2 boards.

With these boards take VU (V USB) for 5 volts.

![Pin-out NodeMCU v3](/opendata-stuttgart/meta/raw/master/files/esp8266-nodemcu-dev-kit-v3-pins.jpg)  
  
