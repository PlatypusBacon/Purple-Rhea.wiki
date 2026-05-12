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
## Algorithms
To calculate the 3D reconstruction, multiple vision algorithms will be used for calculation on the base node.<br>
Algorithms will be used as follows:
### Feature Detection
From gaussian pyramid of the image, adjacent layers are subtracted to find blurred structures at each scale of the pyramid.<br>
Then, Maxima and minima are calcualted from this space which are used across rotations and regions to find set of points.
### Feature Description
The area around each point will be assigned a descriptor vector comprised of the histogram of neighbors
### Feature Matching
Descriptors between two images will be compared to test for matching features
### Pose Computation
Due to the knowledge of photo locations and orientations, this is used to calculate the projection of the matches as an equation
### Triangulation
3D position of the matches are calculated from Direct Linear Transform, done by stacking equations from the projections
### Error filtering
points are removed by checking geometric consistency from all projections.
### Normal Estimation (if time permits)
fit surface normal from nearest neighbors using PCA on neighbor positions.
### Object File Output (.obj)
outputs vertices, and normals if calculated to PC.
# Camera Node
The camera node will recieve and send packets to the Base node using the MQTT Protocol, sending camera packets after recieving a request for them.
## Pipeline
1. Recieves signal from base node to take photo
2. Implement firmware to capture photo using ESP32-CAM
3. Communication with Tracking node
4. Structure to send to base node matching base node storage structure (in different language)

# Tracking Node
The tracking node will use current sensor data to calculate the current position of the node and camera using a Kalman filter on the moving position as a result of the servo motor.
## Pipeline
1. initialisation and reading from gyroscope and accelerometer
2. Structure for getting current location updated from all (or many) past readings as input to kalman fitler
3. Kalman filter calculation of location from sensor readings