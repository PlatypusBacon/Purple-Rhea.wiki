# Embedded 3D model reconstruction using Orbital Images
This project follows Topic: <b>A) Camera Topics</B><br>
## Project Statement
Using an esp32-CAM camera module, multiple photos in a $360\degree$ arc around a placed object will be taken and analysed, outputting a calculated 3D scan after all images have been recorded and processed.<br>
This will connect to the PC for visualisation and saving of the ```.obj``` file, where this could be printed or edited using 3D modelling software.
## Pipeline/Block Diagram
![pipeline](img/RPi4011Proj.drawio.png)
## Assumptions and Limitations
### Platform
Due to requirements of the task, as much processing as possible should be done on board. The project will involve capturing 36 images (at $10\degree$ increments), storing these in memory, extracting features and mapping points. Therefore, processing and memory are both potential issues to the platform used, as this will require likely more than the XIAO-nrf52840 or the ESP32CAM alone. Therefore an alternate board was chosen for the base node to complete calcualtions, which was selected as the Raspberry Pi 3B+. The spec differences can be seen below:
|Platform        |Memory|Resolution (36 images at $10\degree$ steps)|
| ---------      | -----| ----      |
|XIAO-nrf52840   |256 KB|80x60(maybe possible) |
|Raspberry Pi 3B+|1 GB  |Large headroom, >1280×960   |
|M5 Core         |8 MB  |320×240      |

To explain the criteria met by this project, this is outlined here: [[Criteria-Breakdown]]
## Base Node
The base node will control the movement of the servo motor with the camera node attached, and will transfer the final results to the PC.
This will be done by writing to the servo using PWM, and then 
## Camera Node
The camera node will recieve and send packets to the Base node using the MQTT Protocol, sending camera packets after recieving a request for them.
### Firmware

