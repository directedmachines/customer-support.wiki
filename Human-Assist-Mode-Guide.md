<!-- @Dan: Change links from other pages b/c page URL will change -->
# Overview

In Human-Assist Mode, you can directly control the LCR with your device's touch screen. Use it to "drive" the LCR semi-manually whenever appropriate. Various controls allow you to tune the sensitivity of motion commands, enable/disable advanced functions and the LCR's robot state.

## Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* [Calibration Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Calibration-Guide)
* Your device connected to the LCR WiFi
* The device locked in portrait mode (to prevent page refreshes when it is tilted)
* A web browser open with the LCR dashboard page loaded

## Video Tutorial

A video tutorial for this guide is available [here](https://photos.app.goo.gl/Et8KGjLY9FBQ9T9x8).

## Enter Human-Assist Mode

_Tap_/_click_ the "gamepad" icon at the bottom right corner of most UI pages to enter Human-Assist Mode.

***
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialBottomBar.png)
<!-- @Dan: change this to: ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialBottomBarHighlighted.png) -->

# User Interface Overview
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialNavUI.png)
<!-- @Dan: Picture needs to be updated -->

## Motion Control (Touch Joystick)
* The white circle in the middle of your device's screen is the motion "joystick". _Touch_ and _hold_ the circle. While continuing to touch the circle, _slide_ up, down, left, right to control the LCR's motion. Slide **gently** and make sure there are no obstacles or people, animals or obstacles anywhere near when you first attempt motion control.
* If you lift your finger from the screen, the LCR will stop nearly immediately and un-smoothly. To stop the LCR smoothly, _slide_ the circle to the center of the screen, then _lift_ your finger.

## Settings

_Touch_/_click_ the **Controls / Settings** button to expose the motion control settings:
<!-- @Dan: Why not name the button "Settings" -->
![](https://user-images.githubusercontent.com/978440/93717557-6bdc8100-fb2b-11ea-82c1-1f4d87182026.png)
<!-- @Dan: Smaller picture needed -->
***

Note: These settings are used for Human Assist Mode only. They do not effect the control of an autonomous task.
<!-- @Dan: I do not think this is true for Enable, PTO, 3PT up/down and possibly others  -->

* **Enable** - enables/disables the LCR after it has been disabled for safety reasons (e.g., e-stop pressed)
* **Avoid Obstacles** - sets the LCR if to avoid/not avoid the obstacles it senses. We strongly recommend that this be left on in almost all situations for safety reasons. In rare situations where obstacles are interfering with the LCRs ability to work effectively (e.g. tall grass) it may be appropriate to turn this off. If so, pay extra attention to safety and turn Avoid Obstacles back on as soon as possible.
* **Axle FWD** - sets the LCR's motion direction to Axle forward.
* **Casters FWD** - sets the LCR's motion direction to Casters forward.
* **Zero Turn** - sets the LCR to perform/not-perform zero turns when you slide the circle right or lefy. Disable if an attachment is being pulled or pushed that requires radius turns.
* **Invert Y** - sets the interface to invert/not-invert the image seen by the camera looking forward in the LCR's motion direction over the Y-axis. Some users find this inversion easier to use for motion control. <!-- @Dan: Consider removing Invert Y from the UI? -->
* **Turn Sensitivity** - lower this value to make the LCR easier to drive straight. Raise this value to make the LCR easier to turn. Note: Zero Turn is disabled if this value is very low. <!-- @Dan: At what value is Zero Turn disabled? -->
* **Turn For Obstacle** - lower this value reduce the LCRs propensity to navigate around obstacles, cause it to stop or slow down. Raise this value to cause the LCR to navigate around obstacles, blending obstacle avoidance with human input. 
* **PTO** - turns the PTO on/off
* **PTO Power** - raise/lower this value to increase/decrease the power that the LCR gives to the PTO.
* **3PT Up** - tap to raise an implement attached to the 3PT hitch
* **3PT Down** - tap to lower an implement attached to the 3PT hitch

## Suggested Next Guide
[Autonomous Task Guide Level 1](LCR-Autonomous-Ground-Task-Guide-Level-1)