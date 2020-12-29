# Overview

This page provides information on how to troubleshoot various issues with the robot and mitigation actions

## WiFi

* Symptom - Phone / Tablet / PC can not connect
  * "Forget" the WiFi SSID, turn of WiFi on the device (phone), re-enable WiFi, select robot WiFi
  * If the above does not work, contact support
* Symptom - WiFi is not found / broad cast
  * Robot might have powered down. Our telemetry would have notified us our support will walk you through powering up the robot CPU. Robot can power down under certain conditions (faulty sensors or electrical issues)

## Motion / Electric Drive

* Symptom - Robot stutters under manual motion control
  * Please check for obstacles near robot. See onboarding manual and manual control tutorial for more information
  * If obstacle avoidance is disabled and robot motion is still inconsistent, contact support
* Symptom - Moving motion control joystick does not cause wheels to move
  * Check UI for warning messages (sensor faults, battery disconnected)
  * Put robot on a jack, wheels of ground then disable obstacle avoidance
    * If wheels do not rotate, contact support
    * If wheels rotate, with obstacle avoidance disable, but not when enabled, check for obstacles, or occlusion to either camera
 