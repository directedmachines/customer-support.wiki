# Overview

This page helps with narrowing down sensor faults. It covers advanced topics that require knowledge of basic linux commands.

## SSH Access

Troubleshooting may require a connection to the robot operating system through SSH (secure shell). Steps to establish an SSH connection

 1. Connect a PC to the robot WiFi
 1. Open a terminal on the PC side (Linux or Mac OSX, windows requires a PuTTY terminal)
 1. In the terminal window
  1. `ping edge.directedmachines.com`
  1. if the ping is not successful, try ping with either 192.168.8.100 or 192.168.50.10 as the IP address
  1. select the IP address that worked
  1. `ssh pi@<ipaddress>`
 1. you will be prompted for a password. The password will either be given to you by the software team, or, your PC will have a private key file that enables it to connect without password

# Realsense Cameras

[Camera Sensor Troubleshooting](LCR-Realsense-Camera-Troubleshooting)

# Inertial Measurement Unit
## Pico Brain
The Pico Brain (#004216) consists of a [Rasperry Pi Pico micro controller](https://www.adafruit.com/product/5056) + an [Adafruit TDK InvenSense ICM-20948 9-DoF IMU](https://www.adafruit.com/product/4554).

### Calibration
The IMU must be calibrated when:
- No Calibration data exists (new sensor, new Pi image)
- Too far from previous calibration (Transported LCR, large worksite)
- Temperature is significantly different than temperature during stored calibrations. 

Please refer to the [Calibration Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Calibration-Guide) to calibrate the IMU. (ensure the instructions are up to date) 

View calibration info when connected to an LCR at: `http://<ROBOT-IP>:8000/actuators/pico-controllers/brain-4216`  

### IMU Related Warnings
1. [LCR Fleet Alerts - Autonomous task disabled cause large heading error switching to idle](https://github.com/directedmachines/customer-support/wiki/LCR-Fleet-Alerts#autonomous-task-disabled-cause-large-heading-error-switching-to-idle)
2. [LCR AGT Troubleshooting - gpsimu](https://github.com/directedmachines/customer-support/wiki/LCR-AGT-Troubleshooting#gpsimu)
3. [LCR AGT Troubleshooting - large heading error switching to IDLE](https://github.com/directedmachines/customer-support/wiki/LCR-AGT-Troubleshooting#large-heading-error-switching-to-idle)

### Troubleshooting
The output of the Pico IMU can be found at the following link when connected to an LCR: `http://<ROBOT-IP>:8000/data-streams/actuators/pico-controllers/brain-4216`

* If the device is not updating ensure it shows on the list of serial devices (ssh into robot and run `ls -al /dev/serial/by-id`). 
  * If it is not showing up ensure the USB connections on both sides are secure and the end nearest the microcontroller is not plugged in upside down. 
* If it shows up, restart the runtime and see if it connects. Look at the robot logs and see if the pico successfully connects on startup. 
* Power cycle the pico and restart the runtime. 




