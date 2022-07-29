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

## Software Diagnostics

Always use Manual UI to narrow drive train failure, since you have direct control.

