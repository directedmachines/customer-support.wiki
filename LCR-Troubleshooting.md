# Overview

This page provides information on how to troubleshoot various issues with the robot and mitigation actions

## How to diagnose your issue

Verify your concern - gather as much information as possible from the UI and the LCR

Perform preliminary checks - conduct a thorough visual inspection of the UI services, batteries, machinery, cabling, hardware, PCBs

Read the [Guides](https://github.com/directedmachines/customer-support/wiki/Land-Care-Robot)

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


## Autonomous Ground Task

[AGT Troubleshooting](LCR-AGT-Troubleshooting)

## Manual Control

[Manual Control Troubleshooting](LCR-Manual-Control-Troubleshooting)

 