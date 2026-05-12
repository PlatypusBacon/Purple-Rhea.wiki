# Base Node
The base node will control the movement of the servo motor with the camera node attached, calculate the 3D mesh and transfer the final results to the PC.<br>
As discussed, the best candidate for this node's platform is the Raspberry Pi 3B+, which allows for greater resolution images and superior accuracy.
## Pipeline
This will be done in the following steps:
1. Signalling communication with the Camera node to take a photo
2. Storage structuring to handle 36 photos and locations
3. Control of servo
4. Recieving of photos and locations over MQTT
5. send structure to PC for display
## Firmware

# Camera Node
The camera node will recieve and send packets to the Base node using the MQTT Protocol, sending camera packets after recieving a request for them.
## Pipeline
1. Recieves signal from base node to take photo
2. Implement firmware to capture photo using ESP32-CAM
3. Communication with Tracking node
4. Structure to send to base node matching base node storage structure (in different language)
## Firmware

# Tracking Node
The tracking node will use current sensor data to calculate the current position of the node and camera using a Kalman filter on the moving position as a result of the servo motor.
## Pipeline
1. initialisation and reading from gyroscope and accelerometer
2. Structure for getting current location updated from all (or many) past readings as input to kalman fitler
3. Kalman filter calculation of location from sensor readings