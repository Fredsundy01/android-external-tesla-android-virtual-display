-------------------------------------- Edited version -------------------------------------- 
## TAPU (tesla android pi4 unleashed) addition :
virtual-display: honor refresh rate and support keyframe requests

Modifications

Added support for `persist.tesla-android.virtual-display.refresh_rate`, allowing values ​​from 15 to 60 FPS.
Passed the configured FPS to the H.264 and MJPEG encoders instead of forcing a fixed 30 FPS.
Adjusted the H.264 GOP (Group of Pictures) size based on the selected refresh rate.
Added a WebSocket "keyframe" command to trigger an immediate keyframe request.
Updated the video pipeline documentation.

Modified files: `encode/m2m.c`, `encode/m2m.h`, `tesla-android-virtual-display.cpp`, `README.md`.

Validation: Static and integration checks passed. Android build and hardware testing are still pending.


# android-external-tesla-android-virtual-display

