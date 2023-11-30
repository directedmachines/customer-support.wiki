# Table of Contents
  * [Overview](#overview)
  * [Symptoms](#symptoms)
  * [Diagnosis](#diagnosis)
  * [Parts](#parts)

# Overview

This page covers diagnosis of a short in the electronics or chassis.

# Symptoms
______________

# Diagnosis
- Use a multimeter to test for the voltages and continuity of the following. A manual of our multimeter can be accessed [here](https://github.com/directedmachines/customer-support/files/13506582/ms8233d.pdf)


## Voltage checks:
- Multimeter setup:
   - Switch to DC Voltage Mode --V
   - Ensure the black lead is connected to "COM"
   - Ensure the red lead is connected to the right hole labeled "VΩHzLive"
- Measure the voltage between:
   - [Large copper GND busbar](#busbars) and large copper 48V busbar. Should read ~50-57V
   - Large copper GND busbar and GND post on AltSCC/Tray Brain. Should read ~0V
   - Large copper GND busbar and 12V post on AltSCC/Tray Brain. Should read ~12V
   - Large copper GND busbar and VBUS post on the [Green/Red Tray Controller Breakout](https://m.media-amazon.com/images/I/81eSRTvW6VL._AC_SL1500_.jpg) (if AltSCC installed). Should read ~5V
   - The GND post on AltSCC/Tray Brain and 12V post on AltSCC/Tray Brain. Should read ~12V
   - The GND post on AltSCC/Tray Brain and VBUS post on the green Tray Controller breakout on AltSCC/Tray Brain. Should read ~5V

## Continuity checks
- Multimeter setup:
   - Switch to continuity mode by rotating to the selector to the option with Ω and then presssing "FUNC"
   - Ensure the black lead is connected to "COM"
   - Ensure the red lead is connected to the right hole labeled "VΩHzLive"
   - The buzzer will sound if the resistance of a circuit under test is less than 100Ω
- Check continuity between:
   - Large copper GND busbar and large copper 48V busbar. Should not beep
   - Large copper GND busbar and GND post on AltSCC. Should beep (unless [isolated 48V -> 12V converter](https://github.com/directedmachines/customer-support/assets/38078467/f72076cd-beef-42c7-9516-63da1150dc6d) is used)

   - Large copper GND busbar to 12V post on AltSCC/Tray Brain. Should not beep
   - Large copper GND busbar to backplane. Should not beep.
   - The GND post on AltSCC/Tray Brain to 12V post on AltSCC/Tray Brain. Should not beep
   - The GND post on AltSCC/Tray Brain to backplane. Should not beep
   - M+ on AUXMC to Backplane. Should not beep
   - M- on AUXMC to Backplane. Should not beep
   - M+ on LMC to Backplane. Should not beep
   - M- on LMC to Backplane. Should not beep
   - M+ on RMC to Backplane. Should not beep
   - M- on RMC to Backplane. Should not beep


# Parts
Here are the parts referred to on this page:
## AltSCC (on old LCRs) - 3988
- AltSCC refers to the entire board (green) with:
   - GND Post (black)
   - 12V Post (red)
   - Tray Controller Breakout (blue) (arrow pointing to VBUS post)

![IMG_6691 (1)](https://github.com/directedmachines/customer-support/assets/38078467/f8e7bad7-e319-47ea-a5b2-3ca070b91382)



## Tray Brain (on new LCRs) - 4679
- Tray Brain refers to the entire board (green) with:
   - GND Post (black)
   - 12V Post (red)

![Screenshot from 2023-11-29 16-24-57 (1)](https://github.com/directedmachines/customer-support/assets/38078467/5292875a-2955-4128-a978-139278bdd75d)


## Motor Controllers - 3007
- AUXMC (left), LMC (middle), RMC (right) with:
   - M+ (red), M- (black)

![Screenshot from 2023-11-29 16-36-10](https://github.com/directedmachines/customer-support/assets/38078467/c2555db6-c012-4696-89ee-dea79c21fb2c)

## Busbars - 2770
- GND Busbar (left) and 48V Busbar (right)

![Screenshot from 2023-11-29 16-41-03](https://github.com/directedmachines/customer-support/assets/38078467/e6120573-097a-4edd-b02a-64a44626d8d8)
