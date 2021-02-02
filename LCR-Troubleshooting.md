# Overview

This page provides information on how to troubleshoot various issues with the robot and mitigation actions

## WiFi

* Symptom - Phone / Tablet / PC can not connect
  * "Forget" the WiFi SSID, turn of WiFi on the device (phone), re-enable WiFi, select robot WiFi
  * If the above does not work, contact support
* Symptom - WiFi is not found / broad cast
  * Robot might have powered down. Our telemetry would have notified us our support will walk you through powering up the robot CPU. Robot can power down under certain conditions (faulty sensors or electrical issues)

## Internet Access
* Symptom - Google Map Images are not loading in Autonomous Task UI
  * Check reception in your area for [AT&T or T-Mobile](https://www.cellmapper.net/map?MCC=310&MNC=410&type=LTE&latitude=47.58442388124752&longitude=-122.33570478764216&zoom=16.59037095914072&showTowers=true&showTowerLabels=true&clusterEnabled=false&tilesEnabled=true&showOrphans=false&showNoFrequencyOnly=false&showFrequencyOnly=false&showBandwidthOnly=false&DateFilterType=None&showHex=false&showVerifiedOnly=false&showUnverifiedOnly=false&showLTECAOnly=false&showENDCOnly=false&showBand=0&showSectorColours=true&mapType=roadmap)

## Motion / Electric Drive
* Symptom - Robot stutters under manual motion control
  * Please check for obstacles near robot. See onboarding manual and manual control tutorial for more information
  * If obstacle avoidance is disabled and robot motion is still inconsistent, contact support
* Symptom - Moving motion control joystick does not cause wheels to move
  * Check UI for warning messages (sensor faults, battery disconnected)
  * Put robot on a jack, wheels of ground then disable obstacle avoidance
    * If wheels do not rotate, contact support
    * If wheels rotate, with obstacle avoidance disabled, but not when enabled, check for obstacles, or occlusion to either camera

> [Detailed Instructions](LCR-Electric-Drive-Troubleshooting)

 