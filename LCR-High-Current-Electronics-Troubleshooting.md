# Overview

This is an advanced guide for trained field technicians.

# Safety
 * Make sure robot e-stop is active
 * Disable drive motors using side rotary switch
 * if tray cover is opened, you might need to disconnect batteries from tray

# Motor controllers
## 300 Amp Motor Controllers
The 300 Amp Motor Controllers are used to power the Left/Right drive motors and any AUX motors (e.g, mower, PTO). For troubleshooting see [LCR Drivetrain Troubleshooting - Electrical](https://github.com/directedmachines/customer-support/wiki/Lcr-Drivetrain-Troubleshooting#electrical)

## 50A Cytron Motor controller
Product Page: https://www.cytron.io/p-25amp-7v-58v-high-voltage-dc-motor-driver  
Manual: [MD25HV Datasheet.pdf](https://github.com/directedmachines/customer-support/files/9295140/MD25HV.Datasheet.pdf)

### If the issue is with rocker-switch control of the actuator
* When you press the rocker switch do the red LEDs labeled "ma" and "mb" turn on?
* Look for the red flashing "error lights" (flashing patterns outlined in [MD25HV Datasheet.pdf](https://github.com/directedmachines/customer-support/files/9295140/MD25HV.Datasheet.pdf)). If flashing, power cycle the motor controller (using the connector on newer models or by following the high current reset on older models.
* If you have a multimeter you can set it in DC Voltage mode and check the voltage across the ma and mb terminals. 
* Are the linear actuators on the 3pt hitch connected to the molex connectors on the motor controller?

### If the issue is with software control of the actuator only
* Check if the pico tray light is flashing
* Check connections between pico tray and cytron motor controller 

# Solar

# E-Stop Circuit
