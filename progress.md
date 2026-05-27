# Project Progress Timeline: 16/5 – 27/5

## Summary

Between **16/5 and 27/5**, the project progressed from early camera and motion testing into an integrated orbital 3D scanner prototype. The GitHub history shows work moving through camera capture, stepper/servo movement, MQTT transfer, Raspberry Pi processing, web dashboard integration, tracker metadata, masking experiments, and mesh/`.obj` export.

The final prototype captured a **36-frame 360° sweep** at **10° spacing**, transferred images through MQTT, processed them on the Raspberry Pi, tested multiple masking approaches, generated reconstruction outputs, and displayed results through the local web dashboard.

---

## Timeline

| Date | GitHub-linked progress | Project progress |
|---|---|---|
| 16/5 – 18/5 | Camera and motion code modified; stepper spinning script added | Early capture and rotation tests began. The team moved from planning into practical testing of the camera node and rotating rig. |
| 19/5 | Added test images; changed `capture_one` to repeatedly take photos; added more image data and longer arm testing | Camera capture was tested repeatedly using sample image sets. Mechanical spacing and arm length were adjusted to improve capture geometry. |
| 20/5 | Added more testing and visualisation | Early reconstruction/visualisation tests were run to check whether captured images could produce useful outputs. |
| 21/5 | Added Arduino MQTT logic and image commits | ESP32-CAM communication shifted towards the final MQTT-triggered workflow. Image capture became more closely linked with the base-node pipeline. |
| 22/5 – 24/5 | Continued integration work before the major 25/5 push | The system was moving from separate subsystems towards a connected scan pipeline: camera capture, rig motion, Raspberry Pi processing, and tracker metadata. |
| 25/5 | Added base web stuff, `.obj` outputs, web dashboard updates, stepper updates, output folder/poster, cleaned pipeline, and called `main.py` from the web dashboard | This was the major integration day. The base dashboard, scan control, reconstruction pipeline, output folder structure, and `.obj` export were connected into a mostly end-to-end workflow. |
| 26/5 | Added tracker work, yaw/pitch/roll edits, Arduino updates, nanopb work, camera changes, web/debug fixes, mesh bug fixes, quality increase, and projection/masking changes | The system was refined heavily. Tracker metadata, Arduino communication, BLE/MQTT packet structure, mesh generation, and reconstruction quality were improved. Masking shifted away from less reliable approaches such as Hough-based detection towards projection/ellipse-based processing. |
| 27/5 | Final documentation/presentation status | The prototype was documented as a working 36-image orbital scanner with MQTT capture, pose metadata, masking, reconstruction output, dashboard visualisation, and `.obj` export. |

---

## Masking and Reconstruction Testing

| Method tested | Purpose | Result |
|---|---|---|
| Basic thresholding | Separate object/plate area from background | Useful starting point, but sensitive to lighting |
| Hough-based detection | Detect circular/elliptical geometry automatically | Tested, but later commits indicate the team moved away from Hough-based logic |
| Projection-based masking | Use camera geometry/projections to support reconstruction | Improved consistency compared with pure image detection |
| Ellipse/consensus masking | Keep a stable region of interest across all frames | Best match for final pipeline; stable across the full 36-frame image set |
| Convex hull / mesh output | Convert reconstructed point cloud into closed mesh | Produced an `.obj` file suitable for Blender/MeshLab import |

---

## Key Development Milestones

| Area | Progress by 27/5 |
|---|---|
| Camera node | ESP32-CAM capture tested and integrated with MQTT-triggered workflow |
| Base node | Raspberry Pi pipeline coordinated scan, image handling, processing, and dashboard |
| Motion system | Stepper/servo scan flow developed for orbital image capture |
| Tracker node | XIAO-nRF52840 tracker work added for yaw/pitch/roll and pose metadata |
| Web dashboard | Dashboard could trigger processing and show scan/reconstruction outputs |
| Reconstruction | Pipeline cleaned, visualisation added, mesh bugs fixed, `.obj` output generated |
| Masking | Different masks tested; final direction used more robust projection/ellipse-style masking |
| Reliability | Final poster reports successful 36-frame capture at 10° spacing |

---

## Final Status by 27/5

By **27/5**, the project had become a working prototype rather than just a planned system. The repository history shows the project advancing from camera and rig tests into an integrated base-node pipeline with dashboard control, MQTT image capture, tracker metadata, masking, reconstruction, and `.obj` export.

The main remaining limitation was not capture reliability, but **reconstruction accuracy**. The system could generate a mesh, but quality was still affected by lighting, object texture, masking accuracy, and incomplete full-orientation correction.