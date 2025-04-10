# Table of Contents
  * [Overview](#overview)
  * [Symptoms](#symptoms)
  * [Diagnosis](#diagnosis)
  * [Parts](#parts)

# Overview

This page covers diagnosis of a short in the electronics or chassis.

# Symptoms
There are a number of symptoms that might indicate a short:
- A failure of a USB port on the USB hub or Pi:
   - Could indicate a short burning out the USB port
- A motor controller device disappearing, as indicated in the [Drivetrain Wiki](https://github.com/directedmachines/customer-support/wiki/LCR-Drivetrain-Troubleshooting#softwarefirmware), or by the following alert:
   - `LEFT_MOTOR: device address opened previously but no longer exists, check for USB disconnects or chassis shorts`
- USB cameras not enumerating, as indicated in the [USB Side Cam Wiki](https://github.com/directedmachines/customer-support/wiki/LCR-USB-Side-Camera-Troubleshooting#damaged-camera-corroded-electronics), the [Realsense Camera Wiki](https://github.com/directedmachines/customer-support/wiki/LCR-Realsense-Camera-Troubleshooting#cameras-are-not-enumerating), or by the following alert:
   - `usbcam-left-color: Capture process returned nonzero exit code: (3.000000) Error initializing the camera stream`
- USB devices continuously responding/not responding, as indicated in the kernel log as:
   - `LCR24ZS0-6916625187c4bd849 kernel: [90918.848556] usb 1-1.4.2.3.3: new full-speed USB device number 99 using xhci_hcd`     
     `LCR24ZS0-6916625187c4bd849 kernel: [90918.848807] usb 1-1.4.2.3.3: Device not responding to setup address.`
- A sudden reboot, as indicated in the Kernel log as:
   - `\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000`  
`Nov 30 09:27:46 LCR24ZS0-698843510034ccf56 systemd-modules-load[141]: Inserted module 'i2c_dev'",`

# Reproduction
- A repro of the short must be established before diagnosis continue. If you do not have a repro, work on creating one
   - The repro can be dynamic or static
   - If you fail to create a repro within 20 minutes of trying, ask for help from the R&D team
- Once a repro is established, diagnosis can continue with a disciplined process of elimination
   - Remove a component, repro, remove next component, repro, ... 
   - Continue removing components until the faulty component is found (when the short can no longer be reproduced)

# Diagnosis
- Use a multimeter to test for the voltages and continuity of the following. A manual of our multimeter can be accessed [here](https://github.com/directedmachines/customer-support/files/13506582/ms8233d.pdf)


## Voltage checks:
- Multimeter setup:
   - Switch to DC Voltage Mode --V
   - Ensure the black lead is connected to "COM"
   - Ensure the red lead is connected to the right hole labeled "VΩHzLive"
- Measure the voltage between:
   - [Large copper GND busbar](#busbars---002770) and [large copper 48V busbar](#busbars---002770). Should read ~50-57V
   - [Large copper GND busbar](#busbars---002770) and GND post on [AltSCC](#altscc-on-old-lcrs---003988)/[Tray Brain](#tray-brain-on-new-lcrs---004679). Should read ~0V
   - [Large copper GND busbar](#busbars---002770) and 12V post on [AltSCC](#altscc-on-old-lcrs---003988)/[Tray Brain](#tray-brain-on-new-lcrs---4679). Should read ~12V
   - [Large copper GND busbar](#busbars---2770) and 12V post on the [Green/Red Tray Controller Breakout](https://m.media-amazon.com/images/I/81eSRTvW6VL._AC_SL1500_.jpg) (if [AltSCC](#altscc-on-old-lcrs---003988) installed). Should read ~5V
   - The GND post on [AltSCC](#altscc-on-old-lcrs---003988)/[Tray Brain](#tray-brain-on-new-lcrs---4679) and 12V post on [AltSCC](#altscc-on-old-lcrs---003988)/[Tray Brain](#tray-brain-on-new-lcrs---004679). Should read ~12V
   - The GND post on [AltSCC](#altscc-on-old-lcrs---3988)/[Tray Brain](#tray-brain-on-new-lcrs---4679) and VBUS post on the [Green/Red Tray Controller Breakout](https://m.media-amazon.com/images/I/81eSRTvW6VL._AC_SL1500_.jpg) (if [AltSCC](#altscc-on-old-lcrs---003988) installed). Should read ~5V

## Continuity checks
- Multimeter setup:
   - Switch to continuity mode by rotating to the selector to the option with Ω and then presssing "FUNC"
   - Ensure the black lead is connected to "COM"
   - Ensure the red lead is connected to the right hole labeled "VΩHzLive"
   - The buzzer will sound if the resistance of a circuit under test is less than 100Ω
- Check continuity between:
   - [Large copper GND busbar](#busbars---002770) and [large copper 48V busbar](#busbars---002770). Should not beep
   - [Large copper GND busbar](#busbars---002770) and GND post on [AltSCC](#altscc-on-old-lcrs---003988)/[Tray Brain](#tray-brain-on-new-lcrs---4679). Should beep (unless [isolated 48V -> 12V converter](https://github.com/directedmachines/customer-support/assets/38078467/f72076cd-beef-42c7-9516-63da1150dc6d) is used)
   - [Large copper GND busbar](#busbars---002770) to 12V post on [AltSCC](#altscc-on-old-lcrs---003988)/[Tray Brain](#tray-brain-on-new-lcrs---004679). Should not beep
   - [Large copper GND busbar](#busbars---002770) to backplane. Should not beep.
   - The GND post on [AltSCC](#altscc-on-old-lcrs---003988)/[Tray Brain](#tray-brain-on-new-lcrs---004679) to 12V post on [AltSCC](#altscc-on-old-lcrs---3988)/[Tray Brain](#tray-brain-on-new-lcrs---004679). Should not beep
   - The GND post on [AltSCC](#altscc-on-old-lcrs---003988)/[Tray Brain](#tray-brain-on-new-lcrs---004679) to backplane. Should not beep
   - [M+ on AUXMC](#motor-controllers---003007) to Backplane. Should not beep
   - [M- on AUXMC](#motor-controllers---003007) to Backplane. Should not beep
   - [M+ on LMC](#motor-controllers---003007) to Backplane. Should not beep
   - [M- on LMC](#motor-controllers---003007) to Backplane. Should not beep
   - [M+ on RMC](#motor-controllers---003007) to Backplane. Should not beep
   - [M- on RMC](#motor-controllers---003007) to Backplane. Should not beep
   - POS post on the Aux Motor to the Motor frame. Should not beep
   - GND post on the Aux Motor to the Motor frame. Should not beep
   - Modem frame to Backplane. Should not beep
   - USB Hub to Backplane. Should not beep
     - If it does beep, disconnect Axle camera, check again. Should not beep.
     - If it does beep, disconnect Right camera, check again. Should not beep.
     - If it does beep, disconnect Caster camera, check again. Should not beep.
     - If it does beep, disconnect Dock camera, check again. Should not beep.
     - If it does beep, disconnect Left camera, check again. Should not beep.

## Frame Sort Pico Tray Diagnosis

Before performing a physical diagnosis, please review [frame sort warning](https://github.com/directedmachines/customer-support/wiki/LCR-Sensor-Troubleshooting#frame-short-detected), including this [presentation](https://dcentralized.sharepoint.com/:p:/s/dCentralizedSystems/Eej4GSVo2HtNpt14TuwlrocBGSeXskhhdiBYJR88X5HeBw?e=9mxoWw)

## Physical Diagnosis
- If one of the above tests fail, use the following steps to locate the issue
   - Note the above continuity testing may not find a short inside a USB device
- Carefully examine all wiring for any breaks, frays, or disconnects
   - ![image](https://github.com/directedmachines/customer-support/assets/38078467/e9688627-fb0a-44eb-9592-3848b49cb920)
- Do a proper shutdown and disconnect all elevator terminals from the Tray Controller (e.g., headlights, modem, usb hub, buzzer, pi power)
  - Check for continuity from the ground of each of these elevator terminals to the frame once unplugged to narrow down the source of the short. 
- If short is in the USB hub or pi, begin disconnecting all USB devices, starting with the side cameras and axle/caster cameras
   - After each disconnect, recheck continuity to see if the issue has been resolved. Kernel logs may also be helpful for internal USB shorts.
   - Use this method to narrow down if a USB device is causing the short
- Disconnect both antenna SMA connectors from the modem and test continuity
- Disconnect motor Anderson connectors from the tray and test for continuity between + and - leads of the 175A Anderson connectors to the frame.
- Disconnect dock anderson from tray and test for continuity between the ground contact plate and the frame
- Disconnect Molex connectors to the linear actuators and test if they are shorted
- The latest 3.3.2 Motor Controller can cause a short if it is screwed down too tightly onto the frame
   - See [This thread in Slack](https://dcentralized.slack.com/archives/C076UJGV4EQ/p1730397566582889?thread_ts=1730135004.969829&cid=C076UJGV4EQ)
   - Loosening or removing the following screw can resolve the issue:
   - ![image](https://github.com/user-attachments/assets/6f0ebfd3-06b3-46ad-a681-d028a714fc69)
- If tray brain + motors + dock are all disconnected and there is still a frame short:
  - do a full LCR shutdown
  - unplug the 350A battery connector
  - test continuity between the GND contact on the batteries and the frame
  - Test MC ground shorts
     - Use a wrench to unscrew the ground connection from each of the motor controller BATT- inputs
     - Once removed test continuity between the BATT- posts and the frame. If shorted, the thermal pad may need to be replaced on that MC. 
- A shorted SCC can cause a frame short 
   - After a full power down, remove the BATT +/- wires from the SCC and test continuity
   - If continuity is found, the SCC is shorted and should be replaced
   - ![image](https://github.com/user-attachments/assets/e6c0941f-077b-4625-84e9-c435b19a6018)
- Intermittent frame shorts can be caused by the aux motor being clogged with grass
   - Remove the aux motor hat and clean grass from the brushes
   - ![image](https://github.com/user-attachments/assets/02708117-ada4-42cb-ab8d-66a5294464ca)


# Parts
Here are the parts referred to on this page:
## AltSCC (on old LCRs) - 003988
- AltSCC refers to the entire board (green) with:
   - GND Post (black)
   - 12V Post (red)
   - Tray Controller Breakout (blue) (arrow pointing to VBUS post)

![IMG_6691 (1)](https://github.com/directedmachines/customer-support/assets/38078467/f8e7bad7-e319-47ea-a5b2-3ca070b91382)



## Tray Brain (on new LCRs) - 004679
- Tray Brain refers to the entire board (green) with:
   - GND Post (black)
   - 12V Post (red)

![Screenshot from 2023-11-29 16-24-57 (1)](https://github.com/directedmachines/customer-support/assets/38078467/5292875a-2955-4128-a978-139278bdd75d)


## Motor Controllers - 003007
- AUXMC (left), LMC (middle), RMC (right) with:
   - M+ (red), M- (black)

![Screenshot from 2023-11-29 16-36-10](https://github.com/directedmachines/customer-support/assets/38078467/c2555db6-c012-4696-89ee-dea79c21fb2c)

## Busbars - 002770
- GND Busbar (left) and 48V Busbar (right)

![Screenshot from 2023-11-29 16-41-03](https://github.com/directedmachines/customer-support/assets/38078467/e6120573-097a-4edd-b02a-64a44626d8d8)
