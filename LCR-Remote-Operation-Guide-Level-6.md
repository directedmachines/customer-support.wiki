# Reviewing Autonomous Task Recordings Using Telemetry Data and Image Captures
## Telemetry Data
### On the LCR

### From the cloud

## Image Captures
Image Captures must be enabled in the AGT UI under individual plans by selecting "Configure Auto Task" and setting the recording policy to "color thumbnails", "depth thumbnails", or "color and depth".  

![Recording Policy - color and depth](https://user-images.githubusercontent.com/8184416/183147928-2f2f01c2-d255-4371-91e3-2fb94df392e8.png)

Image captures are large files so they are not synced to the cloud over LTE but are saved locally on the robots for 1 day.

### Copying recordings from an LCR to a PC
Image files can be copied over the local Wifi networked or the LTE network. Over Wifi there are no data charges, over LTE the cost is ~$2/hr assuming:
- 1Hz depth and color image captures (~200 MB/hr)
- $10/Gb for LTE data

#### Using the UI

#### Over using the terminal
The files can be directly copied to a PC using the `scp` command on linux.


### Viewing Image Captures
#### Locally on an LCR
**WARNING** If doing this over LTE large data costs can occur (~$2 per hour of recordings loaded)
1. Go to `https://<ROBOT_IP> :8000/navigation/graphs/<PLAN_NAME>` and enable recordings
2. Click on a waypoint and the recordings when the robot was heading to that waypoint will be displayed.
3. You can right-click on the color/depth images and open in a new tab to see them in full size. 
4. Clicking on an image will open the .JSON data capture associated with that image. 

#### Using a recordings folder
1. Log into the Fleet UI and load the telemetry page for the robot
2. Choose the active plan from the dropdown menu
3. Click anywhere on the map to bring up the options window
4. Drag a folder of the given waypoint name into the options window (e.g. W1) 
5. The images will appear at the bottom of the screen.
6. You can right-click on the color/depth images and open in a new tab to see them in full size. 
7. Clicking on an image will open the .JSON data capture associated with that image. 

Video Example Here: https://photos.app.goo.gl/snpJczRDXqoHpcgJA