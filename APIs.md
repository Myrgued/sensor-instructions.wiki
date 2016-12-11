previous page: [Links (graphics, sensor infos)](/Myrgued/sensor-instructions/wiki/Links-(graphics,-sensor-infos)) - next page: [NodeMCU pin-outs v2, v3] (/Myrgued/sensor-instructions/wiki/NodeMCU-pin-outs-v2,-v3)  

### api.luftdaten.info (aka dusti.api) 
The API receives the sensor data and serves as basis for the graphical representation on http://opendata-stuttgart.github.io/feinstaub-map/. In addition, the data gained by the "public" sensors are exported once daily (around 8:00 a.m.) as CSV and made available at http://archive.luftdaten.info/.

### madavi-API
The API receives the sensor data and stores it in a CSV file (one file per sensor and day). Furthermore, the data are stored in a RoundRobin database and processed via RRDTools. An archive can be found at https://www.madavi.de/sensor/csvfiles.php, the graphical representation at https://www.madavi.de/sensor/graph.php.
