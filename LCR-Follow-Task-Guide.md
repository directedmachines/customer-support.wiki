# WARNING: This document is out of date and is kept here for reference only. 

# Table of Contents
  * [Overview](#overview)
  * [Prerequisites](#prerequisites)
  * [Loading the Follow Page](#loading-the-follow-page)
  * [User Interface](#User-Interface)
  * [Follow](#follow)
  * [Work Area Settings](#work-area-settings)
  * [Work Area Edit Step by Step](#work-area-edit-step-by-step)
  * [Work or Exclusion Area Copy and Paste](#work-or-exclusion-area-copy-and-paste)
  * [Next Steps](#next-steps)


# Overview

The follow user interface configures and enables the autonomous follow function of the robot.
### Video Examples

> [Examples of follow UI and robot behavior while in follow mode](https://photos.app.goo.gl/GSKhSJ8s4FhZYtar9)

# Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* [Manual Control Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Navigation-Service-Guide)
* A device (phone, tablet, PC) connected to the LCR WiFi
* The device locked in portrait mode (to prevent page refreshes when it is tilted)
* A web browser open with the LCR dashboard page loaded

# Loading the Follow Page

_Tap_/_click_ the "follow" icon at the bottom right corner of the manual control screen
![](https://user-images.githubusercontent.com/978440/98428101-cb97d880-2054-11eb-9646-5a6840fea99c.png)

# User Interface

The follow user interface has two primary functions:
 1. Configure the robot follow algorithm
 1. Start / Stop autonomous follow

![](https://user-images.githubusercontent.com/978440/98888149-3fb6ef80-244c-11eb-9876-fc18ed2ea32b.png)

# Follow

The follow algorithm uses a combination of depth data and visual data (if the person is wearing a special tag) to locate the object it needs to follow. It takes into consideration obstacle avoidance and while following it will slow down (but not turn!) to avoid an obstacle **closer** than the object being followed

* Please use follow in open spaces
* Default distance where the robot will stop from the object being followed is **6ft / 2m **. If the object/person is further than that, the robot will move towards it.
* If the person is **closer than 6ft / 2m** from the leading edge of the robot, follow will stop
* If the person is outside the field of view of the active camera (about 40 degrees from center, either side), follow will stop
* Follow default settings allow the robot to safely follow a human walking at normal walking pace, about 3mph or 5Km/h
* Maximum distance for reliable follow is approximately **18ft / 6m**

To enable follow, _Tap_/_click_ the "Start" button.

![](https://user-images.githubusercontent.com/978440/100146514-e0df7600-2e4e-11eb-82d5-4ca4703f0feb.png)




