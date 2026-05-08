## Breakdown of Project Criteria
| Criteria      | Solution      |
| ------------- | ------------- |
| At least one sensor other than temperature or light, e.g. PIR (Passive Infrared), Distance, accelerometer, etc | Camera module will be used as sensor as per topic A, as well as accelerometer/gyroscope |
| At least one actuator, e.g. Servo, Speakers, VGA monitor | One servo will be used to rotate the camera node about the object |
| Use non-trivial wireless networking or IoT-based protocols (e.g. MQTT) with multiple nodes (including base) | MQTT will be used to communicate between the camera and the base nodes. |
| Use techniques/methods and non-trivial algorithms from lectures 1-9, e.g. Data Fusion, Machine Learning, IoT BlockChain, etc | Data Fusion will be used with a Kalman filter on the tunable angle used to take the photo to calculate the coordinates the photo was taken. Additionally multilateration and data fusion are both used in the calculations for the 3D reconstruction | 
| Use of a web dashboard and/or a non-trivial visualisation of sensor data as a PC/Mobile App. | The outputtes 3D mesh will be viewable in ta PC GUI, including locations the photos were taken from.| 