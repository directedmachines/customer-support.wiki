# Table of Contents
  * [Safety](#safety)
  * [Overview](#overview)
  * [Symptoms](#symptoms)
  * [Root Cause Discovery](#root-cause-discovery)
  * [Switch State](#switch-state)
  * [Software](#software)
  * [Electro-Mechanical](#electro-mechanical)
  * [Chain Reduction Diagnosis](#chain-reduction-diagnosis)
  * [Motor Terminal Repair](#motor-terminal-repair)
  * [Motor Replacement](#motor-replacement)
  * [Electrical](#electrical)
  * [Software/Firmware](#softwarefirmware)
  * [Wiring](#wiring)
  * [Electronics and Chassis Short](#electronics-and-chassis-short)

# Safety
Whenever working on the Reductions, always start by **Engaging the Estop**, and **Turn Off the Motor Power Switch** (Large Yellow Switch on side of LCR frame)

# Overview
This page describes the diagnostic process for the drive train (wheel motors) plus mitigation / correction guidance.

Schematic and naming conventions for the differential drive on an LCR:

![](https://user-images.githubusercontent.com/978440/181844520-1cf34f32-cb61-4134-8a16-a5c1012a1a81.png)

# Symptoms

Drive train failure will manifest in the following ways

 * LCR turns in place, even if instructed to translate forward
 * LCR does not move at all, no motion in reduction chains visible
 * LCR drive train makes loud noises (generally popping noises)
 * LCR drives erratically, has a strong bias for one side
 * Manual UI **Drive Disabled** indicator turns RED, even after toggling it off

# Root Cause Discovery

The drive train can fail due to one of three major components:

 1. Switch State (E-Stop, Motor Disconnect)
 1. Software
 1. High Current Electronics (Faulty E-Stop circuit, Motor Controllers, Battery and Cabling)
 1. Data connections / USB
 1. Electro-Mechanical (Motors, Reductions)
 
The first step is to determine which of the components is causing the failure.

## Switch State

If there is no motion in the drive motors please check:
 * E-Stop State - Manual UI will indicate if E-Stop is enabled. Release E-stop id safe to do so and re-enable Drive.
 * Motor Disconnect Switch - Verify Rotary switch on left side of LCR is in ON position

Please read the [first use guide](https://github.com/directedmachines/customer-support/wiki/LCR-First-Use-Guide) if you have not done so: it is required reading before operating an LCR.

### E-Stop Faults

It is possible an E-Stop button or wiring is damaged or loose, causing the motor controllers to enter E-Stop state, even when buttons are released.

#### Symptoms
 * Drive staying in Disabled state, even if user attempts to enable, in Manual UI.
 * Red LED lights on motor controllers (HCE Tray must be opened to observe), stay on, or flicker
 * Clicking noises when you wiggle e-stop wire harness or terminator diodes, or, connectors into MCs

If any of the above are observed, diagnose the e-stop circuit making sure all connectors are secure, tightly crimped, no signs of corrosion visible

## Software

Always use Manual UI to narrow drive train failure, since you have direct control.

 * Load Manual UI. If Manual UI does not load, or, WiFi signal is not found, read (Electronics Troubleshooting)[LCR-Electronics-Troubleshooting)
 * Check for warnings (yellow text) or errors (red text). If you see the "obstacles ignored" warning, that is ok (see below). If you see anything else, read [Manual UI Troubleshooting](LCR-Manual-Control-Troubleshooting)
 * Disable Obstacle Avoidance in Manual UI Settings
 * Using the UI joystick, carefully attempt to drive the robot forward. Check for any new warnings. If the robot does not move, proceed to next section

## Electro-Mechanical

The drive train uses chain reductions to connect the motor output shaft to the driven wheel shaft. A chain can occasionally break (master link comes off, or chain link is damaged) decoupling motor from wheels

Before doing any drive train diagnostics:

 * Turn OFF motor disconnect switch on side of robot
 * Press E-Stop

## Chain Reduction Diagnosis
If robot turns only left or only right when attempting to drive straight forward, one of the chains is broken on the side that is not rotating.

Any of the chains can break, usually it is just a master link that has fallen off and can be re-inserted.

This can indicate misalignment. Another Potential sign of misalignment is loud popping noises.

Helpful Instructions for **repairing a popped chain** [Linked Here](https://dcentralized.sharepoint.com/:p:/s/dCentralizedSystems/EQcTDQdoVLhBhpvzVGdvMKEBeviE8-gCQR79aWrrbmueUg?e=v20iYb)

## Example: Popped Chain
<details>
<summary>Click to View</summary>
<br>

Here are images of the primary 50-2 chain with a bent / broken link, causing it to fall off the Shaft 1 (wheel 1.25" shaft) to Shaft 2

 * Note exposed sprockets, indicating a chain has fallen off
![](https://user-images.githubusercontent.com/978440/181844511-c347a6bc-1f84-472c-a2c4-62f39e1a528c.jpg)
![](https://user-images.githubusercontent.com/978440/181844507-347f6a88-c37e-468f-8bf0-767c846c800b.jpg)
![](https://user-images.githubusercontent.com/978440/181844504-7ecc9110-4977-4ef8-b1e5-ed6022eeab09.jpg)

 * Note the damaged chain link
![](https://user-images.githubusercontent.com/978440/181844512-c6e69156-55cc-489f-aa89-d53bd84577e7.jpg)

</pre>
</details>

## Motor Terminal Repair
If motor terminal breaks: follow [Motor Terminal Repair](https://dcentralized.sharepoint.com/:p:/s/dCentralizedSystems/Ef6d5-vwNLtLnQhgu8CRqJIBU5F3EbPubgKYFmW2Rx3_NQ?e=WU2obZ) Instructions

## Motor Replacement
ME1602 / ME0909 Motor Replacement [Linked Here](https://dcentralized.sharepoint.com/:p:/s/dCentralizedSystems/ERwCszvMQ7tAnL_-ECXFw4wBMxAjvJ2rYTzbACkzU6f6mQ?e=RSrG0H)


## Electrical

The drive (and AUX) motors are connected to the DM Motor controllers inside the high current electronics tray (HCE tray). The following will cause drive train problems or complete lack of motion:

 * Battery is too low - In this case Manual UI would have indicated a Low Power warning and battery indicator would show a depleted state
 * A cable has come loose either inside the HCE tray or between the tray and the motor leads
 * Motor controller is overheating or reaching fault state due to over current - check email alerts for the robot.
 * The motor controller firmware or the USB driver is in a bad state. 
 * The motor itself is damaged

Before doing any electrical diagnostics:

 * Turn OFF motor disconnect switch on side of robot
 * Press E-Stop

### Motor controller faults 
The motor controller service will send alerts when the MC reports faults through FW and serial connection.
Details on MC protocol and faults in the [firmware wiki (internal access only)](https://github.com/dCentralizedSystems/firmware/wiki/USB-Commands-and-Reports).
Major faults reported through email alerts outlined below

#### Example report email:
 ![Screenshot from 2022-08-29 16-31-24](https://user-images.githubusercontent.com/978440/187316473-5751dcbf-bbd9-4508-8706-9797a627bf62.png)

#### Over-current
Controller is using maximum current. Can be caused by:
- AUX (mower) when the blades stall or when stopping and starting quickly (regen)
- Drive wheel controllers when robot stalls (wheels have traction but robot cannot move). Autonomy will stop on its own on stall.

#### Over-current when idle
If the LCR is idle and has an over-current fault it is likely due to:
     1. LCR is undergoing maintenance but the drive motor switch is still on (Left and Right motors), or the 175A Anderson connector for the Aux motor is still connected (AUX) but mower is being rotated by hand (very dangerous). Contact customer or support engineer and reiterate the safe maintenance procedures. 
     2. LCR is being transported in a vehicle and rolling is causing motor regen. Motor disconnect switch can be turned off during transport to suppress these errors.
     3. LCR was parked on a hill and is rolling down it. See example photo of telemetry showing steep pitch and motor regen (negative watts) leading to fault: [current-when-idle-hill.png](https://github.com/directedmachines/customer-support/assets/8184416/45b0d39c-c077-481b-ac82-4f031be9b04b). Contact customer or support engineer and reiterate the safe operation/parking procedures.
     4. A short or damage to the motor controller. Contact customer or support engineer to diagnose further.
See the following email alert as an example and note it is idle ("I: 1" in the report):

<code>RIGHT_MOTOR HW fault: R: M:0 T:0 P:0 V:0 T1:027.15C T2:026.90C VB:54.77V M+:06.97V M-:10.69V IF:-000.06A IR:-000.28A W:900 MF:1 FS:4194320(0) ES:1 I:1
300AMC Firmware Faults:
MC_STATUS_OVER_CURRENT_ERROR:
MC_STATUS_SYSTEM_SAFETY_FAULT:
DRV8353 Faults: none.</code>

#### Temperature
Pay attention to the alert and look for temperatures close to 80C. If temperatures are close to 80C, stop using the robot, give it 10 minutes to cool off

#### [LEFT|RIGHT|AXLE_AUX_MOTOR] Controller disconnected
- USB cable from MC to HUB not plugged in or damaged
- The motor controller is stuck in Device Firmware Upgrade (DFU) mode
  - Check if the motor controllers are in DFU mode
    - SSH in the robot and execute the command `dfu-util -l`
  - If in DFU mode:
    - restart runtime, may successfully kick them out of dfu mode
    - Full robot battery disconnect/power cycle 
- USB hub is damaged due to ground loop. Look at kernel log messages, look for USB errors activating USB ports, and no USB peripherals are enumerating.

## Software/Firmware
If it is an issue with the motor controller you can add `"options":["CONSOLE_LOGGING"],` in the configuration file for the faulty motor controller(s) and restart CAP to enable verbose logging from the motor controller service. 

### Potential Fixes
1. Restarting the CAP runtime 
2. Resetting the USB serial driver using `/cap-provisioning/pi/scripts/resetSingleUSBDevice.sh` (this is done automatically by CAP as well) 
3. Rebooting the robot 
4. Power cycling the logic side of the faulty motor controller. This can be done for a motor controller by unplugging and replugging the USB cable if in person, or running `/cap-provisioning/pi/scripts/cycleHubPower.sh` if cycling remotely and 60W 7-port HUB is installed.
5. Power cycling the USB hub by unplugging and replugging the barrel connector (ensure it is not powering the Pi before doing this)
6. Full [power cycle](https://github.com/directedmachines/customer-support/wiki/LCR-Technical-Bulletins).

## Wiring

### DM (A) MC AUX Dongle
![screenshot_from_2024-01-02_11-35-49](https://github.com/directedmachines/customer-support/assets/8184416/a489bdcb-fcd2-40ff-850d-923d406c92fc)

- A DM (A) MC AUX Dongle (P/N 004500) is installed on AUX MCs to allow CAP to differentiate them from the L/R MCs.
- This is a safety measure to prevent USB cables from being wired improperly
  - Prevents sending high power to a L/R drivetrain motor when trying to power the AUX mower motor
- Legacy robots without the dongle still function, but the AUX MC will display "E" on the LED display

### 300A MC LED Displays
The 300A motor controllers have 7-segment LED displays that provide information about the MC state. The display depends on whether a DM (A) MC AUX Dongle is installed, and which Hub USB port the MC is connected to.

<img src='https://github.com/directedmachines/customer-support/assets/8184416/2d40c596-56e2-4b36-a422-da5dbf677f79' width = 500>

#### With Dongle
- A dongle should only be installed on the AUX MC (see previous section)
- If a dongle is installed, the MC will display "A" using it's internal firmware even when there is no communication with our CAP software on the Pi.
- When CAP software connects, if it expects it to be a L/R MC it will display an "E". This is a hard error and the MC will not be functional. 

#### Without Dongle
- If no dongle, the MCs do not display anything until they communicate with the Pi and then the software tells it what letter to display.
   - If pi software expects it to be a L/R MC it will display an "L/P" (P represents R for "right")
   - If pi software expects it to be an AUX MC it will display an "E" since it is an AUX MC and there is no dongle. This is a soft error and the MC will still be functional to support legacy robots without dongles.

### Motor controller not plugged in to correct USB port
If the motor controller is not found in CAP, it may be plugged into the incorrect port. SSH into the robot and list the ports using `ls -al /dev/serial/by-id` and compare with the "portName" or "altPortName" in the motor controller .json files. 
* L/R Motors: `actuators-dcentralized-motor-controllers-default.json`
* AUX Motor: `actuators-dcentralized-motor-controllers-aux1.json`

### USB faults

If Manual UI is indicating that the LEFT or RIGHT or AUX1 or all of them are disconnected, the USB hub is likely damaged or in a bad state (may be fixed by hub power cycle).
SSH into the robot, display kernel messages and look for USB errors activate or enumerating ports. Please review sensor troubleshooting and SSH pages for more details on kernel message diagnosis. 


#### Disconnected Motor
The Manual UI or Autonomous Ground Task (AGT) may indicate the following warning:

 > "LEFT|RIGHT|AUX Motor disconnected, check wiring or motor brushes"

This is a cue that we have a loose connection, or, much more rarely, a motor with damaged brushes
Check the following wiring points
 * HCE Tray, between motor controller MOT+ / MOT- (check those terminals and tighten if loose) or BATT+ / BATT- and the bus bars
 * HCE Tray, 175A Anderson connector to tray side plate, check that terminals (silver blades) are secure inside the connection case, crimps are not loose
 * Motor leads (check left and right motors) to 175 Anderson - make sure lugs are secure on motor terminal studs
 * Perform a continuity test with a multimeter to make sure each motor lead all the way to motor controller MOT+ and MOT- is connected. This might require two people to do safely
 * Perform a continuity test between BATT+ on motor controllers (check all of the motor controllers) and battery bus bar

### Electronics and Chassis Short
May be indicated by the following alert:
- `LEFT_MOTOR: device address opened previously but no longer exists, check for USB disconnects or chassis shorts`

Follow the [Electronics and Chassis Short Troubleshooting Wiki](https://github.com/directedmachines/customer-support/wiki/Electronics-and-Chassis-Short-Troubleshooting)

