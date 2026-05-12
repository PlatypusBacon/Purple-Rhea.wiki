# Embedded 3D model reconstruction using Orbital Images: **Purple-Rhea**
This project follows Topic: <b>A) Camera Topics</B><br>
## Team Members and Roles

### Tyler Bergman (47434589)
I will be responsible for creating firmware for base node, and structuring communications between the nodes. This will involve the definition of structures to store the data for calculations and signalling between the ndoes, and then the full processing pipeline on the base node ([Pipeline]). This will ultimately be sent to the PC.


### Ben Yin (47434851)
I will be responsible for designing and building the mechanical turntable rig used to rotate the object being scanned. I will also implement a Kalman filter on the XIAO to fuse accelerometer and gyroscope data, providing accurate positional estimates of the camera at the moment each photo is captured.


### Jiaming Guan (47484333)
Role description here.

Steps
1. Take photo from esp cam with signal from mqtt from base. then send.
2. Feature extract from the photo
3. Rotate the camera/base 360 deg in set increments
4. Pc Side 

Jiaming's role in this project is the image acquisition subsystem of the project. This is reponsible for reliably capturing and transmitting sets of images that is used for forming the foundation of the 3D reconstruction pipeline. The ESP32-C3 CAM module serves as the imaging unit, which takes a photo when a message is received through an MQTT message, published by the base node. When receiving the trigger signal over Wi-Fi, the image captures an image (containing the degrees) and transmits it back to the base node in JPEG back for processing. The ESP32-C3 CAM module involves capturing 36 images at $10\degree$ increments. His other role in this project involves constructing the PC side, which is the pc visualisation interface for reviewing and saving the reconstructed model that can be interacted with.

- PC visualisation interface for reviewing and saving the reconstructed model
- Project documentation including firmware source, wiring diagrams, and user guide

## Project Statement
The purpose of this project is to use an ESP32-CAM camera module that is mounted on a servo-driven rig to take multiple photos in a full $360\degree$ arc of a stationary object. The servo rotates at different angular intervals to ensure that there is enough coverage of the object for image processing. 

The captured images are then processed on a Raspberry Pi Model B+ using OpenCV for preprocessing and feature extraction, before being passed through machine learning techniques that reconstructs a 3D model from the 2D image set. The resulting model is exported as an .obj file, which is ready for visualisation and can be edited using 3D modelling software. 

## Progress 
[[progress]]

## Pipeline/Block Diagram
![pipeline](img/RPi4011Proj.drawio.png)
## Equipment
- **Raspberry Pi 3B+:** Processes images captured by the ESP32-CAM to generate a 3D mesh.
- **ESP32-CAM:** Captures images and transmits them to the base station for processing.
- **360° Servo:** Rotates the camera to capture the subject from multiple angles.

## Deliverables
- Functional ESP32-CAM node capturing images on command via MQTT
- Servo-driven orbital rig completing a full 360° sweep around a subject
- On-board image processing pipeline on the Raspberry Pi 3B+ producing a 3D mesh
- Exported `.obj` file viewable and editable in standard 3D software (e.g. Blender, MeshLab)
- PC visualisation interface for reviewing and saving the reconstructed model
- Project documentation including firmware source, wiring diagrams, and user guide

## Key Performance Indicators
- **Image capture reliability:** 100% of requested frames successfully captured and transmitted via MQTT
- **Sweep coverage:** Evenly spaced images across the 360° arc
- **Reconstruction accuracy:** Generated mesh visually recognisable as the scanned subject
- **End-to-end processing time:** Full pipeline (capture, transfer, reconstruction, export) completed for an object
- **Mesh quality:** Output `.obj` file imports without errors into standard 3D tools
- **System uptime:** Completes a full scan cycle without requiring manual intervention or reset

## Pipeline
![pipeline](img/4011overview.drawio.png)
## Assumptions and Limitations
### Platform
Due to requirements of the task, as much processing as possible should be done on board. The project will involve capturing 36 images (at $10\degree$ increments), storing these in memory, extracting features and mapping points. Therefore, processing and memory are both potential issues to the platform used, as this will require likely more than the XIAO-nrf52840 or the ESP32CAM alone. Therefore an alternate board was chosen for the base node to complete calcualtions, which was selected as the Raspberry Pi 3B+. The spec differences can be seen below:
|Platform        |Memory|Resolution (36 images at $10\degree$ steps)|
| ---------      | -----| ----      |
|XIAO-nrf52840   |256 KB|80x60(maybe possible) |
|Raspberry Pi 3B+|1 GB  |Large headroom > 1280×960   |
|M5 Core         |8 MB  |320×240      |
### Criteria
To explain the criteria met by this project, this is outlined here: [[Criteria-Breakdown]]
## Base Node
The base node will control the movement of the servo motor with the camera node attached, calculate the 3D mesh and transfer the final results to the PC.<br>
As discussed, the best candidate for this node's platform is the Raspberry Pi 3B+, which allows for greater resolution images and superior accuracy.
### Pipeline
This will be done in the following steps:
1. Signalling communication with the Camera node to take a photo
2. Storage structuring to handle 36 photos and locations
3. Control of servo
4. Recieving of photos and locations over MQTT
5. send structure to PC for display
### Structure

## Camera Node
The camera node will recieve and send packets to the Base node using the MQTT Protocol, sending camera packets after recieving a request for them.
### Pipeline
1. Recieves signal from base node to take photo
2. Implement firmware to capture photo using ESP32-CAM
3. initialisation and reading from gyroscope and accelerometer
4. Kalman filter calculation of location from sensor readings
5. Structure to send to base node matching base node storage structure (in different language)
### Firmware
## Wireless Network Communications
The non-trivial wireless communication that will be used is MQTT. This involves communication between devices classified as a MQTT Broker or an MQTT Client.<br>
an MQTT Client connects to an MQTT Broker, and can be a publisher/subscriber, where a publisher sends messages and a subscriber recieves messages.<br><br>
![MQTT Connection](img/MQTTConnect.drawio.png)
<br><br>
These messages are structured as 2+ bytes:<br>
![MQTT Packet Structure](img/MQTTPacket.drawio.png)
<br>
For this project, the Camera node will be setup as an MQTT Client that is both a publisher and a subscriber, where it sends photo packets and recieves signals to take a photo to/from the base node.<br>
The base node will therefore be the MQTT Broker the Camera node communicates with.
<br><br>
![alt text](img/MQTTComms.drawio.png)

## Sensor Integration

### Camera (OV2640 - ESP32-CAM)

The ESP32-CAM module uses an OV2640 image sensor connected via the DVP parallel interface, capturing JPEG-compressed frames at up to 1280x960. The base node (Raspberry Pi 3B+) sends an MQTT capture request over Wi-Fi, and the ESP32-CAM responds by capturing and publishing a single frame. This repeats at each 10° servo increment, producing 36 images per 360° sweep, which are then fed into the OpenCV preprocessing and 3D reconstruction pipeline on the Raspberry Pi.

### Accelerometer & Gyroscope (XIAO-nRF52840)

The XIAO-nRF52840 IMU is mounted on the camera rig and sampled at each servo step to determine the camera's position and orientation at the moment of capture. The accelerometer and gyroscope data are fused using a complementary filter to produce a stable orientation estimate (roll, pitch, yaw). This positional metadata is transmitted alongside each captured image to the Raspberry Pi base node, where it is used to map each photo to its corresponding viewpoint during 3D reconstruction.



## DIKW Pyramid
![Pyramid](img/dikw_pyramid.png)
