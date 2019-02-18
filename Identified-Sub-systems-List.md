Sl.no | Sub System name |
------|------------------
1     | Storage System |
2     | Drawing system |
3     | Sensing System  |


 ### Sub System 1 (storage system)

  | | Sub system 2 (drawing system) | Sub system 3 (sensing system) |
-------------------|--------------|--------------|
Energy Interaction |1|0|
Data Interaction  |0|1|
Material Interaction |1|0|
Spatial Interaction |1|0|

Explanation
1. Between subsystem 1 (storage system) and subsystem 2 (drawing system):
* There is a flow of electrical energy
* There is flow of rangoli powder between storage and drawing sub systems
* There is movement of roller(which itself has the rangoli powder stored) to draw rangoli

2. Between subsystem 1(storage system) and subsystem 3(sensing system):
* When the storage system(i.e. rangoli container) gets empty, it is sensed by the sensor and indicated to the user

### Sub system 2 (drawing system)

 | | Sub system 1 (storage system) | Sub system 3 (sensing system) |
--|--|--|
Energy Interaction |1|0|
Data Interaction   |0|1|
Material Interaction |1|0|
Spatial Interaction |1|0|

Explanation:
1. Between subsystem 2(drawing system) and subsystem 1(storage system):
* There is a flow of electrical energy
* There is flow of rangoli powder between storage and drawing sub systems
* There is movement of roller(which itself has the rangoli powder stored) to draw rangoli

2. Between subsystem 2(drawing system) and subsystem 3(sensing system):
* When the drawing is completed, it is sensed by the sensor and indicated to the user

### Sub system 3 (sensing system)

 | | Sub system 1 (storage system) | Sub system 2 (drawing system) |
-------------------|--------------|--------------|
Energy Interaction |0|0|
Data Interaction   |1|1|
Material Interaction |0|0|
Spatial Interaction |0|0|

Explanation:
1. Between subsystem 3(sensing system) and subsystem 1(storage system):
* When the storage system(i.e. rangoli container) gets empty, it is sensed by the sensor and indicated to the user

2. Between subsystem 3(sensing system) and subsystem 2(drawing system):
* When the drawing is completed, it is sensed by the sensor and indicated to the user

