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

# Overview

The magnetic sensor used by the LCR is calibrated at the factory. But, for best performance, it should be calibrated at its work site. This tutorial describes the simple, brief task of self calibration.
### Video Tutorial

> A video tutorial of this guide is available [here](https://photos.app.goo.gl/U3ycjmLRnoVMQ7Qf7)


# Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* A device (phone, tablet, PC) connected to the LCR WiFi
* The device locked in portrait mode (to prevent page refreshes when it is tilted)
* A web browser open with the LCR dashboard page loaded
# Safety

Please make sure the LCR is free to rotate in place, far from any people, animals or obstacles. Level ground away from ferro-magnetic objects is preferred. The LCR will rotate first clockwise, then it will rotate counter clock wise. Please select an area where in place rotation for a minute or more will not damage the ground.

# Instructions

> From any screen in the LCR UI that has a compass (bar magnet) indicator on the upper right, _tap_/_click_ the compass indicator <br><br>

![](https://user-images.githubusercontent.com/77651840/107157133-4532b180-6937-11eb-8b17-e8efe675f427.png)

> The Pose estimator service will load. _Tap_/_click_ the "Configure" button to expand the options.
<br>

![](https://user-images.githubusercontent.com/77651840/107158019-3c90aa00-693c-11eb-99f7-3e4d6db16e72.png)

>  _Tap_/_click_ the "calibrate sensors" button.

## Calibration UI Overview
The calibration task will cause the LCR to rotate in place to collect magnetic field data. The LCR will rotate for approximately 30 seconds during which it needs to complete at least 2 full rotations. <br><br>
![](https://user-images.githubusercontent.com/77651840/107157382-b45cd580-6938-11eb-9c0f-dbd69bbcdb51.png)

## Calibrations Instructions

> In the Calibration UI, _tap_/_click_ the "reset" button. It will self-disable in a few seconds.

> _Stand_ and _remain_ at least 10 feet clear of the LCR. _Press_ the "start" button. 

> Wait until the LCR stops rotating. It will first do a clockwise rotation for a minimum of 30 seconds, then a counter clockwise rotation for another 30 second minimum. Rotations will stop when calibration is complete.

> Verify the compass indicator points towards the approximate magnetic heading the LCR is facing.

# Troubleshooting

If the LCR was not able to rotate smoothly during the calibration because of the terrain it is on, you need to _raise_ the rotation speed and try again. The default rotation speed is 0.10 (10% power). Raise it to 0.12 and repeat the Calibrations Instructions.

# Next Steps
* [Autonomous Task Guide Level 1](LCR-Autonomous-Ground-Task-Guide-Level-1)