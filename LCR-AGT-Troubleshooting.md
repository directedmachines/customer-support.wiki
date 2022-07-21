# Overview

This page describes various scenarios and warning messages that might occur during autonomous operation

# Warnings

## Magnetic Calibration Required

LCR has moved to location without a prior magnetic calibration. Please refer to the [Calibration Guide].(https://github.com/directedmachines/customer-support/wiki/LCR-Calibration-Guide) (ensure the instructions are up to date) 

# Self Disable Causes




## Heading Error Threshold Exceeded

Magnetic heading (combined with GPS sensor) indicate that robot orientation is too far from path for current waypoint.
 * Magnetic calibration might be required if compass indicator is not agreeing with robot current orientation
 * LCR was not aligned with path when autonomy started

## Obstacle Encountered (STOP on obstacles policy)