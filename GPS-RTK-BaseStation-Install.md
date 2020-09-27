# Unpacking RTK Shipment
The RTK shipment will arrive with the following items:
- RTK case
- Power source (this can be either a 12V battery charger, if AC is available near the RTK reference mounting location, or a 100W solar panel)
- GPS and Cellular modem antennae

## Remove shipping padding from RTK suitcase
The RTK suitcase has added internal padding during shipping that must be removed prior to use.
- Place the RTK suitcase on a flat, level surface so that the case latches open upward.  Similar to the image below:![this image](media/RTKCaseSwitchOnZoomedOut.jpg)
- Turn the case so that the handle faces you.  Open the two latches on the case.
- Open the case lid.  It should look similar to the image below:![open case](media/RTKCaseInteriorWithShippingFoam.jpg)
- Remove the loose layer of foam in the bottom-half of the case, as shown below:![foam removed](media/RTKCaseInteriorAfterFoamRemoval.jpg)
- What appears to be a random collection of wires and components is actually a cunningly-crafted....no, it's really just a random collection of components and wires at this point.  Make sure the 2 battery leads on each battery are connected.  If they are not, connect them, ensuring red-to-red and black/red-to-black-red.
- The power switch is on the front of the case, to the left of the handle, it is protected during shipping by a plastic cover, as shown below:![power switch cover](media/RTKCasePowerSwitchOn.jpg)
- Remove the yellow tape and the plastic cover, it should look expose the switch, which looks like the following image, when on:![on switch LED](media/RTKCasePowerSwitchWithCover.jpg)
- Close the case and fasten the two latches.  
- Locate the external antennae shipped with the unit.  The flat and hinged antenna should be screwed into the antenna connection on the side of the unit marked LTE or cellular.  It should look like this:![LTE antenna](media/RTKCaseSolarPanelTerminals.jpg)
- The other antenna (GPS) is black and puck-shaped with a long cable attached. Screw the GPS cable into the port that says GPS on the side of the case.
- The remaining antenna that came already attached to the case is for sending the RTK corrections.  It is shown in this image:![LoRa antenna](media/RTKCaseLoRaAntenna.jpg)

## Installing the RTK reference
- The case should be installed in a location that's outdoors and out of direct sunlight, but close enough to the GPS antenna install location to make the cable length work out.  
- Once the RTK case is installed in it's permanent location, attach the power source.

## Installing the Power source
- If you are using the battery charger, you'll be using the red and black connections marked BATT+ and BATT-.  
- If you are using a solar panel, you'll use the red and black connections marked SOLAR+ and SOLAR-.
- These two sets of connections are on opposite sides of the case.
- Note: do not install BOTH solar panel and battery charger on the same unit as this will result in irreparable harm to the RTK reference.

### Installing the Battery Charger
- Unscrew the red and black screw caps marked BATT+ and BATT- on the side of the case.  This will expose brass threaded posts.
- Keep the screw caps for later.  Also remove any washers that may be on the brass threaded posts underneath the screw caps.
- Attach the black clamp from the battery charger to the brass screw cap post marked BATT-.  
- Attach the red clamp from the battery charger to the brass screw cap post marked BATT+.
- Plug the battery charger into wall-power.  It will not start charging until the switch is turned on.  

### Installing the Solar Panel
- Unscrew the red and black screw caps from the terminals marked SOLAR+ and SOLAR- on the side of the case.
- Keep the caps handy.
- There should be two washers left on each brass screw post.  Take the outer washer off of each post, leaving the inner washer in place.
- Attach the solar panel's negative (-) terminal to the SOLAR- brass post, on top of the washer.  Put the removed washer back over the solar panel terminal and screw on the black screw cap to hand-tightness.  Do not over-tighten.
- Attach the solar panel's positive (+) terminal to the SOLAR+ brass post, on top of the washer.  Put the removed washer back over the solar panel terminal and screw on the red screw cap to hand-tightness.  Do not over-tighten.
- After solar panel installation, it should look similar to this image:![solar installation](media/RTKCaseSolarPanelTopView.jpg)
- Alternate view:![solar installation alternate view](media/RTKCaseSolarPanelTerminals.jpg)

## Installing the GPS antenna
- The GPS antenna is best mounted high (~2m or higher) and with a full veiw of the horizon.  
- The GPS antenna is magnetic and should be installed on a piece of metal (magnetic) at least 5cm square.  See this image:![GPS antenna mount](media/RTKGPSAntennaBasePlane.jpg)

# Setting up the RTK station
- Turn on the RTK station by switching the case switch to the left of the case handle to the up position.  The blue LED should be on, as shown in this image:![LED switch on](media/RTKCasePowerSwitchOn.jpg)
- At this point, the physical setup is complete.  The user should contact Directed Machines to schedule the software portion of the setup.  
