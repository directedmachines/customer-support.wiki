# Overview

The follow user interface configures and enables the autonomous follow function of the robot.

## Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* [Manual Control Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Navigation-Service-Guide)
* A device (phone, tablet, PC) connected to the LCR WiFi
* The device locked in portrait mode (to prevent page refreshes when it is tilted)
* A web browser open with the LCR dashboard page loaded

## Video Tutorial

A video tutorial for this guide is available [here](https://photos.app.goo.gl/dCepzFmAqNpqYy688)

## Loading the Follow Page

_Tap_/_click_ the "follow" icon at the bottom right corner of the manual control screen
![](https://user-images.githubusercontent.com/978440/98428101-cb97d880-2054-11eb-9646-5a6840fea99c.png)

## User Interface

The follow user interface has two primary functions:
 1. Configure and calibrate the robot follow algorithm
 1. Start / Stop autonomous Follow

![](https://user-images.githubusercontent.com/978440/98428279-a061b900-2055-11eb-8976-1a91102bb0ce.png)

We currently require a calibration after robot software updates. If the "Start" Button is disabled, calibration is required

## Calibration
Before you can use the follow function you must teach the robot to recognize you. 
To calibrate, follow these steps
* stand about 3ft (1 meter) in front of the the robot, verify the UI depth image shows your outlined center in the view
* _Tap_/_click_ the "Start calibration" button. It will change to red ![](https://user-images.githubusercontent.com/978440/98428280-a192e600-2055-11eb-8fe2-d8701410b10e.png)
* While looking at your monitor to ensure a yellow box has appeared centered around your torso, move back (facing away from the robot) to about 9ft away (3m) then walk back to original position. Ensure the yellow rectangle is displayed
* _Tap_/_click_ the "Stop calibration" button
* Confirm the "Start" button has changed from "Disabled" to "Start" ![](https://user-images.githubusercontent.com/978440/98428281-a22b7c80-2055-11eb-8faf-532c112315f6.png)

You are now ready to enable follow.

## Follow

The follow algorithm uses a combination of depth data and visual data (if the person is wearing a special tag) to locate the object it needs to follow. It takes into consideration obstacle avoidance and while following it will slow down (but not turn!) to avoid an obstacle **closer** than the object being followed

* Please use follow in open spaces
* Default distance where the robot will stop from the object being followed is 3ft (1 meter). If the object/person is further than that, the robot will move towards it
* Depth only follow might confuse a pole or tree or other human like profile and turn towards it. It will stop at the specified difference from it even if it gets confused

To enable follow, _Tap_/_click_ the "Start" button.

![](https://user-images.githubusercontent.com/978440/98428282-a2c41300-2055-11eb-90b8-8279c2cbb9ec.png)




