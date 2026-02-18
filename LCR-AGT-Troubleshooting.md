# Table of Contents
  * [Overview](#overview)
  * [Symptoms](#symptoms)
  * [Notifications](#notifications)
  * [Warnings](#warnings)
  * [Self Disable Causes](#self-disable-causes)
  * [Advanced Topics](#advanced-topics)
    * [Plan Copy between existing plans](#plan-copy-between-existing-plans)
    * [Plan Version Recovery](#plan-version-recovery)
    * [Plan Deletion Recovery](#plan-deletion-recovery)
    * [Plan Synchronization Failure](#plan-synchronization-failure)
    * [Plans Missing Web Dashboard](#plans-missing-web-dashboard)
    * [AGT Page Reload Looping](#agt-page-reload-looping)

# Overview

This page describes various scenarios and warning messages that might occur during autonomous operation, enabled through the Autonomous Ground Task (AGT) User Interface.

# Symptoms

## Motion disabled due to obstacles

Obstacle avoidance (O.A) path planner is a critical component of both manual and autonomous motion. Please review the [Obstacle Avoidance Guide](LCR-Obstacle-Avoidance-Guide) to better understand its behavior. Various warnings due to O.A are explained below.

To troubleshoot:
- Look at the obstacle avoidance stream to see where the obstacles are detected
- Ensure there are no exclusion areas defined in the AGT plan
- If no obvious obstacles are detected review the UI stream for the active depth sensor. Detected obstacles may be caused by a corrupted depth image, see: [LCR Realsense Camera Troubleshooting - Corrupted depth image](https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting#persistent-obstacles-close-warning--corrupted-depth-image)

## Heading Oscillation

If the LCR is not behaving as expected while inside a row, it is very likely the plan is mis-configred. Other times, rarely, it might be due to
 - [Drive Train Faults](Lcr-Drivetrain-Troubleshooting)
 - [Sensor Faults](LCR-Sensor-Troubleshooting)
 - GPS antenna is not placed on top of axle, center of solar panel (got knocked out of its magnetic base)
 - Magnetic heading is not correct, GPS based corrections not applied. Click on the map in AGT UI, select "Display magnetic heading corrections" to see the pose estimator heading clusters. Large corrections (over 20 degrees) indicate need for re calibration

 - To test for GPS or magenetics, perform the following steps:
  1. Move the robot into an open area
  1. Create two waypoints connected by a path that follow the North -> South azimuth
  1. Move the robot down the newly created path

 - If the magnetics follow the direction of the robot, then the issue is found with the GPS and not with the magnetometer. If this issue is found with the magnetometer, such as if:
  1. Magnetic indicator is oscillating, even when robot is stationary: likely a calibration is needed (See the [Calibration Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Calibration-Guide))
  1. Position indicator (green arrow) of robot, even when robot is stationary, moves, jumps on the map: GPS antenna likely not connected properly to GPS board, or antenna has fallen off
  1. Robot path oscillates when navigating a straight path between WPs: GPS antenna not placed in center of rotation

 - If the GPS reads a red "N/A", perform the following steps:
  1. First, in the manual UI, hit the cog in the bottom left and search "Serial" for the serial device list (dashboard/devices/serial), and "System" for the system log (core/management/system-log). 
  1. In the serial device list, the device will be found under state(text) as "/dev/serial/by-id/usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver-if00": "../../ttyACM2", if this is not found then the GPS is unplugged, open an issue in GitHub for it to be plugged back in.
  1. In the system log you should find "[GPS_ROV_HUB_BOARD configured in GPS_NORMAL mode]" by searching (ctrl+F) for "GPS", if you don't, then the GPS is not configured properly and the LCR should be restarted. If this does not fix the issue, create a GitHub issue for the GPS to be inspected.
  1. If everything is functioning properly, open the GPS Service Stream (click on stream(text)), and verify that it is updating, this is done by refreshing the page and noting that everything is updating properly. If it is not, the LCR should be restarted. If this does not work, try to reboot the LCR. If the reboot fails, open an issue in GitHub for the LCR to be manually inspected.


For configuration related causes

- Carefully review task settings (implement width, set task speed lower) and parameter domain settings
- Review [Guide 4](LCR-Autonomous-Ground-Task-Guide-Level-4) and [Guide 5](https://github.com/directedmachines/customer-support/wiki/LCR-Remote-Operation-Guide-Level-5#plan-design), section relating to structured row navigation
- Tune the Obstacle Avoidance controller gains and / or the topological planner gains. This should be done by a software team member only

### Well tuned parameters, minimum oscillation (more than usual due to sky puppet)

<img src="https://user-images.githubusercontent.com/978440/182914365-35ce5faf-bb01-4547-af50-c2e074bc5acc.png" width=300>

### Big Oscillation, Topological planner PID gains set too low, motion is under-damped

<img src="https://user-images.githubusercontent.com/978440/182914376-cf2879a6-d0a0-44d3-b297-ad4e97748090.png" width=300>

## Slow motion in rows

When AGT is active the robots translation speed is dictated by the following:
 * Task Speed percent, set in Task Settings. A value of 20% is a good option for rows, for wheeled robots
 * Obstacle avoidance - proximity to obstacles will override the task speed and cause autonomy to slow down the robot

Obstacle avoidance uses a combination of parameters to determine translation speed but its important to balance how far the robot can "see" vs translation speed. If the robot appears too slow, maybe bias is set so it gets very close to obstacles, or maxDetectionDistanceZMM is set too high: a value of 5000mm is good value, for most cases, seeing longer, in tight spaces, will result in throttling down

Please use the Point Cloud visualization to determine the obstacle avoidance impact to autonomy, explained in [this guide](https://github.com/directedmachines/customer-support/wiki/LCR-Obstacle-Avoidance-Guide)


## AGT UI map will not load or loads in offline mode (blue markers/lines)
- No connection to internet or networking not set up correctly: https://github.com/directedmachines/customer-support/wiki/LCR-Electronics-Troubleshooting#no-lte-connection

# Notifications
## "Confirm direction (Axle / Casters)"
After switching Autonomous Ground Task (AGT) plans or following a period of being idle you must set the direction of the plan. 

## "select destination or route"
This is shown when first loading a plan, or after selecting "Clear route" on an AGT plan. Click on a waypoint or work area to set the destination. 
See Autonomous Task Guides for more information: https://github.com/directedmachines/customer-support/wiki/Land-Care-Robot#operation

# Warnings
Please search this page for the text seen on the AGT screen, to find the correct sub section

## "Disabled due to Software out of date"
This means AGT is disabled due to a software change not being pushed in a long while and is fleet-wide. Need to let software team know and have them push an update. Robots you are active with, select "restart + build source", idle robots will restart automatically.

## "Communication error, reload page"
UI lost connection, refresh to fix. If persists, troubleshoot [connectivity](https://github.com/directedmachines/customer-support/wiki/LCR-Electronics-Troubleshooting#connectivity).

## "Plan mismatch, reload page" or "Invalid version"
UI has a plan loaded that does not match what the software runtime is using. This can happen when multiple users are using AGT, changing plans on the same robot. Only one user should be actively using AGT to edit or change plans, other users should observe only.

## "Too far from nearest path or waypoint (xx m)"

The LCR is too far from a known path or WP and the user must either expand the plan, adding a WP and path to the LCR's current location, then attempt autonomy, or the user must drive the LCR closer using manual control.

## "invalid initial position: move closer to a work area corner"
When creating or modifying a work area, the LCR must be close to one of the corners (vertices) of the polygon, for work area autonomy to start.

## "Danger:obstacle detection disabled in " + label
This warning is displayed during an AGT work area where physical obstacles are ignored. This is dangerous and should only be done in areas with no known obstacles. To get rid of the warning modify "avoid obstacles" to all in the [Work Area Settings](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-1#work-area-settings). 

## "Obstacles detected, path blocked"
The depth sensor is reporting obstacles in the path. See [LCR AGT Troubleshooting - Motion disabled due to obstacles](#Motion-disabled-due-to-obstacles)

## "left / right obstacle very close"

An obstacle is within the minimum safe distance on the left or right. Sometimes, this can be a false positive, due to the depth sensor image being corrupted (due to lighting conditions, failed calibration).
Use the point cloud visualization and depth camera UI to see if the depth image is corrupted. Also, review [depth sensor troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting#persistent-obstacles-close-warning--corrupted-depth-image)

<img width="600" alt="Screen Shot 2022-10-14 at 8 46 40 AM" src="https://user-images.githubusercontent.com/978440/195888764-fab37147-2198-401d-81ec-d34bbf95781d.png">


## "failure applying bias"
The LCR is inside a parameter domain that has been configured to apply a bias. Obstacle avoidance requires an object to be detected on the side of the bias, otherwise it disables motion. If an obstacle blocks the path, bias can also fail.

## Mis aligned so structure not seen on bias side
<img width="600" alt="Screen Shot 2022-10-14 at 2 03 11 PM" src="https://user-images.githubusercontent.com/978440/195944172-c1f0face-8cd3-4e49-8ed2-bf4ebe7f2c4b.png">

## Obstacle on other side of bias (middle of row)
<img width="600" alt="Screenshot 2023-07-13 at 2 29 06 AM" src="https://github.com/directedmachines/customer-support/assets/978440/fe55d192-9ebe-4d70-911f-70ecb4e6fee6">

## Diagnosis

 * Examine point cloud view (remember to zoom out, so you can see far obstacles). See if obstacles seen on biased side
 * Use color and depth image to determine if robot is offset, or not oriented properly. For example in image below, we have a right side bias, but robot is facing to the left, is not seeing any obstacles to the right
 * use manual control, carefully, to re-center and re-orient robot, so it sees structure on the biased side
 * if AGT keeps loosing orientation, further parameter tuning might be required, for example, reducing obstacle avoidance gains

## Shadows Causing False Positive
In some cases a shadow with a defined line that extends into the horizon can confuse the sensors.  The sensors will pick this up as a chasm in the depth view as it will be attempting to project a ground plane based on the stereo sensors.

Always ensure that when the bias fails, or if false obstacles are seen, ensure they are correlated with the point cloud.  These obstacles that seem to appear below the ground plane will show up as orange dots on the point cloud map, as seen in the image below.  For further explanation please see: [Depth-Sensors-and-False-Obstacles](https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting#shadows-causing-false-obstacles)

![image](https://github.com/directedmachines/customer-support/assets/8802194/41d8ec53-6683-4637-8ecf-c8a763bf6fa3)


## "Obstacle avoidance fault, check Manual Control UI"
Go to manual UI and follow [LCR-Manual-Control-Troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Manual-Control-Troubleshooting#warnings)

## "camera sensor not detecting a ground surface"

Possible causes:
 * The robot camera is pitched up, looking mostly at sky. As a safety feature, autonomy will stop
 * Image is corrupted, likely camera failed to calibrate due to being blinded by direct sunlight

### Mitigation

#### camera looking at sky
In Manual UI, check if robot is indeed pitched up, simply drive forward until we see ground again.
Below are examples of robot looking mostly at sky

 * <img src="https://user-images.githubusercontent.com/978440/190197388-e8d6a047-96b5-40d8-a727-77d9aa11ad83.jpeg" width=600>
 * <img src="https://user-images.githubusercontent.com/978440/190197410-86e9b7fe-9398-4f00-ac6b-2fa45328214c.jpeg" width=600>

### camera depth image corrupted
Navigate to point cloud UI and check the depth image. If it appears corrupted, and robot was facing the sun, move robot so its orientation faces away from sun, restart runtime. After restart, verify depth image.
If the navigation path is aligned with sun and sun is low in horizon, the depth camera sensor might continue having this issue and it will need to be delayed until illumination conditions change.

## "Fault detected, check Manual Control UI"
Go to manual UI and follow [LCR-Manual-Control-Troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Manual-Control-Troubleshooting#warnings)

## "Unsafe to move, switch to Manual Control UI"
Go to manual UI and follow [LCR-Manual-Control-Troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Manual-Control-Troubleshooting#warnings)

## "Motion disabled, enable in Manual Control UI"
Robot motion is software-disabled. This automatically happens after a reboot or triggering the E-stop. Switch to the manual control UI and [enable motion](https://github.com/directedmachines/customer-support/wiki/LCR-Manual-Control-Troubleshooting#warnings).

## "Weak GPS signal, task paused"
- Potential fixes
  - Ensure the LCR has a clear view of the sky
  - Check that the GPS antenna is in place on top of the panel. 
  - Wait ~a minute for GPS quality to improve. 
## "GPS Sensor Fault" 
<a href="https://user-images.githubusercontent.com/8184416/182221860-d537859a-5313-4728-98c2-15a084f31d03.png">
<img src="https://user-images.githubusercontent.com/8184416/182221860-d537859a-5313-4728-98c2-15a084f31d03.png" width=300 align=right>
</a>  

- The GPS sensor does not have a fix and autonomy will be disabled until the fault is cleared.
- See the image to the right that shows the LCR indoors, the warning "GPS Sensor Fault" and the red "N/A" under the GPS accuracy in the top right-hand corner.
- Potential fixes
  - [update the FW on the GPS chip](https://github.com/directedmachines/customer-support/wiki/LCR-AGT-Troubleshooting#pose-estimation-gps-andor-imu-fault)
  - Ensure the LCR has a clear view of the sky
  - Ensure the GPS antenna is intact and the SMA connector is tightly connected to the GPS board. Restart the robot from the UI. 
  - Ensure the GPS board USB cable is connected to the USB Hub and the `usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver-if00` device shows up when running `ls -al /dev/serial/by-id` when sshd into the robot.
  - Check that the blue power LED is lit up, and the "GPS FIX" LED is flashing 1x/s. [Details here](https://www.ardusimple.com/simplertk2b-hookup-guide#leds). 
  - Power cycle the GPS board by unplugging and replugging the USB connector. Restart the robot from the UI.
  - Enable the GPS configuration through CAP by setting the state variable `initialConfigStage="CONFIGURE_GPS"` and restarting the robot from the UI. You can also add `"options":["CONSOLE_LOGGING"]` to the ublox configuration file to see detailed logs. 
  - Download [UBLOX u-center](https://www.u-blox.com/en/product/u-center) on Windows (not u-center 2), connect the USB to the computer, and confirm you can receive GPS nmea messages.

## "High current detected on Axle AUX Motor"
- Review [LCR Mowing Deck Aux Alerts Guide](https://github.com/directedmachines/customer-support/wiki/LCR-48in-electric-mowing-deck-guide#excessive-faultsalerts-from-aux) to troubleshoot

## "Low current detected on Axle AUX Motor"
- Possibly the core belt popped off the mower. Sometimes visible from side cams or the pi cam, requires in person attention to repair belt and any issue that may have led to the belt popping off.
- Also possible your LCR is mowing growth but at low resistance. Very unlikely and requires specific conditions, small deck with no extensions and low growth but growth needing cut. In this case, set the Task no load AMPs to a lower setting (50% of the Amps observed when cutting the low growth)

## "Graph cost 11 (hours) is too high, remove waypoints"
- The number of waypoints has exceeded cost limits per plan. Resolve by dividing plan into sections (north/south) to minimize waypoints.

# Self Disable Causes

## Obstacles
### "Obstacle encountered, policy set to STOP, switching to idle"
- review [LCR AGT Troubleshooting - Motion disabled due to obstacles](#Motion-disabled-due-to-obstacles) to troubleshoot why it stopped. 
- If the obstacle is in the direction of motion, you can switch the obstacle policy to "AVOID" in the [Task Settings](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-1#task-settings) if stops occur too frequently. Only do so if its safe and the obstacle is not a person or animal.

### "Obstacle encountered during rotation"
- If the obstacle was encountered during a zero turn and it is closer than half the implement width distance from the active "forward" end of the LCR, it will cause autonomy to stop. This behavior can not be overridden but you can change the implement width in task settings.

### "missing forward depth profile"
No depth reading in the direction of motion, troubleshoot the camera in the direction of motion: [LCR Realsense Camera Troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting)

### "depth sensor is idle"
Depth sensor is turned off when idle to save power. This fault should clear on its own, otherwise troubleshoot the camera in the direction of motion: [LCR Realsense Camera Troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting)

### "obstacle very close or depth sensor fault"
Obstacles are present in the direction of motion, or depth sensor for that direction (casters or axle FWD) has a fault. See [LCR AGT Troubleshooting - Motion disabled due to obstacles](#Motion-disabled-due-to-obstacles)

### "path blocked, check depth sensors, obstacles in area"
Obstacles are present in the direction of motion, or depth sensor for that direction (casters or axle FWD) has a fault. See [LCR AGT Troubleshooting - Motion disabled due to obstacles](#Motion-disabled-due-to-obstacles)

### "near obstacles in the rear (of current FWD direction)"
Obstacles are present **opposite** the direction of motion (casters or axle FWD), or depth sensor for that direction has a fault. See [LCR AGT Troubleshooting - Motion disabled due to obstacles](#Motion-disabled-due-to-obstacles)

### "Disabled due to path blocked for 5 seconds"
Obstacles are present in the direction of motion, or depth sensor for that direction (casters or axle FWD) has a fault. See [LCR AGT Troubleshooting - Motion disabled due to obstacles](#Motion-disabled-due-to-obstacles)

### "Disabled due to AUX Motor sample is late or marked UNSAFE"
Usually caused by a high current for an extended period of time. This is generally caused by high growth, or something stuck in the mowing deck.
 * If the AUX Motor amps are high and there is not high growth, or if the current does not return to a normal value (under 100A with no growth, or under 200A with low growth)
   * review the [Mowing Deck Diagnostics Tree](https://dcentralized.sharepoint.com/:u:/s/dCentralizedSystems/IQBtNR-THT5pSpS-ZkfpmpyMAYPLD6TaWivD5Vb6gxUQXdE?e=Gk61G8)
   * review the [Stalled Motor Troubleshooting Guide](https://github.com/directedmachines/customer-support/wiki/LCR-48in-electric-mowing-deck-guide#stalled-motor)
 * If there is no to low growth its possible to get this warning due to regeneration causing high current flowing back to batteries, when AGT slows down or abruptly stops the mowing. Reduce AUX power to 65% or less.
   * <img width="470" height="327" alt="Screenshot from 2025-12-16 13-52-08" src="https://github.com/user-attachments/assets/c0521d6f-b91a-4cd5-ac83-472b5796140d" />



## GPS/IMU
### "Low GPS accuracy (%d mm)"
This is a warning that pauses autonomy due a high dilution of precision reported by the GPS sensor. It can happen when under structure (solar panels or trees). It usually resolves on its own. If it does not, see [topological planner precision slide](https://dcentralized.sharepoint.com/:p:/s/dCentralizedSystems/EereBIV3ClVGgRZBaQScplABMEFQdHWNyVO_rl3hhC9CYg?e=XUv9Sg&nav=eyJzSWQiOjQzNywiY0lkIjo0MTc0MzIzMzk0fQ).
If the warning occurs under open sky perform [GPS sensor diagnostics](https://github.com/directedmachines/customer-support/wiki/LCR-AGT-Troubleshooting#gps-sensor-fault). 

### "Magnetic calibration required"
See https://github.com/directedmachines/customer-support/wiki/LCR-Sensor-Troubleshooting#calibration

### "large temp. delta. recalibrate" 
- There is a large temperature difference between the current temperature and the temperature when the IMU magnetometer was calibrated
- Calibrations can be reset, and additional calibrations can be added here: `http://<ROBOT-IP>:8000/navigation/calibration-tasks/default/ui/`
- If not in a safe place to recalibrate, warning can be temporarily overridden with `Override IMU Calibration Temp Delta Check` button
<img width="560" height="341" alt="image" src="https://github.com/user-attachments/assets/d2a3b857-0a3a-48b6-b192-536d2888089b" />

### "Inertial (IMU) Sensor Fault"
See https://github.com/directedmachines/customer-support/wiki/LCR-Sensor-Troubleshooting#calibration

### "Pose Estimation (GPS and/or IMU) Fault"
Generic catch all for pose-estimator issues. Please check
 * Pico Brain (004216) serial device listed in serial devices list (in /devices/serial, shows as Pi_Pico_004216_*)
 * GPS Serial Device listed in serial devices list (in /devices/serial, shows as u-blox_GNSS_receiver)
 * Pico Brain Stream Sample updating with compass / IMU data (check 004216 stream(text))
 * Check that the GPS Stream sample updating with GPS data (ublox-gps-serial stream(text))
 * Check that the GPS Stream stats updating (ublox-gps-serial stats(text))
![image](https://github.com/user-attachments/assets/72111316-f94f-4ca8-9a69-21dee2f51289)
  * If you note the field "parsedGpsMessageCount" updating, then the gps board is functional, and antenna is not
 * If issue persists, please proceed to [gps troubleshooting steps](https://github.com/directedmachines/customer-support/wiki/LCR-AGT-Troubleshooting#gps-sensor-fault)
 * If the GPS is showing up in the serial list but is not communicating, do the following:
1. SSH into robot
1. `cd ~/dCentralizedSystems/cap-provisioning/pi/scripts/firmware/GPS/ZED-F9P`
1. `sudo systemctl stop dcentralizedcaphost.service`
1. `./updateFirmwareZEDF9P.sh`
1. `sudo systemctl restart dcentralizedcaphost.service`

and if the above fails, we reboot the robot with `sudo reboot now`

If all fails, you might need to open caster side enclosure and check USB C connection to Pico Brain device, or possibly the self monitoring state has become corrupted, for this see [self monitoring fault troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Manual-Control-Troubleshooting#self-monitoring-fault)

## Electrical
### "power draw too low on AUX motor"
This alert is sent when the AUX is enabled but the power draw is too low. It can be caused by the mower height being too high so it is not cutting, if a mower belt breaks, or if a mower blade becomes loose.

### "possible stall, current draw high on AUX motor"
This alert is sent when the AUX is enabled and the current draw is too high. It is usually caused by the mower stalling when something is blocking the motion of the blades. For our mower see the [Indication of a Stalled Mower Troubleshooting Section](https://github.com/directedmachines/customer-support/wiki/LCR-48in-electric-mowing-deck-guide#indication-of-a-stalled-motor).

### "drive motors stalling, adjust implement/attachment"
This alert is sent when there is large current draw on the drive motors when turning. It is usually caused by the implement being too low to the ground and getting stuck. Raise the implement and resume autonomy. 

## Safety Features
### "Large heading error, switching to IDLE"
Magnetic heading (combined with GPS sensor) indicate that robot orientation is too far from path for current waypoint.
 * LCR was not aligned with path when autonomy started, ensure the tx is +/-3% before beginning
 * Acute angle between two nearby edges causing a false positive
 * Magnetic calibration might be required if compass indicator is not agreeing with robot orientation (see https://github.com/directedmachines/customer-support/wiki/LCR-Sensor-Troubleshooting#calibration)

### "Lack of progress in waypoint navigation"
This is a general catchall for the LCR not progressing along a path. Check the path is not blocked and the robot can be driven in manual mode. 

### "lack of progress in work area"
This alert is sent when an autonomous task is completing a work area but the completion percentage is not increasing. This can be caused by skinny plans or if the LCR becomes stuck. 

### "low power"
The LCR is below 20% power. When in low-power mode the robot can drive but it will be slower and AUX will be disabled.

### "web client idle for too long"
This happens when the state variable 'clientIdleThresholdMicros' is set in the 'navigation-autonomous-ground-tasks-default.json' and the AGT UI page has been idle for too long. This is a useful safety feature to auto-disable supervised autonomy if there is a spotty LTE connection.  

## Issues with Plan
### "Invalid plan (at least one waypoint not connected)"
All waypoints and work areas must be connected for a path to be valid see: [LCR Autonomous Ground Task Guide Level 3](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-3)

### "Large plan, loading ..."
A plan is loading. If this is seen often you can split the plan into multiple smaller plans. 

### "destination not specified"
No destination selected, pick a waypoint or work area.

### "plan ID does not match state: %s"
The plan ID does not match the most recent plan ID from the cloud. Go to the AGT UI, select View Auto Task -> synchronize to fix. 

### "W[X] does not reach A[X]"
Ensure that a waypoint is connected to a work area, by directly clicking on the point of work area (i.e A0) when creating waypoint paths. See: [LCR Autonomous Ground Task Guide Level 3](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-3)

## Misc 
### "completion threshold reached"
This alert is sent when an autonomous task is completing a work area and it reaches the completion threshold. If the task stopped earlier than desired you can edit the work area setting "completion (%)" see: [LCR Autonomous Ground Task Guide Level 1 - Work area settings](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-1#work-area-settings)

### "destination reached: W[0|1| ...]"
This alert is sent when the destination waypoint is reached as expected.

# Advanced Topics
## Plan Copy between existing plans
When creating a new plan you can you use the Create / Restore option to copy an existing plan. If you are trying however to replace the contents of an existing plan (to update it for example using a different plan), you can use a JSON file drag and drop.

Steps:
 * load the plan you want to use as the source in the Fleet Management Plan UI
 * download the json of the plan you like (remove the /ui suffix and open a browser tab:
http://directedmachines.com/navigation/graphs/remote/mbb-marg5-puppet-time:SITEORCH-XXXXXXXX)
* click on the tab with raw JSON and "Download" as a JSON file
* edit the JSON file in a text editor and modify the "documentSelfLink" field value to match exactly the plan
name you are using as the target:
    * Original: `"documentSelfLink": "/navigation/graphs/remote/bad-name-inv2202-oa:SITESOLR-xxxxxxxxx"`
    * Edited value: `"documentSelfLink": "/navigation/graphs/remote/better-name-inv2202-oa:SITESOLR-xxxxxxxxx"`
* save the JSON file contents
* use the fleet plan UI to load the plan (an empty plan for example) you want to update with new contents
* Click on the "Telemetry" button to show the telemetry time range dialog
* Drag and drop the JSON file from your file explorer, anywhere in that dialog
* page will reload with new plan contents. Plan name remains the same as the plan you are using as the target (currently loaded on UI when you drag and dropped the JSON file)

 > Telemetry dialog where you drag and drop the JSON file

<img width="600" alt="Screenshot 2023-08-05 at 8 43 47 AM" src="https://github.com/directedmachines/customer-support/assets/978440/7a963868-e6ee-41ab-adb2-a95436966b31">


## Plan Version Recovery

Plans are versioned documents that are indexed in every fleet node, with the latest version also present on edge devices: all robots associated with the same site for example, will have local versions matching the last time each synchronized to fleet nodes.
The "undo" button in the UI, asks the NavigationGraphService, which is the code component managing plans, to restore a previous **documentVersion** and make it the most recent.

When a plan gets overwritten by a new version, on occasion, UNDO might not work. The previous versions however all exist in the fleet nodes index, and can be retrieved as JSON documents, then those documents can be used to restore the latest version

### Recovery Steps

 * Login to fleet management and navigation to the plan editor for the plan you wish to recover. For a deleted plan please see the next section
 * cut and paste the link portion of the URL, from the web browser address bar, as seen below (replace the "XXXX" with proper robot id):
  * complete URL: `https://directedmachines.com/navigation/graphs/remote/default:LCR24ZS0-XXXXXXXX/ui`
  * Link portion: `/navigation/graphs/remote/default:LCR24ZS0-XXXXXXXXXX`
 * in a different tab in the web browser, fill in the following URL, that issues a query for the latest version (implicitly) to the index, press enter to load the JSON document
  * `https://directedmachines.com/core/document-index?documentSelfLink=/navigation/graphs/remote/default:LCR24ZS0-XXXXXXXX`
  * scroll down the JSON document and note the `documentVersion` field: `"documentVersion":78`
 * update the query url to include a documentVersion query parameter, using the **previous version**
   * `https://directedmachines.com/core/document-index?documentSelfLink=/navigation/graphs/remote/default:LCR24ZS0-XXXXXXXX&documentVersion=77`
 * Download the contents of the page by right clicking somewhere on that tab contents and selecting Download file. It will download a file
 * In the original tab, with the plan UI loaded, drag and drop the JSON file into the Map Update dialog (click on map to show the dialog, while in "frozen" mode"
 * plan contents are now updated to those of the JSON file

## Plan Deletion Recovery

The AGT Plans are stored as JSON files on each robot and also replicated on the fleet management nodes. When a plan is marked deleted, we add a tag, `pendingDelete`, in the tags section.

### Using fleet management plan editor
The user friendly way to restore a plan uses the fleet management plan editor (not available on edge device AGT UI)
Steps:

* Login to fleet management
* Click on site / robot associated with plan that was deleted
* Select an existing plan, to load the plan edit UI
* Click on the map
* Click on "Create / Restore Plan"
* Type the exact name of the plan that was deleted
* Page will refresh and plan will load, with a warning: "Pending Delete"
* Add "?allowEdit&forceEdit" to the URL
* To restore the plan, click "Edit Plan", then freeze the plan and reload

![Screenshot 2023-07-09 at 8 39 48 PM](https://github.com/directedmachines/customer-support/assets/978440/778931b9-8ec9-4057-b7df-ccc52528ecb7)
![Screenshot 2023-07-09 at 8 40 06 PM](https://github.com/directedmachines/customer-support/assets/978440/9b377f2b-4273-4e92-9130-6446b54f6f4f)


## Plan synchronization failure

If a plan is associated with a site, loading the AGT UI will cause a synchronization with the fleet cloud nodes. Sometimes the synchronization fail. To force a plan edit, add the following URL parameters and reload AGT. Then proceed to edit the plan, which will force synchronization with the fleet nodes:

`?allowEdit&forceEdit`


### Using SSH and directed edit of JSON file

To recover the plan:
 * SSH into robot
 * edit plan json file, in dCentralizedSystems/cap-config/config
 * remove `pendingDelete` from the tags section
 * remove `siteId` from the tags section
 * save file
 * restart runtime
 * load AGT UI, and selected the recovered plan
 * Edit plan
 * make a small change, anywhere, to cause changes to propagate to fleet nodes
 * Associate siteId (if applicable) with plan
 * freeze plan

Section in plan showing the tags and pendingDelete tag to be removed:
 > Before

`
"tags": {
    "googleMapTilt": "0",
    "reset": "false",
    "id": "LCR24ZS0-xxxxxxxxx",
    "siteId": "SITEORCH-74xxxxxxxx"
    "undoVersion": "85",
    "googleMapTypeId": "hybrid",
    "reqGenerateEdgeSamples": "true",
    "implWidthMM": "1415",
    "obstaclePolicy": "AVOID",
    "graphSyncTimeEpochSeconds": "1686597626",
    "pendingDelete": "true"
  },
`

  > After

`
"tags": {
    "googleMapTilt": "0",
    "reset": "false",
    "id": "LCR24ZS0-xxxxxx",
    "undoVersion": "85",
    "googleMapTypeId": "hybrid",
    "reqGenerateEdgeSamples": "true",
    "implWidthMM": "1415",
    "obstaclePolicy": "AVOID",
    "graphSyncTimeEpochSeconds": "1686597626"
  }
`


## Plans Missing Web Dashboard

### Symptom Description: 
- AGT plans are displayed properly in AGT on LCR but are not shown on the web dashboard.

### Cause 1: Plans are site-associated so don' show up in the WEB dashboard for a specific robot
- To fix, navigate to the dashboard for the associated site

### Cause 2: Plan Cache Expiration
- plans had not been edited recently so the cached web version expired (1 year expiration)
- To sync the older plans:
  - make any edit to the plan locally on the LCR
  - save the changes
  - The plan will be resynched to the web

## AGT Page Reload Looping

### Symptom Description:
When attempting to load the AGT page and the page partially loads, then automatically refreshes, the robot is stuck in a reload loop.

### Cause 1- Incorrect Date and/or Time:

The simplest possible cause of this symptom is incorrect Date/Time on the user's operating system. Ensure the Date and Time on your device is correct then attempt to load the AGT page again.

### Cause 2- Corrupted Host Specific Default Graph:

To alleviate this, we need to SSH into the robot and delete the host specific default autonomous ground tasks file:


- Reset robot state by doing 
    `cd dCentralizedSystems/cap-config`
- Then, perform the following command: `git clean -f`

<img width="720" height="188" alt="image" src="https://github.com/user-attachments/assets/2ef4b439-d586-4cf1-9935-035d123b59ba" />


If the issue is not resolved, do the following:
- SSH into the robot and stop the runtime: 
    `sudo systemctl stop dcentralizedcaphost.service`
- Perform the following command: `rm config/navigation-autonomous-ground-tasks-default.<hostname>.json` where `<hostname>` is the robots identification
- Restart the runtime: `sudo systemctl restart dcentralizedcaphost.service`

If the issue is not resolved, next SSH into the robot and delete the host specific default graph:
- SSH into the robot and stop the runtime: 
`sudo systemctl stop dcentralizedcaphost.service`
- Perform the following command: `rm config/navigation-graphs-default.<hostname>.json` where `<hostname>` is the robots identification
- Restart the runtime: `sudo systemctl restart dcentralizedcaphost.service`