## GPS Location Is Wrong

 * Check the USB connection of GPS unit the Raspberry Pi (small computer). It may be hard to determine if the cable is fully inserted because it will likely be partially hidden by LTE modem connection.

 * Make sure the GPS antenna's (magnetic) bottom is on a metal surface and the top has a clear view of the sky (southern exposure is best).

## Telemetry Data Is Not Reporting

 * Check the power connection to the Raspberry Pi. You should see a green LED occasionally flashing. If a solid red LED is on and no green LED ever flashing, then fully disconnect and reconnect power to the Raspberry Pi to reboot. After about 5 minutes, telemetry data should start reporting. **Note:** If your Telemetry Bin is hardwired to the battery, then always disconnect RED/positive wire first. 

 * If no LEDs are visible on the LTE modem, then power to the Raspberry Pi must be disconnected and reconnected. One potential cause of this is that the device is connected (most likely via USB A to Micro USB cable) to a port that does not transmit sufficient power. If you are using a USB A port/cable to power your Telemetry Bin, try connecting it to a different USB port than you tried initially.