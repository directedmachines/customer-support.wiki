# Overview

The TLBN telemetry module consists of the following components:
 * a small board computer with several interconnects for extensibility: USB, I2C, SPI, serial/UART, GPIO (digital I/O) 
 * a LTE/4G/3G/2G modem with WiFi Access Point capabilities
 * a multi constellation GPS plus high gain antenna
 * inertial measurement sensors (accelerometer, magnetometer, gyro)
 * temperature, humidity and barometric pressure sensors
 * a 12V to 50V DC->DC down converter powering the 5V logic circuits (computer, modem, sensors) from a battery (50V is the absolute max so do not use higher than a 36V nominal battery stack)

![TLBNA2](https://user-images.githubusercontent.com/59940201/74787249-8d0e8380-5263-11ea-83a8-edd7622b8305.jpg)

## Wiring

The A2 case will have two power leads coming of the side that should be wired to the battery negative (black) and positive (red) terminals. A single pole, single throw toggle switch can be used on the red wire to toggle power. Attach quick disconnect terminals on the short power leads and attach to a longer set of 14->16AWG wires that are then wired into the power source (battery) in a robust, semi permanent configuration.

### Power Toggle
Once the unit is powered up *do not* power off until at least 5 minutes have passed since power on. Toggling power quickly will lead to SD card corruption and prevent over the air updates and normal operation. The unit can be powered off at any time after the initial 5 minutes.

### Power Draw
The A2 model draws 0.240A at 14V, so it will deplete 75% of a 12V SLA 50Ah battery in about 150 hours. It is recommended the units are either attached to vehicles that are used and recharged often, or for smaller batteries or vehicles used once every few days, a 20W solar panel is installed and wired to the battery to provide charge during daylight hours.

## GPS Antenna Placement

The GPS antenna should be positioned with the black round surface facing open sky, if possible, and the magnetic bottom surface attached to a metal surface acting as a shield from multi path signals.

## LTE Modem Coverage

The unit supports AT&T, T-Mobile and other telecom providers and does automatic switch to the available service provider in the area. In a moving vehicle telemetry samples might be delayed during roaming changes between carriers but will be sent out when the unit reconnects to the cellular network


# Troubleshooting

## Symptoms

### GPS location is wrong

 * Check USB connection of GPS unit to compute module: It might be hard to determine if its fully plugged in (it will be partial hidden by USB cable of LTE modem)
 * Move GPS antenna puck in a location with clear sky view (southern exposure is best)
 * Make sure GPS antenna magnetic side (bottom) is on a metal surface, with top plastic facing towards the sky

### Telemetry reporting has stopped

 * Check power connection to the unit, verify green LED on compute occasionally flashes. If solid RED LED is on with no green LED ever toggling, disconnect power (always disconnect RED/positive wire first) then reconnect and wait 5 minutes for first report

 * If no LEDs are visible on LTE modem or compute module, power must be disconnected. Reconnect and verify compute module turns on.

# Future versions

A significantly smaller unit will be available soon with reduced power draw and almost half the physical volume.