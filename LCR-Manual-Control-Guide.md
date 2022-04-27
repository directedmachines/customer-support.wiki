# Table of Contents
  * [Overview](#overview)
  * [Prerequisites](#prerequisites)
  * [Loading the Navigation Page](#loading-the-navigation-page)
  * [User Interface Overview](#User-Interface-Overview)
  * [Screen Joystick (Touch motion control)](#joystick-touch-motion-control)
  * [GamePad Control](#GamePad-Control)
  * [Settings](#Settings)
  * [Next Steps](#next-steps)


# Overview

The manual control user interface allows you to directly control your LCR using your device's touch screen or mouse. Use it to manually "drive" the LCR whenever appropriate. Various controls allow you to tune the sensitivity of motion commands, enable/disable advanced functions and the LCR's robot state.
### Video Tutorial

> A video tutorial for this guide is available [here](https://photos.app.goo.gl/Et8KGjLY9FBQ9T9x8)

# Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* A device (phone, tablet, PC) connected to the LCR WiFi
* The device locked in portrait mode (to prevent page refreshes when it is tilted)
* A web browser open with the LCR dashboard page loaded

# Loading the Navigation Page

_Tap_ / _click_ the "gamepad" icon at the bottom right corner of most UI pages to load the manual control screen, including the dashboard (see first use guide on how to launch your browser and display the robot dashboard)

***
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialBottomBar.png)

# User Interface Overview
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialNavUI.png)

## Joystick (Touch motion control)

 > The circle in the middle of the screen is the motion "joystick". On a phone, touch and hold, then slide up, down, left, right to control motion. Please **gently** slide and make sure there are no obstacles or people / animals close by when you first attempt motion control

 > If the finger is lifted from the screen, the LCR will stop

## GamePad Control

A gamepad controller can be used to control robot motion, plus start / stop autonomous navigation.

 > ![](https://user-images.githubusercontent.com/978440/145447787-809ee059-9502-44c3-a55e-ef4c9300b518.png)

  > Please use the user interface to **confirm navigation is enabled and the area is free of obstacles** before attempting motion control with the game pad.

 > Obstacle avoidance, if enabled, **will affect the behavior of the robot** while the controller is used, similar to the touch screen joystick.

### Safety
The robot **will** move when you accidentally touch the right thumb stick and manual control is enabled.

 * **Please be extra cautious and stay away from the robot when the gamepad is in your hands**

### Button Mapping

 > To wake-up the gamepad controller, press A, B, X, Y, you will notice a green LED come on briefly.

 * Right Thumbstick is used to control LCR direction (pushing up on joystick will move LCR forward)
 * START button (middle of pad, black) can initiate autonomy, if a plan is properly configured, destination / route is set
 * Any colored button will stop autonomy: X, Y, A, B
 * Squeezing the two bottom triggers past the midway point, while moving the robot with the right thumbstick, will enable the AUX power output, using the preset power from the Manual UI

## Settings

 > ![](https://user-images.githubusercontent.com/978440/93717557-6bdc8100-fb2b-11ea-82c1-1f4d87182026.png)

***

Touch / click the **Configure** button to reveal the user motion control settings:

* **Axle side / caster side** - The LCR is bi-directional and these buttons let you control which direction is "forward". You will notice the camera view change when selecting caster side vs axle side. The direction of motion is independently controlled by the autonomous task, these buttons are used for setting direction in manual control only
* **Turn Sensitivity** - The slider makes it easier to drive the LCR in straight lines (smaller values means it takes more deflection on joystick to turn). Turning in place (zero turn) will be disabled if sensitivity is very low
* **Turn for obstacle** - The slider changes how the LCR will react when it encounters obstacles, while user is moving the joystick: low values, LCR will not attempt to turn and go around, it will simply stop, slow down. Large values, the LCR will attempt to turn, blending obstacle avoidance with user suggestion
* **Zero turn** - Controls turning in place when joystick is deflected directly to the left or right of screen. Disable if an attachment is being pulled or pushed that requires restricted radius turns

# Next Steps
* [Calibration Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Calibration-Guide)
* [Autonomous Task Guide Level 1](LCR-Autonomous-Ground-Task-Guide-Level-1)