<!-- This wiki page has been heavily edited - @George should confirm OK -->
# Table of Contents
  * [Overview](#overview)
  * [Prerequisites](#prerequisites)
  * [Video Tutorial](#video-tutorial)
  * [Safety](#safety)
  * [Loading the "Calibration Sensors" Page](#loading-the-"calibration-sensors"-page)
  * [Calibration UI Overview](#calibration-ui-overview)
  * [Calibration Instructions](#calibration-instructions)
  * [Next Steps](#next-steps)

# Overview

The magnetic sensor used by the LCR is calibrated at the factory. But, for best performance, it should be calibrated at its work site. This tutorial describes the simple, brief task of self calibration.

## Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* A device (phone, tablet, PC) connected to the LCR WiFi
* The device locked in portrait mode (to prevent page refreshes when it is tilted)
* A web browser open with the LCR dashboard page loaded

## Video Tutorial

A video tutorial of this guide is available [here](https://photos.app.goo.gl/U3ycjmLRnoVMQ7Qf7)

## Safety

Please make sure the LCR is free to rotate in place, far from any people, animals or obstacles. Level ground away from ferro-magnetic objects is preferred.

## Loading the "Calibration Sensors" Page

* From any screen in the LCR UI that has a compass (bar magnet) indicator on the upper right, _tap_/_click_ the compass indicator <br><br>
![](https://user-images.githubusercontent.com/77651840/107157133-4532b180-6937-11eb-8b17-e8efe675f427.png)
<!-- @Dan, picture not up to date or needs highlighting -->

* The Pose estimator service will load. _Tap_/_click_ the "Configure" button to expand the options. <br><br>
![](https://user-images.githubusercontent.com/77651840/107157253-f0436b00-6937-11eb-9820-4c2de0228173.png)
<!-- @Dan, picture not up to date or needs highlighting -->

* _Tap_/_click_ the "calibrate sensors" button.
<!-- @Dan, picture not up to date or needs highlighting -->

## Calibration UI Overview
The calibration task will cause the LCR to rotate in place to collect magnetic field data. The LCR will rotate for approximately 30 seconds during which it needs to complete at least 2 full rotations. <br><br>
![](https://user-images.githubusercontent.com/77651840/107157382-b45cd580-6938-11eb-9c0f-dbd69bbcdb51.png)
<!-- @Dan, picture not up to date or needs highlighting -->

### Calibrations Instructions

* In the Calibration UI, _tap_/_click_ the "reset" button. It will self-disable in a few seconds.
* _Stand_ and _remain_ at least 10 feet clear of the LCR. _Press_ the "start" button. 
* Wait 2 full rotations until the LCR stops. The calibration is complete.
* The navigation service has been disabled for safety reasons. To enable it, _Tap_/_click_ the gamepad icon to go back to the navigation UI and "Enable" navigation.
* Verify the compass indicator points towards the approximate magnetic heading the LCR is facing.

* Troubleshooting: If the LCR was not able to rotate smoothly during the calibration because of the terrain it is on, you need to _raise_ the rotation speed and try again. The default rotation speed is 0.10 (10% power). Raise it to 0.15 and redo the Calibrations Instructions and so on. A 0.20 (20% power) rotation speed should be enough even in very challenging terrain.

## Next Steps
* [Autonomous Task Guide Level 1](LCR-Autonomous-Ground-Task-Guide-Level-1)