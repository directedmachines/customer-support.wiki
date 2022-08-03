# Overview

This page describes diagnosing issues during [manual control](LCR-Manual-Control-Guide).

# Warnings
### "Obstacles close"
Obstacles within a given region

### "Obstacles, Ignored, Caution!"
Obstacle avoidance set to "ignore" instead of "avoid"

### "Drive Disabled"
Robot motion is software-disabled. This automatically happens after a reboot or triggering the E-stop. This warning in yellow is coupled with a red flashing "disabled". Enable motion by hitting the "Active" button under the drive control. 

If the fault won't clear follow the e-stop troubleshooting instructions here: https://github.com/directedmachines/customer-support/wiki/LCR-Drivetrain-Troubleshooting#e-stop-faults

### "Another user is active: Linux armv8l:1659531773256"
The warning displays when multiple users are active (the listed OS and ID following the ':' depends on the user's computer). Ensure that multiple browser tabs, phones, computers, or remote SSH connections are not active. If the issue persists it could be due to USB instability (see https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting). 

# Obstacle Avoidance

# AUX Operation