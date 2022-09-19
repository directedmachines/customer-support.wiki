# Overview

The LCR comes with an optional electric mowing deck, mounted on the 3PT hitch. This guide describes best practices and maintenance.

# Safety
Before beginning any mower related procedure/maintenance follow the Safety Checklist

## Safety Checklist
 * Estop the LCR
 * Unplug Aux1 Power (The Anderson connector that leads to the mower motor)

# Maintenance

The 48" Mower deck comes with a ribbed belt that is attached to 8 pulleys, providing power to the three blades underneath. A tension pulley, with a spring and eye bolt, provides enough lateral force on the belt to prevent slipping.  Pay attention for wear on flat side such as scratches, fraying on the edges, as well as cracking between teeth or missing teeth on the pulley. Keep pulleys and belt, especially the drive pulley attached to the motor, clear of debris; clean off grass, sticks, dirt, and moisture using a brush, blower, or by hand.

## Belt change
### Belt Specs
 * BX94 V Belt, Rubber, 5/8" x 97" OC
### Removal
 * take a photo or create a diagram to record the route of the belt. Note the direction of the teeth on the belt, and which pulleys the belts rests upon.
 * remove locknut on eyebolt attached to the motor bracket.
 * remove belt carefully, one pulley at a time.


### Installation

 * Slide belt under motor pulley, with teeth facing the pulley. 
 * Pull tight, slide belt onto right-under-motor pulley, repeat on other side. The flat side of the belt is resting on these pulleys.
 * Route the belt onto the rest of the pulleys, in a counter-clockwise motion. On the double pulleys, the belt will rest on the lower pulley. The route of the belt should look like the cardinal directions of a compass or a four-leaf clover.
 * On the tensioning pulley, there should be a spring attached to an eye bolt with a locknut. Attach the eye bolt through the hole on the bracket that is attached to the motor, and secure using another locknut.
Please review the following videos:

https://photos.app.goo.gl/pdcpYdWaDgXxQh5a8s

## Blade Sharpening
<details>
<summary>Click here to expand instructions dropdown</summary>
<br>

#### Follow Safety Checklist Found Above!
#### Don’t Remove Blade
 * Blade should remain on mower through this process 
#### Use Protective Gear Found In Field Kit
 * Eye Protection
 * Ear Protection​
 * Gloves
#### Clean Blade
 * Clean Blade and area near it of grass dirt and other debris
#### Install Disk Guard On Angle Grinder
<img src="https://user-images.githubusercontent.com/80867566/182719854-679c8770-a742-4fa8-9f83-027801fec64e.jpg" height="300" alt="Disk Guard Image">

#### Install ¼" Thick Disk
 * Grinding side of disk should face toward the handle
<img src="https://user-images.githubusercontent.com/80867566/182720174-6d7635be-3c97-4f10-9a88-3a1bf68e7fc7.jpg" height="300" alt="Disk Image">

#### Move to Power Source
 * Park LCR next to power source where you can plug angle grinder into outlet

#### Expose Mower Blades
 * Option 1: Raise 3PT hitch so allow for access below mower deck
 * Option 2: Disconnect mower from LCR and lay it on it's back

#### Sharpen Blades
 * Disk side up, use angle grinder to sharpen top of blade
<img src="https://user-images.githubusercontent.com/80867566/182720535-e1cd2072-659e-4bf6-9ae4-7ace2efaf60c.jpg" height="300" alt="Top Sharpening Image">

#### Clean Spindles
 * Pull off grass tangled around spindle base
<img src="https://user-images.githubusercontent.com/80867566/182720839-971ca281-0e08-4495-94b1-aa92b4981d15.jpg" height="300" alt="Tangled Image">
<img src="https://user-images.githubusercontent.com/80867566/182720893-0c903b57-a096-4100-9d4c-68ed1dda995f.jpg" height="300" alt="Untangled Image">

#### Done
</pre>
</details>

# Troubleshooting
## Mower auto disables when clicked in the manual ui
* Ensure the LCR is enabled in the manual ui
* SSH into the LCR and check for stale host-specific override files for actuators-navigators-default


