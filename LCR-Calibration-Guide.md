# Overview

The magnetic sensor used by the robot is calibrated at the factory but for best performance should be calibrated at the deployment site. This tutorial describes simple, brief task of self calibration

## Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* User device (phone, tablet, PC) is connected to robot WiFi
* Web Browser is open and robot dashboard page is loaded
* Phone orientation is locked in portrait mode (to avoid page refresh on tilt)

## Video Tutorial

Video tutorial for this guide is available [here](https://photos.app.goo.gl/U3ycjmLRnoVMQ7Qf7)

## Safety

Please make sure the robot is free to rotate in place, far from any obstacles, people or animals. Level ground away from ferro-magnetic pieces is preferred.

## Loading the Calibration Service Page

* From any screen with a compass (bar magnet) indicator on the upper right, touch / click the compass widget
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialNavUITopBar.png)
* The Pose estimator service will load. Touch the "Settings" button to expand the settings options
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialPoseEstimatorSettingsUI.png)
* Touch the "calibrate sensors" button

## User Interface Overview
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialCalibrationTaskUI.png)

The calibration task will initiate an in place rotation to collect magnetic field data. The robot will rotate for approximately 30 seconds and needs to complete at least 2 full rotations.

### Instructions

* In the Calibration UI, press the "Clear all data" button. It will self disable in a few seconds
* Adjust the rotation speed from 0.1 (10% power, the default) to something higher if the terrain makes zero turn difficult. A 0.2 (20% power) rotation speed should be enough even in challenging terrain. Start with 0.15 if 0.1 is not enough
* Stand clear of the robot and press the "Calibrate" Button. 
* Wait 30 seconds.
* The navigation service has been disabled. Touch the gamepad icon to go back to the navigation UI and enable navigation
* Verify compass indicator points towards the approximate magnetic heading the robot is facing

