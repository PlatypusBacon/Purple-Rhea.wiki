# Embedded 3D model reconstruction from multiple 2D images 
This project follows Topic: <b>A) Camera Topics</B><br>
## Project Statement
Using an esp32-CAM camera module, multiple photos in a $360\degree$ arc around a placed object will be taken and analysed, outputting a calculated 3D scan after all images have been recorded and processed.<br>
This will connect to the PC for visualisation and saving of the ```.obj``` file, where this could be printed or edited using 3D modelling software.
## Pipeline
![pipeline](img/4011overview.drawio.png)
## Assumptions and Limitations
Due to requirements of the project, as much processing as possible should be done on board. However due to memory capabilities of the seeed xiao (with 256KB fo RAM), This greatly limits the capability of the scan<br>
To meet all criteria, this will be delegated as described in: [[Criteria-Breakdown]]
## Base Node
The base node will control the movement of the servo motor with the camera node attached, and will transfer the final results to the PC.
## Camera Node
The camera node will recieve and send packets to the Base node, communicating when it is time to capture photos, and after the photos have been taken.
### Firmware

