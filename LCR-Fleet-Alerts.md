# Table of Contents
  * [Overview](#overview)
  * [General Alerts](#general-alerts)
  * [Hardware Issues](#hardware-issues)
  * [Autonomous Ground Task (AGT)](#autonomous-ground-task-agt)

## Overview
Email alerts are sent from: "[fleet-alerts@directedmachines.com](mailto:fleet-alerts@directedmachines.com)" with the subject
"message from LCR24ZS0-xxxxxxxxxxxxxx"

## General Alerts
### Active
This alert is sent when the robot is active, may also be sent when user connects to the robot UI over WIFI or LTE. 

### Charge Level
The following charge-level alerts are sent when different thresholds are reached. If the charge level is dropping and the robot is plugged in or out in the sun please diagnose if there is a charging issue or if something is draining the battery (e.g. a device plugged into the inverter). When in low-power mode the robot can drive but it will be slower and AUX will be disabled. 
* Charge level at 100%
* Voltage is 47.710000, estimated charge is 49.965795
* Voltage is 53.470000, estimated charge is 19.873410, setting power state to [LOW_POWER]

### Code branch mismatch: GIT branch set to development, service state (JSON configuration) set to master
When the code branch is mismatched the UI will periodically restart+rebuild to try to sync the latest code. To fix this error, either SSH into the robot and switch the git branch to the correct branch, or patch the "sourceBranch" for "cap" in the self-monitoring-tasks ui: `http://<ROBOT_IP>:8000/dashboard/services/ui/?path=/mgmt/self-monitoring-tasks/default`

If this happened suddenly without explanation it could be caused by data corruption on the SD card. When corruption is detected the configuration files are reloaded and changes may be lost. 

### Large delta (1800 s) since last sample, self monitoring possibly stuck

Some false positives are possible with this alert, its general purpose is to prompt some careful examination of the robot software runtime state. Some possible causes:
 * The robot might have been disconnected from the internet / cell network and just synchronized time. Alert can be ignored after operator verifies robot state
 * The CAP runtime is no longer updating state in critical services such as the self monitoring task service. Software team member should check the statistics (/stats) JSON of the self-mon service and see if maintenance stat version is incrementing. If not, they need to check the maint. stat counter at other key services, such as pose-estimators/default, navigators/default and determine if periodic updates happened around the same time. The runtime logs should be captured along with syslog and kernel logs and added to an issue tracking "stuck" runtime occurances
 * The host specific (override) JSON file is corrupt. SSH into robot
  * delete file: dCentralizedSystems/cap-config/config/mgmt-self-monitoring-task-default.<ROBOT-ID>.json
  * restart CAP runtime

### Slow Update Rate
A slow update rate will occur when a plan has too many items in it, or too long of paths.  This means that the topological planner is taking too long to localize. To verify the topological planner is the issue, in the logs you can search for `java.util.concurrent.CancellationException: queue limit exceeded (operationQueue for update on /navigation/topological-path-planners/default)]`
 * To ensure smoother planning on the robots end, try to keep total path length less than 20 total kilometers.  All paths that are used are split in 1m samples bi-directionally(i.e. a 20 meter path has 40 total samples).  Getting into Km's, the number of samples add up very quickly.
 * To alleviate the issue in larger plans, split the large plan into multiple smaller plans. 
* Ensure to follow [Plan Design: Best Practices](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-3#best-practices) to prevent this issue.


## Hardware Issues

### Hardware Fault: "AUX1 HW fault: R: M:0 T:0 P:0 V:0 T1:076.70C T2:063.70C VB:52.33V M+:10.90V M-:10.55V IF:-000.68A IR:-000.49A W:1500 MF:1 FS:4719104(1544) ES:0 I:0"
This email is sent when a motor controller (AUX1, LEFT_MOTOR, or RIGHT_MOTOR) experiences a fault and includes the associated ["R: 0" report string](https://github.com/dCentralizedSystems/firmware/wiki/USB-Commands-and-Reports#faults). This is usually due to over-current on the motor driver and the fault should be auto-cleared by CAP.

#### Hardware Fault while Idle (report contains "I:1")
e.g. `LEFT_MOTOR HW fault: R: M:0 T:0 P:0 V:0 T1:026.75C T2:026.40C VB:56.16V M+:00.00V M-:28.05V IF:-000.29A IR:-000.19A W:900 MF:1 FS:4718608(1552) ES:0 I:1`
This alert is caused when current is detected but the robot is supposed to be idle. See details here: 
[LCR Drivetrain Troubleshooting: Motor Controller Faults](https://github.com/directedmachines/customer-support/wiki/Lcr-Drivetrain-Troubleshooting#motor-controller-faults) in "Over-current when idle" section

### Motor wiring disconnect: "AUX1 disconnected (check wiring, motor brushes): R: M:119 T:0 P:0 V:0 T1:032.10C T2:032.50C VB:48.68V M+:04.97V M-:00.00V IF:0000.16A IR:0000.16A W:1500 MF:0 FS:0(0) ES:0 I:0"
This notification is sent when there is voltage across the motor controller (AUX1, LEFT_MOTOR, or RIGHT_MOTOR) leads but no current and includes the associated motor controller ["R: 0" report string](https://github.com/dCentralizedSystems/firmware/wiki/USB-Commands-and-Reports#faults). This is usually caused by an unplugged motor, the motor disconnect switch being turned off, or broken wiring inside the motor. Additional details here: [LCR Drivetrain Troubleshooting - wiring](https://github.com/directedmachines/customer-support/wiki/LCR-Drivetrain-Troubleshooting#wiring)

It can also be caused by the Pi receiving undervoltage. Details here: [LCR Pi Troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Electronics-Troubleshooting#pi-troubleshooting)

For an AXLE_AUX_MOTOR disconnect, review the [Indication of a Disconnect Motor Guide](https://github.com/directedmachines/customer-support/wiki/LCR-48in-electric-mowing-deck-guide#indication-of-a-disconnected-motor-not-mc)

### "(1.000000) LEFT_MOTOR: No response for 5 seconds, toggling serial connection"
This email is sent when the robot stops receiving the "R: 0" report strings from a motor controller (AUX1, LEFT_MOTOR, or RIGHT_MOTOR). We automatically close and re-open the serial connection after this alert is sent so it should recover on its own.
**Note** that this can be a symptom of a Realsense Camera causing serious USB faults, please see [Camera Troubleshooting](LCR-Realsense-Camera-Troubleshooting) for details and more detailed diagnostics.

### "Restarting (100.000000) capture process for left, counter now: 2626, last sample at 0, process live: true"
**Note** that this can be a symptom of a Realsense Camera causing serious USB faults, please see [Camera Troubleshooting](LCR-Realsense-Camera-Troubleshooting) for details and more detailed diagnostics.

### "Capture process returned nonzero exit code (<EXIT_CODE>)"
Alert describes a camera-capture issue, could be cause by an unplugged camera, corrosion, or a short to chassis.
See:  
[LCR Realsense Camera Troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting)  
[LCR USB Side Camera Troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-USB-Side-Camera-Troubleshooting)

## Autonomous Ground Task (AGT)
### "Plan version change, now at version <VERSION_NUMBER>"
Each time an AGT plan is changed the updated plan in .json format is emailed along with a version number. This can be used to restore lost plans. 

### "Autonomous task disabled, cause: destination reached: W0"
This alert is sent when the destination waypoint is reached. 

### "Autonomous task disabled, cause: user request"
This alert is sent when the task is disabled by the user pressing "Stop Task" while it is running. 

### "Autonomous task disabled, cause: completion threshold reached"
This alert is sent when an autonomous task is completing a work area and it reaches the completion threshold. If the task stopped earlier than desired you can edit the work area setting "completion (%)" see: [LCR Autonomous Ground Task Guide Level 1 - Work area settings](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-1#work-area-settings)

### "Autonomous task disabled, cause: power draw too low on AUX motor"
This alert is sent when the AUX is enabled but the power draw is too low. It can be caused by the mower height being too high so it is not cutting, if a mower belt breaks, or if a mower blade becomes loose. 

### "Autonomous task disabled, cause: lack of progress in work area"
This alert is sent when an autonomous task is completing a work area but the completion percentage is not increasing. This can be caused by skinny plans or if the LCR becomes stuck. 

### "Autonomous task disabled, cause: Large heading error, switching to IDLE"
This alert is sent during waypoint navigation when the angle between the compass and the path it is navigating on is too large. It can be caused by the LCR trying to avoid obstacles, compass errors due to bad calibration or magnetic interference, or can be falsely triggered when the robot is navigating along two nearby paths with a small (<90 degree) angle between them. 
