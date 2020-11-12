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
 1. Configure the robot follow algorithm
 1. Start / Stop autonomous follow

![](https://user-images.githubusercontent.com/978440/98888149-3fb6ef80-244c-11eb-9876-fc18ed2ea32b.png)

## Follow

The follow algorithm uses a combination of depth data and visual data (if the person is wearing a special tag) to locate the object it needs to follow. It takes into consideration obstacle avoidance and while following it will slow down (but not turn!) to avoid an obstacle **closer** than the object being followed

* Please use follow in open spaces
* Default distance where the robot will stop from the object being followed is 3ft (1 meter). If the object/person is further than that, the robot will move towards it
* Follow tracks motion so when the person/object stops moving, follow is disabled shortly thereafter.

To enable follow, _Tap_/_click_ the "Start" button.

![](https://user-images.githubusercontent.com/978440/98428282-a2c41300-2055-11eb-90b8-8279c2cbb9ec.png)




