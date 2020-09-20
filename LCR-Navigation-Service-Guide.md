# Overview

The navigation user interface allows direct control of robot motion using your device's touch screen or mouse. It also supports motion control using a phone's / tablet's device tilt. Several controls allow you to tune sensitivity to user motion commands, enable / disable advanced functions and monitor robot state.

## Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* User device (phone, tablet, PC) is connected to robot WiFi
* Web Browser is open and robot dashboard page is loaded
* Phone orientation is locked in portrait mode (to avoid page refresh on tilt)

## Video Tutorial

Video tutorial for this guide is available [here](https://photos.app.goo.gl/Et8KGjLY9FBQ9T9x8)

## Loading the Navigation Page

You can switch to the navigation screen by pressing the "gamepad" icon at the bottom right corner of most other UI pages, including the dashboard (see first use guide on how to launch your browser and display the robot dashboard)

* From the dashboard page, touch / click the gamepad icon
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialDashboardUI.png)
* Bottom of the page includes buttons for common services, including navigation
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialBottomBar.png)

# User Interface Overview
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialNavUI.png)

## Joystick (Touch motion control)
* The circle in the middle of the screen is the motion "joystick". On a phone, touch and hold, then slide up, down, left, right to control motion. Please **gently** slide and make sure there are no obstacles or people / animals close by when you first attempt motion control
* If the finger is lifted from the screen, the LCR will stop

## Settings
 You can touch / click the "Controls / Settings" button to reveal navigation controls

***

![](https://user-images.githubusercontent.com/978440/93717557-6bdc8100-fb2b-11ea-82c1-1f4d87182026.png)

* **Axle side / caster side** - The LCR is bi-directional and these buttons let you control which direction is "forward". You will notice the camera view change when selecting caster side vs axle side. The direction of motion is independently controlled by the autonomous task, these buttons are used for setting direction in manual control only
* **Turn Sensitivity** - The slider makes it easier to drive the LCR in straight lines (smaller values means it takes more deflection on joystick to turn). Turning in place (zero turn) will be disabled if sensitivity is very low
* **Turn for obstacle** - The slider changes how the LCR will react when it encounters obstacles, while user is moving the joystick: low values, LCR will not attempt to turn and go around, it will simply stop, slow down. Large values, the LCR will attempt to turn, blending obstacle avoidance with user suggestion
* **Zero turn** - Controls turning in place when joystick is deflected directly to the left or right of screen. Disable if an attachment is being pulled or pushed that requires restricted radius turns

## Suggested Next Guide
You can continue on to the [Autonomous task, level one guide](LCR-Autonomous-Ground-Task-Guide-Level-1)


