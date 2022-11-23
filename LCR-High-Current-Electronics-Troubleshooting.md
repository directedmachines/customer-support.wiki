# Table of Contents
  * [Overview](#overview)
  * [Safety](#safety)
  * [Motor controllers](#motor-controllers)
  * [Solar](#solar)
  * [E-Stop Circuit](#e-stop-circuit)

# Overview

**WARNING:** This is an advanced guide for trained field technicians, do not attempt unless you have training or specific guidance from the Directed Machines support team (support@directedmachines.com).

# Safety
 * Make sure robot e-stop is active
 * Disable drive motors using side rotary switch
 * if tray cover is opened, you might need to disconnect batteries from tray

# Motor controllers
## 300 Amp Motor Controllers
The 300 Amp Motor Controllers are used to power the Left/Right drive motors and any AUX motors (e.g, mower, PTO). For troubleshooting see [LCR Drivetrain Troubleshooting - Electrical](https://github.com/directedmachines/customer-support/wiki/Lcr-Drivetrain-Troubleshooting#electrical)

## 25A Cytron Motor controller
Product Page: https://www.cytron.io/p-25amp-7v-58v-high-voltage-dc-motor-driver  
Manual: [MD25HV Datasheet.pdf](https://github.com/directedmachines/customer-support/files/9295140/MD25HV.Datasheet.pdf)

![Screenshot from 2022-10-26 10-34-19](https://user-images.githubusercontent.com/8184416/198096631-9d58904e-f39a-4de4-a0fd-3cd97f9cd96e.png)

### If the issue is with rocker-switch control of the actuator
* Is the green/yellow PWR LED in the top right corner of the board on? (this is means the board is receiving power)
* When you press the rocker switch do the red LEDs labeled MA" and "MB" turn on?
* Check if "ERR" LED is flashing. If flashing, note which error state using the figure below. To recover from an error state the board must be power cycled. This can be done using the busbar connector on newer models or by following the [high current power cycle](https://github.com/directedmachines/customer-support/raw/master/documentation/instructions/DM-HighCurrentPowerCycle.pdf) on older models.
* Check the voltage across the MA and MB terminals using a multimeter, being careful not to short the leads. 
* Are the linear actuator(s) on the 3PT hitch connected to the [Molex](https://user-images.githubusercontent.com/8184416/183977950-fbc3b0a4-3688-4933-93cc-8b46e9ba8b50.jpg) connector(s) on the motor controller?

![Screenshot from 2022-08-10 10-19-46](https://user-images.githubusercontent.com/8184416/183976334-38f8e9d8-4157-47e9-b170-11f56f892533.png)

### If the issue is with software control of the actuator only
* Check if the pico tray light is flashing
* Check connections between pico tray and cytron motor controller 

# Solar

# E-Stop Circuit
