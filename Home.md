# Embedded 3D model reconstruction using Orbital Images
This project follows Topic: <b>A) Camera Topics</B><br>
## Project Statement
Using an esp32-CAM camera module, multiple photos in a $360\degree$ arc around a placed object will be taken and analysed, outputting a calculated 3D scan after all images have been recorded and processed.<br>
This will connect to the PC for visualisation and saving of the ```.obj``` file, where this could be printed or edited using 3D modelling software.
## Pipeline/Block Diagram
![pipeline](img/RPi4011Proj.drawio.png)
## Assumptions and Limitations
Due to requirements of the project, as much processing as possible should be done on board. 
To meet all criteria, this will be delegated as described in: [[Criteria-Breakdown]]
## Base Node
The base node will control the movement of the servo motor with the camera node attached, and will transfer the final results to the PC.
This will be done by writing to the servo using PWM, and then 
## Camera Node
The camera node will recieve and send packets to the Base node using the MQTT Protocol, sending camera packets after recieving a request for them.
### Firmware

