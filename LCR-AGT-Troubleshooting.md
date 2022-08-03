# Overview

This page describes various scenarios and warning messages that might occur during autonomous operation

# Symptoms
## AGT UI map will not load or will load in offline mode (blue waypoints and paths)
- No connection to internet
  - Check antennas (link here)
  - Check connectivity to cell network (link (ssh and ping github.com))
- Networking not set up correctly, (link (run ~/dCentralizedSystems/ground-utility-robot/scripts/install-hotspot.sh)). 

# Notifications
## "Confirm direction (Axle / Casters)"
After switching Autonomous Ground Task (AGT) plans or following a period of being idle you must set the direction of the plan. 

## "select destination or route"
This is shown when first loading a plan, or after selecting "Clear route" on an AGT plan. Click on a waypoint or work area to set the destination. 
See Autonomous Task Guides for more information: https://github.com/directedmachines/customer-support/wiki/Land-Care-Robot#operation

# Warnings
## "Communication error, refresh page"
## "Danger:obstacle detection disabled in " + label
## "Obstacles detected, path blocked"
## "Obstacle avoidance fault, check Manual Control UI"
## "Fault detected, check Manual Control UI"
## "Motion disabled, enable in Manual Control UI"
Robot motion is software-disabled. This automatically happens after a reboot or triggering the E-stop. Switch to the manual control UI and enable motion. 
If the fault won't clear following the e-stop troubleshooting instructions here: 
https://github.com/directedmachines/customer-support/wiki/LCR-Drivetrain-Troubleshooting#e-stop-faults
## "Unsafe to move, switch to Manual Control UI"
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
  - Ensure the LCR has a clear view of the sky
  - Ensure the GPS antenna is intact and the SMA connector is tightly connected to the GPS board. Restart the robot from the UI. 
  - Ensure the GPS board USB cable is connected to the USB Hub and the `usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver-if00` device shows up when running `ls -al /dev/serial/by-id` when sshd into the robot.
  - Check that the blue power LED is lit up, and the "GPS FIX" LED is flashing 1x/s. [Details here](https://www.ardusimple.com/simplertk2b-hookup-guide#leds). 
  - Power cycle the GPS board by unplugging and replugging the USB connector. Restart the robot from the UI.
  - Enable the GPS configuration through CAP by setting the state variable `initialConfigStage="CONFIGURE_GPS"` and restarting the robot from the UI. You can also add `"options":["CONSOLE_LOGGING"]` to the ublox configuration file to see detailed logs. 
  - Download [UBLOX u-center](https://www.u-blox.com/en/product/u-center) on Windows (not u-center 2), connect the USB to the computer, and confirm you can receive GPS nmea messages. If the problem persists you can reinstall the [latest firmware](https://www.u-blox.com/en/product-resources?query=F9P&legacy=Current) (install instructions [here](https://ardupilot.org/rover/docs/common-gps-ublox-firmware-update.html)).  

# Self Disable Causes

## Obstacles
### "Obstacle encountered, policy set to %s, switching to %s"
- Obstacle Encountered (STOP on obstacles policy)
### "missing forward depth profile"
### "depth sensor is idle"
### "obstacle very close or depth sensor fault"
### "near obstacles in the rear (of current FWD direction)"
### "path blocked, check depth sensors, obstacles in area"
### "Disabled due to path blocked for 5 seconds"
* Are you aligned with the row? Exclusion areas may be too close causing 0 velocity 

## GPS/IMU
### "Low GPS accuracy (%d mm)"
- This is a warning that doesn't disable autonomy. Should start again on its own. 
### "Magnetic calibration required"
- LCR has moved to location without a prior magnetic calibration. Please refer to the [Calibration Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Calibration-Guide) (ensure the instructions are up to date) 
- The IMU magnetometer needs to be calibrated. Can be caused by a new sensor or new Pi image that does not have calibration data, the current location is too far from where the last calibration was performed. The temperature has changed by more than 10 deg C since the last calibration was performed. 
http://172.21.70.22:8000/actuators/pico-controllers/brain-4216
http://172.21.70.22:8000/data-streams/actuators/pico-controllers/brain-4216

### "Inertial (IMU) Sensor Fault"
### "Pose Estimation (GPS and/or IMU) Fault"
 - Generic catch all for pose-estimator issues. Rarely seen. 

## Electrical
### "power draw too low on AUX motor"
### "possible stall, current draw high on AUX motor"
### "drive motors stalling, adjust implement/attachment"

## Safety Feature
### "Large heading error, switching to %s"
Magnetic heading (combined with GPS sensor) indicate that robot orientation is too far from path for current waypoint.
 * Magnetic calibration might be required if compass indicator is not agreeing with robot current orientation
 * LCR was not aligned with path when autonomy started
### "Lack of progress in waypoint navigation"
### "lack of progress in work area"
### "low power"
### "web client idle for too long"

## Issue with Plan
### "Invalid plan (at least one waypoint not connected)"
### "Large plan, loading ..."
### "destination not specified"
### "plan ID does not match state: %s"

## Misc 
### "completion threshold reached"
### "gamepad button pressed"
### "destination reached: W0"