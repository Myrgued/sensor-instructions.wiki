previous page: [Loading the firmware] (/Myrgued/sensor-instructions/wiki/Loading-the-firmware) - next page: [Assembly (individual parts)] (/Myrgued/sensor-instructions/wiki/Assembly-(individual-parts)) 
##
 
## Important: If SDS011 is used, you have to install the firmware before assembling!
For assembling the individual components, Dupont wires with a length of approx. 20 cm are recommended (see ordering list).
 
Apparently, the originally delivered firmware switches to one of the pins D1 or D2 5V, which can cause damage to the SDS011.
  
![Diagram SDS011 and DHT22](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/files/nodemcu-v3-schaltplan-sds011.jpg)

Optionally (works better): DHT22-pin1 (+) also to 5V (VU to ESP), e.g. with double male Dupont wire on VU Dupont socket rear (next to the wire, it's tight and thus can be difficult).

### Connecting SDS011  
Pins are numbered from RIGHT to LEFT, when connecting, make sure, that wires are really plugged into the pins, since most Dupont wires also fit in between:<br>
SDS011 Pin 1 -> Pin D1 / GPIO5  
SDS011 Pin 2 -> Pin D2 / GPIO4  
SDS011 Pin 3 -> GND  
SDS011 Pin 4 -> unused  
SDS011 Pin 5 -> VU (NodeMCU v3) / VIN (NodeMCU v2)  
SDS011 Pin 6 -> unused  
SDS011 Pin 7 -> unused  
  
### Connecting DHT22  
Pins are numbered from LEFT to RIGHT, front is the "grid":<br>
DHT22 Pin 1 -> Pin 3V3 (3.3V)  
DHT22 Pin 2 -> Pin D7 (GPIO13)  
DHT22 Pin 3 -> unused  
DHT22 Pin 4 -> Pin GND  
  
![Diagram PPD42NS and DHT22](https://raw.githubusercontent.com/opendata-stuttgart/meta/master/files/nodemcu-v3-schaltplan.jpg)  

### Connecting PPD42NS  
Pins are numbered from RIGHT to LEFT:<br> 
PPD42NS Pin 1 => GND  
PPD42NS Pin 2 => Pin D5 /GPIO14  
PPD42NS Pin 3 => VU (NodeMCU v3) / VIN (NodeMCU v2)  
PPD42NS Pin 4 => Pin D6 / GPIO12  
PPD42NS Pin 5 => unused  
  
### Assembly in the pipe 

Installation NodeMCU:
The NodeMCU is mounted in one of the vertical parts of the tube. The two holes required for this are located on the (imagined / planned) rear side, the distance corresponds to the distance between the mounting holes of the NodeMCU. From below, the two holes should be about 2-3 cm more than the length of the NodeMCU. Thus, the NodeMCU for connecting the USB cable / power supply is still easily accessible. The NodeMCU should then be attached with the pins to the tube center via cable ties.
  
  
Version SDS011:  
  
  
Version PPD42NS:  
When mounting in the tube, make sure that the PPD42NS is as vertical as possible during operation. This is the only way to achieve a maximum airflow through the PPD42NS. For our hitherto assembled devices, this was fixed in the horizontal part with a narrow (3.2mm) cable tie through two holes. The two holes are located at the center about 2 cm apart.
  
After mounting NodeMCU and sensor, the bores and cable ties should be fixed with gaffa tape / fabric tape as much as possible watertight.
  
If the temperature sensor is also installed, it can simply be placed upside down in the tube. The Dupont wires are usually strong enough to hold the sensor up.
  
### Connecting the I2C hardware (air pressure sensor BMP180, display...)
The firmware can read I2C hardware connected as follows: 
Vcc => 3V3  
Gnd => GND  
SDA => D3  
SCL => D4  

The I2C hardware must be 3.3V rated. Currently the connection of an air pressure sensor BMP180 and displays with SSD1306 driver are provided by the firmware. Further sensors may be integrated. 
