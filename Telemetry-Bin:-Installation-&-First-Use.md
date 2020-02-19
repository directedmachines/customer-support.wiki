### Initial Wiring

**Option 1:** Micro USB cable powers the entire Telemetry Bin and can be easily plugged into and unplugged from any standard USB port. The positive attribute of this power supply method is that you can move the device from one power source to another (even a portable battery pack) to track just about any person or asset on the fly. The negative attribute of this method is that most USB ports in automobiles lose power within a few minutes of the automobile powering off.

Option 2: Hardwired power leads can be wired to an automobile's battery terminals - negative >> black and positive >> red. Attach quick disconnect terminals on the Telemetry Bin's power leads and connect to a longer set of 14->16AWG wires that should be wired into the automobile battery in a robust, semi-permanent configuration. Additionally, a single pole, single throw toggle switch can optionally be added between the positive battery terminal and the red wire to allow for powering the Telemetry Bin without requiring disconnection.

### I
Once the unit is powered up *do not* power off until at least 5 minutes have passed since power on. Toggling power quickly will lead to SD card corruption and prevent over the air updates and normal operation. The unit can be powered off at any time after the initial 5 minutes.

### Power Draw
The A2 model draws 0.240A at 14V, so it will deplete 75% of a 12V SLA 50Ah battery in about 150 hours. It is recommended the units are either attached to vehicles that are used and recharged often, or for smaller batteries or vehicles used once every few days, a 20W solar panel is installed and wired to the battery to provide charge during daylight hours.

## GPS Antenna Placement

The GPS antenna should be positioned with the black round surface facing open sky, if possible, and the magnetic bottom surface attached to a metal surface acting as a shield from multi path signals.

## LTE Modem Coverage

The unit supports AT&T, T-Mobile and other telecom providers and does automatic switch to the available service provider in the area. In a moving vehicle telemetry samples might be delayed during roaming changes between carriers but will be sent out when the unit reconnects to the cellular network.