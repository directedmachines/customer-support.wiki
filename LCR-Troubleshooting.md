# Table of Contents
  * [Overview](#overview)
  * [How to diagnose your issue](#how-to-diagnose-your-issue)
  * [Accessing Logs](#accessing-logs)
  * [Wifi](#wifi)
  * [Internet Access](#internet-access)
  * [Autonomous Ground Task](#autonomous-ground-task)
  * [Manual Control](#manual-control)

# Overview

This page provides information on how to troubleshoot various issues with the robot and mitigation actions
Please go to the specific pages, based on the class of the problem you are diagnosing
[Table Of Contents](https://github.com/directedmachines/customer-support/wiki/Land-Care-Robot#troubleshooting)

## How to diagnose your issue

 * Verify your concern - gather as much information as possible from the UI and the LCR

 * Perform preliminary checks - conduct a thorough visual inspection of the UI services, batteries, machinery, cabling, hardware, PCBs

 * Read the [Guides](https://github.com/directedmachines/customer-support/wiki/Land-Care-Robot)

 * Isolate the root cause of your concern - specify what and how exactly the issue occurred

 * Use the instructions below to capture the logs and all data samples (cache/samples state JSON) and include in github Issue

## Using the Web browser for diagnostics

The robot software runtime, called CAP (or Demeter Control Plane publicly), has a collection of web services (nano services) that can be configured, inspected through a web browser.

If you want to inspect the realtime data from a sensor or a motor controller from example:
* Load Manual UI (assuming you can connect to the robot through WiFi or remotely)
* touch Gear Icon
* In the list of services, there will be an input box, where you can type the name of a service or scroll
* type "log" to see links to all logs, and associate log data with an issue you report (kernel, system, process)
* type "devices" to see links to video and serial device lists
* Every service has state / configuration URI and a Data Stream URI.
* Touch / Click the "stream (JSON)" button to see raw data for the current data sample for a given service.
Example below of real time data from the AUX motor controller

* logs
   * <img src="https://user-images.githubusercontent.com/978440/221446129-cb2f9c42-f705-4bac-92a8-e89eab81dea7.png" width=300>
* poses and all samples
   * <img src="https://user-images.githubusercontent.com/978440/221446130-60f7f033-ec45-4bae-aa1b-28c61470cb18.png" width=300>
* devices
   * <img src="https://user-images.githubusercontent.com/978440/221446131-c12ee1fc-e1f5-4280-b230-2a147fb9cd5b.png" width=300>
* example of a per service stream and link
    * <img src="https://user-images.githubusercontent.com/978440/192033655-2ae65eef-605e-4491-88fd-ddfa9ae34355.png" width=300>
    * <img src="https://user-images.githubusercontent.com/978440/192033710-a01699bc-80ca-4d2a-bd74-c5ac2d5e8dda.png" width=300>

The link for the data stream can be seen in the "documentSelfLink" field in the JSON text data
` "documentSelfLink": "/data-streams/actuators/motor-controllers/aux1"`

## Failure to login to robot, through browser
1. Ensure the operator credentials are the most recent version available for that robot and are for "MobileRobotRaspberryPiHost" not "Linux". 
1. Ensure you are in a new incognito tab and the username is correct for remote login.
1. If CAP was started without a cell connection the most recent login credentials may be incorrect. Follow these steps to restore the runtime:
   1. SSH into robot
   1. execute the following commands, to delete the local runtime index and restart:
      1. `sudo systemctl stop dcentralizedcaphost.service`
      1. `rm -rf /var/local/xenon/8000`
      1. `sudo systemctl restart dcentralizedcaphost.service`

## Accessing Logs

Always use the web UI to access logs and device lists. SSH is reserved for the software team.

<img src="https://user-images.githubusercontent.com/978440/221446129-cb2f9c42-f705-4bac-92a8-e89eab81dea7.png" width=300>

### Web Access

Use the service list and type "logs" in the input box

### Secure Shell (SSH)

 > If UI is not available (CAP runtime is not running), please contact the software team. Instructions below are for software / supervisor team members.

[SSH Instructions](https://github.com/directedmachines/customer-support/wiki/LCR-Sensor-Troubleshooting#ssh-access)

Establish and SSH connection to the robot and run the following the 
* System Log: `cat /var/log/syslog or tail -n 200 -f /var/log/syslog`
* CAP Runtime Log: `cat /var/local/xenon/8000/MobileRobotRaspberryPiHost.8000.0.log`. Pay attention to exit codes on the MobileRobotXXXX log
* Kernel Log: `dmesg | tail -n 50`

## Capturing service data stream JSON from command line
* establish SSH connection
* `cd dCentralizedSystems/cap-provisioning/pi`
* login, supplying the same credentials you would supply to the HTTP UI login screen
  * `scripts/httplogin.sh operator@lcr:<password>`
* perform a HTTP get using the cached security token
  * `scripts/httpGet.sh <path>`
  * example: `scripts/httpGet.sh /data-streams/actuators/motor-controllers/default`
  * expect to see JSON data

## WiFi

Please review [connectivity troubleshooting](https://github.com/directedmachines/customer-support/wiki/LCR-Electronics-Troubleshooting#connectivity)

* Symptom - Phone / Tablet / PC cannot connect
  * "Forget" the WiFi SSID, turn of WiFi on the device (phone), re-enable WiFi, select robot WiFi and enter your password
  * If http://edge.directedmachines.com:8000/ is not responding, try [http://192/168.50.10:8000](http://0.0.0.192/168.50.10:8000). We need a one time DNS resolution and LTE is not ever connected, it will not work using the friendly name
  * If the above does not work, contact support
* Symptom - WiFi is not found / broad cast
  * Robot might have powered down. Our telemetry would have notified us our support will walk you through powering up the robot CPU. Robot can power down under certain conditions (faulty sensors or electrical issues)

## Internet Access
* Symptom - Google Map Images are not loading in Autonomous Task UI and/or the telemetry page
  * Check reception in your area for [Verizon](https://www.cellmapper.net/map?MCC=310&MNC=410&type=LTE&latitude=47.58442388124752&longitude=-122.33570478764216&zoom=16.59037095914072&showTowers=true&showTowerLabels=true&clusterEnabled=false&tilesEnabled=true&showOrphans=false&showNoFrequencyOnly=false&showFrequencyOnly=false&showBandwidthOnly=false&DateFilterType=None&showHex=false&showVerifiedOnly=false&showUnverifiedOnly=false&showLTECAOnly=false&showENDCOnly=false&showBand=0&showSectorColours=true&mapType=roadmap)
  * Try connecting with a different phone to see if the issues persist
  * Could be related to modem configuration. Connect to the robot over a VPN and see if the maps load. If the maps are loading in over the VPN connection, you can SSH into the robot and reinstall the wifi using `dCentralizedSystems/cap-provisioning/pi/scripts/install-hotspot.sh -SSID -PASSWORD`. 


## Autonomous Ground Task

[AGT Troubleshooting](LCR-AGT-Troubleshooting)

## Manual Control

[Manual Control Troubleshooting](LCR-Manual-Control-Troubleshooting)

 