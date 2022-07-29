# Overview
This page describes the diagnostic process for the drive train (wheel motors) plus mitigation / correction guidance.

# Symptoms

Drive train failure will manifest in the following ways

 * LCR turns in place, even if instructed to translate forward
 * LCR does not move at all, no motion in reduction chains visible
 * LCR drive train makes loud noises
 * LCR drives erratically, has a strong bias for one side

# Root Cause Discovery

The drive train can fail due to one of three major components:

 1. Switch State (E-Stop, Motor Disconnect)
 1. Software
 1. High Current Electronics (Motor Controllers, Battery and Cabling)
 1. Electro-Mechanical (Motors, Reductions)
 
The first step is to determine which of the components is causing the failure.

## Switch State

If there is no motion in the drive motors please check:
 * E-Stop State - Manual UI will indicate if E-Stop is enabled. Release E-stop id safe to do so and re-enable Drive.
 * Motor Disconnect Switch - Verify Rotary switch on left side of LCR is in ON position

Please read the [first use guide](https://github.com/directedmachines/customer-support/wiki/LCR-First-Use-Guide) if you have not done so: it is required reading before operating an LCR.

## Software

Always use Manual UI to narrow drive train failure, since you have direct control.

 * Load Manual UI. If Manual UI does not load, or, WiFi signal is not found, read (Electronics Troubleshooting)[LCR-Electronics-Troubleshooting)
 * Check for warnings (yellow text) or errors (red text). If you see the "obstacles ignored" warning, that is ok (see below). If you see anything else, read [Manual UI Troubleshooting](LCR-Manual-Control-Troubleshooting)
 * Disable Obstacle Avoidance in Manual UI Settings
 * Using the joystick, carefully attempt to drive the robot forward. Check for any new warnings. If the robot does not move, proceed to next section

## Electrical

The drive (and AUX) motors are connected to the DM Motor controllers inside the high current electronics tray (HCE tray). The following will cause drive train problems or complete lack of motion:

 * Battery is too low - In this case Manual UI would have indicated a Low Power warning and battery indicator would show a depleted state
 * A cable has come loose either inside the HCE tray or between the tray and the motor leads
 * The motor itself is damaged

Before doing any electrical diagnostics:

 * Turn OFF motor disconnect switch on side of robot
 * Press E-Stop

### Wiring

The Manual UI or Autonomous Ground Task (AGT) will indicate the following warning:

 > "LEFT|RIGHT|AUX Motor disconnected, check wiring or motor brushes"

This is a cue that we have a loose connection, or, much more rarely, a motor with damaged brushes
Check the following wiring points
 * HCE Tray, between motor controller MOT+ / MOT- (check those terminals and tighten if loose) or BATT+ / BATT- and the bus bars
 * HCE Tray, 175A Anderson connector to tray side plate, check that terminals (silver blades) are secure inside the connection case, crimps are not loose
 * Motor leads (check left and right motors) to 175 Anderson - make sure lugs are secure on motor terminal studs
 * Perform a continuity test with a multimeter to make sure each motor lead all the way to motor controller MOT+ and MOT- is connected. This might require two people to do safely
 * Perform a continuity test between BATT+ on motor controllers (check all of the motor controllers) and battery bus bar



