# Overview

This page provides information on how to troubleshoot various issues with the robot and mitigation actions

## How to diagnose your issue

Verify your concern - gather as much information as possible from the UI and the LCR

Perform preliminary checks - conduct a thorough visual inspection of the UI services, batteries, machinery, cabling, hardware, PCBs

Locate any related published service documentation - Located here -> https://github.com/directedmachines/customer-support/wiki/Land-Care-Robot

Isolate the root cause of your concern - specify what and how exactly the issue occurred

## WiFi

* Symptom - Phone / Tablet / PC can not connect
  * "Forget" the WiFi SSID, turn of WiFi on the device (phone), re-enable WiFi, select robot WiFi
  * If the above does not work, contact support
* Symptom - WiFi is not found / broad cast
  * Robot might have powered down. Our telemetry would have notified us our support will walk you through powering up the robot CPU. Robot can power down under certain conditions (faulty sensors or electrical issues)

## Internet Access
* Symptom - Google Map Images are not loading in Autonomous Task UI and/or the telemtry page
  * Check reception in your area for [Verizon](https://www.cellmapper.net/map?MCC=310&MNC=410&type=LTE&latitude=47.58442388124752&longitude=-122.33570478764216&zoom=16.59037095914072&showTowers=true&showTowerLabels=true&clusterEnabled=false&tilesEnabled=true&showOrphans=false&showNoFrequencyOnly=false&showFrequencyOnly=false&showBandwidthOnly=false&DateFilterType=None&showHex=false&showVerifiedOnly=false&showUnverifiedOnly=false&showLTECAOnly=false&showENDCOnly=false&showBand=0&showSectorColours=true&mapType=roadmap)
  * Try connecting with a different phone to see if the issues persist
  * Could be related to modem configuration. Connect to the robot over a VPN and see if the maps load. If the maps are loading in over the VPN connection, you can SSH into the robot and reinstall the wifi using `dCentralizedSystems/ground-utility-robot/scripts/install-hotspot.sh -SSID -PASSWORD`. 

## Depth and Color Cameras
### Camera powering up
### Depth camera malfunction

## Autonomous Ground Task

### Magnetic Calibration Required
[Calibration Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Calibration-Guide) (ensure the instructions are up to date) 


### Obstacle Avoidance Faults

The autonomous task will stop and display a warning, when obstacles are detected or the depth sensors is not functioning properly. When this happens, contact support.
Examples from the AGT UI, plus the depth camera sensor output when the depth camera is not operating properly
 > ![](https://user-images.githubusercontent.com/978440/129121785-f01bca08-cb7f-487b-98c6-2e56d54e4a6d.png)
 > ![](https://user-images.githubusercontent.com/978440/129121789-77ab9a0d-fb82-4afa-aa0c-ef03e41912cc.png)
 > ![](https://user-images.githubusercontent.com/978440/129121791-02ef422f-be68-4ce0-9671-303817958721.jpeg)

Selecting the "Follow" icon will display the active (axle or casters) depth sensor and can help us determine the camera state

## Battery and Solar
### LCR not charging from Solar
### LCR not charging from AC
### Low battery warning

## Motion / Electric Drive
### Symptom - Robot stutters under manual motion control
  * Please check for obstacles near robot. See onboarding manual and manual control tutorial for more information
  * If obstacle avoidance is disabled and robot motion is still inconsistent, contact support
### Symptom - Moving motion control joystick does not cause wheels to move
  * Check UI for warning messages (sensor faults, battery disconnected)
  * Put robot on a jack, wheels of ground then disable obstacle avoidance
    * If wheels do not rotate, contact support
    * If wheels rotate, with obstacle avoidance disabled, but not when enabled, check for obstacles, or occlusion to either camera

## 3PT
### 3PT won't move up and down using the UI controls
### 3PT won't move up and down using the rocker switch 

> [Detailed Instructions](LCR-Electric-Drive-Troubleshooting)

 