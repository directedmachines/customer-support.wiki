<!-- This wiki page has been heavily edited - @George should confirm OK -->
# Table of Contents
  * [Overview](#overview)
  * [Prerequisites](#prerequisites)
  * [Safety](#safety)
  * [Loading the "Calibration Sensors" Page](#loading-the-"calibration-sensors"-page)
  * [Calibration UI Overview](#calibration-ui-overview)
  * [Calibration Instructions](#calibration-instructions)
  * [Troubleshooting](#troubleshooting)
  * [Next Steps](#next-steps)
  * [Calibration Copying Guide](#calibration-copying)

# Overview

Calibration records the magnetometer readings from the inertial measurement unit (IMU) while rotating to determine the direction of magnetic north. The calibration is tied to a GPS coordinate and temperature, and multiple calibrations can be saved on an LCR to account for different locations and temperature conditions. 

# Prerequisites
* [First Use Guide](LCR-First-Use-Guide)
* A device (phone, tablet, PC) connected to the LCR WiFi
* The device locked in portrait mode (to prevent page refreshes when it is tilted)
* A web browser open with the LCR dashboard page loaded

# Safety
**Please make sure the LCR is free to rotate in place, far from any people, animals or obstacles. Level ground away from ferro-magnetic objects is preferred. Please select an area where in place rotation for a minute or more will not damage the ground.**


# Instructions
1. From any screen in the LCR UI that has a compass (bar magnet) indicator on the upper right, _tap_/_click_ the compass indicator  

<img src="https://user-images.githubusercontent.com/77651840/107157133-4532b180-6937-11eb-8b17-e8efe675f427.png" width="400">

2. The Pose estimator service will load. _Tap_/_click_ the "Configure" button to expand the options.  

<img src="https://user-images.githubusercontent.com/77651840/107158019-3c90aa00-693c-11eb-99f7-3e4d6db16e72.png" width="400">

3. _Tap_/_click_ the "calibrate sensors" button.

4. Determine if you want to "Reset" the calibration (delete all previous calibrations and create a new one) or add an additional calibration. If you are unsure, skip the reset. Otherwise click on the "reset" button. 

<img src="https://user-images.githubusercontent.com/77651840/107157382-b45cd580-6938-11eb-9c0f-dbd69bbcdb51.png" width="400">

5. The LCR will rotate in place, ensure it is free of obstacles. 

6. Press "Start" to begin calibration. 

## Calibrations Instructions

> In the Calibration UI, _tap_/_click_ the "reset" button. It will self-disable in a few seconds.

> _Stand_ and _remain_ at least 10 feet clear of the LCR. _Press_ the "start" button. 

> Wait until the LCR stops rotating. It will do a clockwise rotation for a minimum of 30 seconds and will stop when calibration is complete.

> after calibration, robot must move forward, in straight line, at least at 15% speed, for GPS correction to be learned.

> Verify the compass indicator points towards the approximate magnetic heading the LCR is facing.

Pose Estimator UI after Calibration:

![image](https://github.com/directedmachines/customer-support/assets/59752324/a165d952-9274-4a2f-9f2a-3bf16c7ff842)

Note correctionDeg is 19deg, which is added to mag heading, to give us a nice due to east heading.

# Troubleshooting

* If the LCR was not able to rotate smoothly during the calibration because of the terrain it is on, you need to click "Configure Calibration" and _raise_ the rotation speed and try again. The default rotation speed is 0.11 (11% power). Raise it to 0.12 and repeat the Calibrations Instructions.
* If motion is disabled you will need to enable in the manual control UI

# Next Steps
* [Autonomous Task Guide Level 1](LCR-Autonomous-Ground-Task-Guide-Level-1)

# Calibration Copying

* If the LCR is not able to rotate smoothly during the calibration despite raising the rotation speed and the "Magnetic Calibration Required" error persists with the LCR unable to turn during calibration, use the following steps to copy calibration from a nearby, functional robot:

  - SSH into _both_ the "good" LCR (who does not have the magnetic calibration error) _and_ the "bad" LCR affected by the magnetic calibration error
  - On both SSH windows, `cd dCentralized/cap-config/config`
  - On the "good" LCR, "cat" the LCR specific pico brain JSON, `cat actuators-pico-controllers-brain-4216.L [tab complete]`
  - On the "bad" LCR, "nano" the LCR specific pico brain JSON, `nano actuators-pico-controllers-brain-4216.L [tab complete]`
  - Delete the contents of the JSON from the "bad LCR"
  - _Copy_ the contents of the JSON from the "good" LCR 
  - _Paste_ the contents in the "bad" LCRs (now empty) JSON
  - Save JSON on the "bad" LCR, using an identical name as the LCR had before (do not change name when prompted, leave with autofilled name)
  - Verify both LCRs have identical JSON files
  - Restart "bad" LCR
  - Close terminal windows on both

* After this is done, if done properly, the originally affected LCR will now no longer have the magnetic calibration warning, and be able to move autonomously again. If this is not the case, please contact the software team.