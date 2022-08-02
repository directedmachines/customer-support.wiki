## Overview
Alerts are sent by email from: [fleet-alerts@directedmachines.com](mailto:fleet-alerts@directedmachines.com)
subject: message from LCR24ZS0-646486273f08d12fe

## General Alerts
### Active
This alert is sent when the robot is active, may also be sent when user connects to the robot UI over WIFI or LTE. 

### Charge Level
The following charge-level alerts are sent when different thresholds are reached. If the charge level is dropping and the robot is plugged in or out in the sun please diagnose if there is a charging issue or if something is draining the battery (e.g. a device plugged into the inverter). When in low-power mode the robot can drive but it will be slower and AUX will be disabled. 
* Charge level at 100%
* Voltage is 47.710000, estimated charge is 49.965795
* Voltage is 53.470000, estimated charge is 19.873410, setting power state to [LOW_POWER]

### Code branch mismatch: GIT branch set to development, service state (JSON configuration) set to master
When the code branch is mismatched the UI will periodically restart+rebuild to try to sync the latest code. To fix this error, either SSH into the robot and switch the git branch to the correct branch, or patch the "sourceBranch" for "cap" in the self-monitoring-tasks ui: `http://<ROBOT_IP>:8000/dashboard/services/ui/?path=/mgmt/self-monitoring-tasks/default`

### Hardware Fault: "AUX1 HW fault: R: M:0 T:0 P:0 V:0 T1:076.70C T2:063.70C VB:52.33V M+:10.90V M-:10.55V IF:-000.68A IR:-000.49A W:1500 MF:1 FS:4719104(1544) ES:0 I:0"
This email is sent when the motor controllers experience a fault and includes the associated motor controller "R: 0" report string. This is usually due to over-current on the motor driver and the fault should be auto-cleared by CAP. Additional details on the motor controller fault codes and report string here: https://github.com/dCentralizedSystems/firmware/wiki/USB-Commands-and-Reports#faults 

### Motor controller disconnect: "AUX1 disconnected (check wiring, motor brushes): R: M:119 T:0 P:0 V:0 T1:032.10C T2:032.50C VB:48.68V M+:04.97V M-:00.00V IF:0000.16A IR:0000.16A W:1500 MF:0 FS:0(0) ES:0 I:0"
This notification is sent when there is voltage across the motor controller leads but no current. This is usually caused by an unplugged motor, the motor disconnect switch being turned off, or broken wiring inside the motor. Additional details here: https://github.com/directedmachines/customer-support/wiki/LCR-Drivetrain-Troubleshooting#wiring

### (1.000000) LEFT_MOTOR: No response for 5 seconds, toggling serial connection
This email is sent when the robot stops receiving the "R: 0" report strings from a motor controller. We automatically close and re-open the serial connection after this alert is sent so it should recover on its own. 

## Autonomous Ground Task (AGT)
### Plan version change, now at version
### Autonomous task disabled, cause: destination reached: W0
### Autonomous task disabled, cause: user request
### Autonomous task disabled, cause: completion threshold reached
### Autonomous task disabled, cause: power draw too low on AUX motor
### Autonomous task disabled, cause: lack of progress in work area
### Autonomous task disabled, cause: Large heading error, switching to IDLE