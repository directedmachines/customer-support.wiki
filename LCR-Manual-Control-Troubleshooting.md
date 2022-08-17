# Overview

This page describes diagnosing issues during [manual control](LCR-Manual-Control-Guide).

# Warnings
### "Obstacle Sensors powered down (IDLE)"
Obstacle avoidance and the realsense camera sensors are in an idle state, not streaming images. When manual UI or AGT is active, the cameras and obstacle avoidance will normally be in an ACTIVE state. This false positive IDLE, can happen if the self monitoring task service has not started or is in stuck state. Contact a software developer (or send a support email).

### "Obstacles close"
Obstacles within a given region or corrupted / frozen depth sensor images. See [Camera Troubleshooting - Corrupted Depth Image](https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting#persistent-obstacles-close-warning--corrupted-depth-image)

### "Obstacle Avoidance Bias enabled"
See [failure to apply bias warning in AGT](https://github.com/directedmachines/customer-support/wiki/LCR-AGT-Troubleshooting#failure-applying-bias)

### "Obstacles, Ignored, Caution!"
Obstacle avoidance set to "ignore" instead of "avoid". **Note**: only disable obstacle avoidance in rare occasions

### "Drive Disabled"
Robot motion is software-disabled. This automatically happens after a reboot or triggering the E-stop. This warning in yellow is coupled with a red flashing "disabled". Enable motion by hitting the "Active" button under the drive control. 

If the fault won't clear follow the e-stop troubleshooting instructions here: [E-Stop Faults](https://github.com/directedmachines/customer-support/wiki/LCR-Drivetrain-Troubleshooting#e-stop-faults)

### "Another user is active: Linux armv8l:1659531773256"
The warning displays when multiple users are active (the listed OS and ID following the ':' depends on the user's computer). Ensure that multiple browser tabs, phones, computers, or remote SSH connections are not active. If the issue persists it could be due to USB instability, see [Camera Troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting)

# AUX Operation