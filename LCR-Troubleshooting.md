# Overview

This page provides information on how to troubleshoot various issues with the robot and mitigation actions

## How to diagnose your issue

Verify your concern - gather as much information as possible from the UI and the LCR

Perform preliminary checks - conduct a thorough visual inspection of the UI services, batteries, machinery, cabling, hardware, PCBs

Read the [Guides](https://github.com/directedmachines/customer-support/wiki/Land-Care-Robot)

Isolate the root cause of your concern - specify what and how exactly the issue occurred

## Accessing Logs
Establish and SSH connection to the robot and run the following the 
* System Log: `cat /var/log/syslog or tail -n 200 -f /var/log/syslog`
* CAP Runtime Log: `cat /var/local/xenon/8000/MobileRobotRaspberryPiHost.8000.0.log`. Pay attention to exit codes on the MobileRobotXXXX log
* Kernel Log: `dmesg | tail -n 50`

## Capturing service data stream JSON from command line
* establish SSH connection
* `cd dCentralizedSystems/ground-utility-robot`
* login, supplying the same credentials you would supply to the HTTP UI login screen
  * `scripts/httplogin.sh operator@lcr:<password>`
* perform a HTTP get using the cached security token
  * `scripts/httpGet.sh <path>`
  * example: `scripts/httpGet.sh /data-streams/actuators/motor-controllers/default`
  * expect to see JSON data

## WiFi

* Symptom - Phone / Tablet / PC cannot connect
  * "Forget" the WiFi SSID, turn of WiFi on the device (phone), re-enable WiFi, select robot WiFi and enter your password
  * If http://edge.directedmachines.com:8000/ is not responding, try [http://192/168.50.10:8000](http://0.0.0.192/168.50.10:8000). We need a one time DNS resolution and LTE is not ever connected, it will not work using the friendly name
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

 