# Embedded 3D model reconstruction using Orbital Images: **Purple-Rhea**
This project follows Topic: <b>A) Camera Topics</B><br>
## Team Members and Roles

### Tyler Bergman (47434589)
I will be responsible for creating firmware for base node, and structuring communications between the nodes. This will involve the definition of structures to store the data for calculations and signalling between the ndoes, and then the full processing pipeline on the base node ([[Pipeline]]). This will ultimately be sent to the PC.


### Ben Yin (47434851)
I will be responsible for designing and building the mechanical turntable rig used to rotate the object being scanned. I will also implement a Kalman filter on the tracking node using a XIAO-nrf52840 to fuse accelerometer and gyroscope data, providing accurate positional estimates of the camera at the moment each photo is captured.


### Jiaming Guan (47484333)
Jiaming's role in this project is the image acquisition subsystem of the project. This is reponsible for reliably capturing and transmitting sets of images that is used for forming the foundation of the 3D reconstruction pipeline. The ESP32 CAM module serves as the imaging unit, which takes a photo when a message is received through an MQTT message, published by the base node. When receiving the trigger signal over Wi-Fi, the image captures an image (containing the degrees) and transmits it back to the base node in JPEG back for processing. The ESP32 CAM module involves capturing 36 images at $10\degree$ increments. His other role in this project involves constructing the PC side, which is the pc visualisation interface for reviewing and saving the reconstructed model that can be interacted with.

## Project Statement
The purpose of this project is to use an ESP32-CAM camera module that is mounted on a servo-driven rig to take multiple photos in a full $360\degree$ orbit of a stationary object. The servo rotates at set intervals of $10\degree$ to ensure that there is full coverage of the object for 3D reconstruction. The camera will also be communicating with a XIAO-nrf52840 for the purpose of tracking the camera's location. Sensor readings will be tracked and using data fusion will calculate the location, to be sent to the base node alongside the captured photos at the locations.

The captured images are then processed on a Raspberry Pi Model B+ using OpenCV for preprocessing and feature extraction, before being passed through machine learning techniques that reconstruct the 3D model from the 2D image set. The resulting model is exported as an .obj file, which is ready for visualisation and can be edited or printed using 3D modelling software.

## Progress 
[[progress]]

## Pipeline/Block Diagram
![pipeline](img/4011Updated.png)
## Equipment
- **Raspberry Pi 3B+:** Processes images captured by the ESP32-CAM to generate a 3D mesh.
- **ESP32-CAM:** Captures images and transmits them to the base station for processing.
- **360° Servo:** Rotates the camera to capture the subject from multiple angles.
s
## Deliverables
- Functional ESP32-CAM node capturing images on command via MQTT
- Servo-driven orbital rig completing a full 360° sweep around a subject
- On-board image processing pipeline on the Raspberry Pi 3B+ producing a 3D mesh
- Exported `.obj` file viewable and editable in standard 3D software (e.g. Blender, MeshLab)
- PC visualisation interface for reviewing and saving the reconstructed model
- Project documentation including firmware source, wiring diagrams, and user guide

## Key Performance Indicators
- **Image capture reliability:** 100% of requested frames successfully captured and transmitted via MQTT across all 36 images, without any packets being dropped or any image payloads requiring retransmission of some sort. 
- **Sweep coverage:** The evenly spaced images are captured at uniform 10° increments across the 360° arc with an angular error of no more than ±1° per step. 
- **Reconstruction accuracy:** Generated mesh visually recognisable as the scanned subject, with the key features (edges, surface, symmetry) perserved and consistent with the physical object when viewed of the PC software. 
- **End-to-end processing time:** Full pipeline: MQTT-triggered capture, Wi-Fi transmission, OpenCV preprocessing, feature extraction, 3D reconstruction, and .obj file export. 
- **Mesh quality:** The output which is an `.obj` file can be imported into the standard 3D tools and is free of any geometric errors and produces a closed or near closed surface mesh. 
- **System uptime:** Completes a 36-step full scan cycle without requiring manual intervention or reset, or the loss of MQTT connectivity between the ESP32 CAM and the base node. 

## Assumptions and Limitations
### Base Node Platform
Due to requirements of the task, as much processing as possible should be done on board. The project will involve capturing 36 images (at $10\degree$ increments), storing these in memory, extracting features and mapping points. Therefore, processing and memory are both potential issues to the platform used, as this will require likely more than the XIAO-nrf52840 or the ESP32CAM alone. Therefore an alternate board was chosen for the base node to complete calcualtions, which was selected as the Raspberry Pi 3B+. The spec differences can be seen below:
|Platform        |Memory|Resolution (36 images at $10\degree$ steps)|
| ---------      | -----| ----      |
|XIAO-nrf52840   |256 KB|80x60(maybe possible) |
|Raspberry Pi 3B+|1 GB  |Large headroom > 1280×960   |
|M5 Core         |8 MB  |320×240      |
### Criteria
To explain the criteria met by this project, this is outlined here: [[Criteria-Breakdown]]
## Node Breakdown
[[Node-Breakdown]]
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
#### Data Layer (Raw, unprocessed)
- **Camera Frames:** 36 raw images captured at 10° servo increments
- **IMU Sensor Streams:** Accelerometer and gyroscope readings from the XIAO-nRF52840 per servo step
- **MQTT packets:** Raw Wi-Fi messages between ESP32-CAM and Raspberry Pi base node
#### Information Layer (Processed & structured)
- **IMU-derived orientation:** Roll, pitch, yaw from complementary from fusion between accelerometer and gyroscope
- **Depth estimates:** Triangulated 3D positions from matched feature pairs
#### Knowledge Layer (Logic & algorithms applied)
- **Mesh validation:** Checks for closed surfaces, non-intersecting triangles, face normal consistency
#### Wisdom Layer (Critical decisions & design judgments)
- **Output format:**  Export as .obj with normals for editability, prioritising user control over smoothing
- **Reconstruction:** Preserve sharp edges and fine details over over-smoothed surfaces so that it adheres to real life physics

## Gantt Chart
![Gantt Chart](img/ganttchart.png)

## Zephyr Kernel Features
### Work Queues (k_work)
Will be used to allow Kalman updating to be done from a queue of sensor data allowing the interrupt to be defined from the sensor read, and preventing any missed samples.
### Message Queues
Will be used for communication between the Camera and Tracking nodes to prevent race conditions when sending over MQTT
### Threads
Threads will be used to prevent holdups between the communication, Kalman filter calculation and sensor reading.
## Zephyr RTOS Advanced Libraries
Zephyr advanced libraries will be used in the Tracking node for location calculation and sensor usage.<br>
### Sensor subsystem
The zephyr sensor drivers will be used to retrieve and store sensor data
### nano-pb
This gives a structured format to send over MQTT, which will be very useful to communicate between the Base node and the Camera node, due to the cross-platform nature of this communication.
### Zephyr MQTT Client
Used for the MQTT communication between nodes.
