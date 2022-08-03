# Overview

This page helps with narrowing down sensor faults. It covers advanced topics that require knowledge of basic linux commands.

# Realsense Cameras

[Camera Sensor Troubleshooting](LCR-Realsense-Camera-Troubleshooting)

# Inertial Measurement Unit
## Pico Brain
The Pico Brain (#004216) consists of a [Rasperry Pi Pico micro controller](https://www.adafruit.com/product/5056) + an [Adafruit TDK InvenSense ICM-20948 9-DoF IMU](https://www.adafruit.com/product/4554).

The output of the Pico IMU can be found at the following link when connected to an LCR: `http://<ROBOT-IP>:8000/data-streams/actuators/pico-controllers/brain-4216`

### Calibration
The IMU must be calibrated when:
- No Calibration data exists (new sensor, new Pi image)
- Too far from previous calibration (Transported LCR, large worksite)
- Temperature is significantly different than temperature during stored calibrations. 

Please refer to the [Calibration Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Calibration-Guide) to calibrate the pico. (ensure the instructions are up to date) 

View calibration info when connected to an LCR at: `http://<ROBOT-IP>:8000/actuators/pico-controllers/brain-4216`  

###




