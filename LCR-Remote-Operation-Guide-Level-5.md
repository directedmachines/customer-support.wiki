# Table of Contents
  * [Overview](#overview)
  * [Prerequisites](#prerequisites)
  * [Connectivity](#connectivity)
  * [Troubleshooting](#troubleshooting)
  * [Safety](#safety)
    * [Pre Checklist](#pre-checklist)
    * [Post Checklist](#post-checklist)
  * [Plan Design](#plan-design)
    * [Fixed solar rows](#fixed-solar-rows)
    * [Wide rows (nursery)](#wide-rows-nursery)
    * [Tracked solar rows](#tracked-solar-rows)
    * [Open Areas](#open-areas)
  * [Remote Manual](#remote-manual)
  * [Media](#media)
    * [Solar rows](#solar-rows)
  


# Overview

This is the fifth tutorial on autonomous tasks focusing on remote operation of a LCR (anywhere in the world, not co-located with operator) through a secure internet connection. It covers:
* Safety checklists before autonomy or manual control is enabled, and checklists before connection is terminated to ensure LCR is left in a safe and secure state
* Autonomous remote operation in a structured environment (solar rows)
* Manual control remote operation (WIP)

# Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* [Manual Control Guide](LCR-Manual-Control-Guide)
* [Calibration Guide](LCR-Calibration-Guide)
* [Autonomous Task Guide Level 1](LCR-Autonomous-Ground-Task-Guide-Level-1)
* [Autonomous Task Guide Level 3](LCR-Autonomous-Ground-Task-Guide-Level-3)
* [Autonomous Task Guide Level 4](LCR-Autonomous-Ground-Task-Guide-Level-4)
* A high quality internet connection through a VPN, with low latency and stable connectivity (VPN does not reconnect often)
* Chrome Web Browser with only the specified tabs open
* Chrome Web Browser is the only active operating system application
* A focused operator without any cognitive impairment, with no distractions. You **must** operate in a distraction free environment during LCR remote operation

# Connectivity
* First use [this guide](https://dcentralized.sharepoint.com/:x:/s/dCentralizedSystems/ETlO_p89xEdEpD3cU2AIeW0BZrLuKisrFK1qux5zf835hA?e=JzgEAy) to download and connect to the VPN.  
* Set an alarm for yourself for every 1hr and 50 minutes (or less). The VPN will close every 2 hours, so you must disconnect and reconnect before the timer gets to 1:59:59.  
* In one browser tab, load the AGT UI
  * IPADDRESS/navigation/autonomous-ground-tasks/default/ui/
* If robot user interface is not loading, give it 3 minutes, then refresh. If still not loading, contact software team member.

A healthy VPN connection will have the following display, in the statistics tab of the AnyConnect client window

![Screenshot from 2022-09-30 12-39-54](https://user-images.githubusercontent.com/978440/193345368-675dc754-0f8f-459d-8944-88ecd536c34c.png)

# Troubleshooting

The AGT User Interface will display various warnings to aid the operator in resolving potentially unsafe plans, diagnosing issues with obstacles and robot health. Please review the [AGT Troubleshooting Guide](LCR-AGT-Troubleshooting) and search that page for any warnings you encounter, before contacting a software team member.

# Safety

**Awareness** of the following is the absolute most important aspect of remote operation, before, during and after autonomy:

 * LCR state
   * sensor health
   * battery state
   * actuator health
   * LCR location and orientation
 * Operational environment
   * weather
   * current distance from obstacles 360 degrees around LCR
   * presence of animals or humans


The operator must use the user interface published by the robot to gain awareness of the LCR state and the environment, before enabling autonomy or doing remote manual control. As a first step, they need to create the proper window layout:

1. Using a new tab on the web browser, navigate to the Autonomous Ground Task UI
1. Click / Touch Synchronize in the Task Settings Tab. You **must always** synchronize robot plans before remote autonomy
1. Center the AGT browser tab in the middle of the screen
1. Click / Touch the Obstacle Avoidance Visualization icon on the bottom of the screen, to bring up a new tab, and place in a new window, on the right of the AGT tab, so both are visible
1. Operator's dashboard should similar to the image below

![Screenshot from 2022-09-26 13-09-52](https://user-images.githubusercontent.com/978440/193359128-dc4d1ede-d9b5-4553-8549-6f9f4b409c39.png)


## Pre checklist

Using the user interface windows, the operate first should determine LCR state:

* Verify magnetic orientation
  * Orientation of green LCR icon is aligned with row - ![](https://user-images.githubusercontent.com/978440/178157425-fe03e1a0-8ae3-4d8a-8e71-e2e1dab7a73c.png)
  * Compass indicator matches orientation - ![](https://user-images.githubusercontent.com/978440/178125490-8460538a-597c-44a3-9d5d-bd5541d4bd71.png)
* Verify position of LCR (green arrow) in relation to satellite map and plan entities (path, waypoints, work area). It is essential the LCR is on the part of the plan you expect it to be, before initiating autonomy. In the image below, notice:
  * The LCR direction is aligned with the row,
  * It is inside a parameter domain
  * Its location is on the path or inside the work area. If the LCR is not near a WA, WP or path, you might need to carefully drive in manual mode, to get it close
  * ![](https://user-images.githubusercontent.com/978440/178157427-99145152-0e5a-4bec-8632-514aee5171c2.png)
* Verify color and camera views, displayed on the upper right (or center) of the AGT UI.
* Verify views refresh about once a second
* Check the reverse direction camera, to ensure an object or animal/person is near the near of the LCR. You can use the Manual Control UI (touch / click gamepad Icon, set Axle or Caster FWD as direction) then return to the AGT UI.
* Touch / Click on task settings and verify
  * Active direction selected (Casters vs Axle FWD)
  * task speed - do not exceed 20% in structured environments unless authorized; start with 15% if it is the first time
  * Obstacle policy - in structure, it should be set to AVOID, to prevent false positive stops - ![](https://user-images.githubusercontent.com/978440/178157429-0b8ff3b3-e892-4918-9ca6-06b2485f8c80.png)
  * Zero turn is disabled so we do not attempt in place rotation, mid row - ![](https://user-images.githubusercontent.com/978440/180908444-c3f4cec0-cc30-4471-b507-c6204bc942ce.png)
* Using the Obstacle Avoidance Point Cloud visualization page, verify
  * Point cloud updates at 1 Hz
  * Expected physical structure is displayed as a collection of points on the expected side of the LCR
  * If bias is enabled, expext the yellow "obstacle" pyramid to be overlapping the implement bounding box
  * The obstacles should **never** intersect or be less than 0.5 meters from the LCR bounding box and/or implement box
  * A nominal view of the point cloud, with a solar panel low edge on the left side is shown below
  * ![](https://user-images.githubusercontent.com/978440/178157453-63349e9c-0c9e-496c-84a8-b4ec08e4df8e.png)
* **Have a Buddy (peer operator) verify the robot and environment look good!**

Before continuing, a destination must be selected, so additional information is displayed in the AGT UI.

 1. Select a destination by clicking the target work area (WA) or waypoint (WP).
 2. Verify the target is indicated in the text label, above the green "Start" button and is also displayed in red
 3. You **must** ensure the correct target is selected, otherwise the LCR might attempt an in place turn and damage objects close to it.
 4. Once a target is a selected, the LCR green icon will display text indicating the turn and translation speeds, once autonomy starts (x,z)
 5. If the turn speed is above |0.05| do not start autonomy, seek advice

AGT UI expected display with target selected, notice (0,0.19) indicates zero x and 0.19 (19%) translation
![](https://user-images.githubusercontent.com/978440/178162353-990b904c-92fe-469a-89d9-ffd8f549c49f.png).

If no warnings are displayed in the AGT UI screen, the LCR appears the proper distance from obstacles, or next to no obstacles, it is now appropriate to start autonomy.

 > Pay close attention once starting autonomy that LCR behaves as expected. Any sudden deviation from expected orientation, sensor refresh issues, warrants immediate stop.
 > The LCR will self stop or pause faster than a remote human operator, for a large number of conditions
 > The human operator must maintain a top level awareness of the LCR behavior and environment, and stop autonomy if the situation changes (for example, humans, or animals are seen in the distance
 > **Critical points that demand extra attention are row exits and entries**

## During Operation

If LCR autonomy is enabled make sure windows remain visible. If operator must pause operation to perform a different task or leave their computer, they must follow the Post checklist, and repeat the Pre checklist upon return.

 > **Do not leave browser tabs with streaming camera images, it wastes cellular bandwidth and incurs costs**

## Post checklist

After remote operation is complete, the operator must:

 * Verify LCR is stopped and AGT is in disabled state
 * LCR is not blocking access or in a dangerous position (close to moving traffic)
 * Using the fleet management UI, verify LCR is reporting telemetry and its position is where expected
 * Close all browser tabs for the LCR - leaving windows open incurs cellular traffic and costs per minute
 * Post on slack, in appropriate channel, any notes relating to operation and open Issues as necessary.

# Plan Design

## Fixed Solar Rows

 1. Parameter domains must cover all WPs and paths. All autonomy must happen within a domain
 1. Use a WP on row entry and row exit, which will force the robot to stop, before exit. WP can be placed on last panel before row exit
 1. Verify Task Settings are correct, implement width is accurate. For example, 84" deck should use 2100 mm for width

Examples of domain covering solar row plan, with WPs on row entries and exits

 > ![](https://user-images.githubusercontent.com/978440/178618519-021dbe25-6aaa-44b8-aa8c-132a90675497.png)
 > ![](https://user-images.githubusercontent.com/978440/178618513-90fa6428-0bd5-443e-9a0d-63ee19f3a11e.png)

### Parameter Domain Settings

 > Set heading error threshold, so AGT stops when orientation of LCR is wrong
 > Set Obstacle Avoidance active detection region parameters to detect structure (min and max height, X and Z distances)
 > Click / Touch **Commit Changes** to save changes for the domain

#### Examples
 * ![](https://user-images.githubusercontent.com/978440/178620794-ce6d8c85-8a07-4011-a5bb-d262c116ad92.png)
 * ![](https://user-images.githubusercontent.com/978440/178619329-3956ebdf-7ae3-4d85-ab25-5e3ae30d12b5.png)

### Under panel low side Bias
Use Bias (see AGT Guide 4), so the robot follows the low side panel edge, and stops if it can not see it. Assuming low side panel edge is on north side of every row, going west bound bias is positive (and small, less than 0.10 usually), east bound negative
 1. West bound (270) bias in MM, positive, to 45% of mower width (for example, +1000mm for a 2100mm wide mower)
 1. East bound (90) bias in MM, negative 45% of mower width
 1. Always start with larger bias distance, do some autonomy, adjust.
 1. Obstacle min height should be 300 mm and max height 1200 mm
 1. Obstacle detection distance Z should be 4500 mm
 1. Obstacle detection distance X should be at least 3000 mm
 1. Click / Touch **Commit Changes** to save changes for the domain

#### Examples
 * ![](https://user-images.githubusercontent.com/978440/180331321-12bd1a49-e432-4a8a-89bc-5ff763e9f881.png)

### Under panel high side
Use Bias (see AGT Guide 4), so the robot offsets from centerline towards the underside of the high side panels ( cavity where robot can fit under)
 1. West bound (270) bias in MM, negative, set to amount of offset from low side panel lip. For example, on a 16ft row, a 2000mm offset towards the high side is OK 
 1. East bound (90) bias in MM, negative, similar amount as west bound.
 1. Since you are offsetting away from low side panel edge, start with a number that is no more than 120% of half the mower width. This will offset the vehicle a little bit, then you can iterate
 1. Obstacle min height should be 300 mm and max height 1200 mm
 1. Obstacle detection distance Z should be 4500 mm
 1. Obstacle detection distance X should be at least 3000 mm

## Tracked solar rows

Tracked solar panels change their position as the sun moves through the sky posing a different set of challenges. In addition, the co-linear support posts are about 10m apart, at the limit of the depth sensor range, so when the panels are parallel to ground, default sesnor settings do not detect any obstacles, when robot is centered and in between one set of posts.

The solution is to have the depth sensor active region contain more of the sky so we see the panels **above** the robot.

### Depth camera settings

Navigate to the realsense-camera-casters-depth (and front-depth) UI
* Set the top of the active region to 30% (so we see more of the sky)

![Screenshot from 2022-10-11 14-31-05](https://user-images.githubusercontent.com/978440/195204865-0fe540b2-cd0e-402b-8848-b25684a1e7c5.png)


### Parameter domain settings

* set X detection distance to 4000mm
* set Z detection distance to 6000mm
* set bias to match distance to panel surface, or panel lip, if panels are horizontal/parallel to ground. That value will change through the day, use different plans for different times of day
* set max obstacle height mm to 2000mm
* set minObstacleHeightMM to 900mm
* set minSpatialAccuracyMM to 500mm (to disable GPS 2D localization while in rows)

## Wide rows nursery

Wide nursery rows are placed as such to give the trees room to grow. These sites will ideally be using a wide mower with trimmer extensions to do a single pass per row.

### Parameter domain settings

* Axle AUX power to 64% in this case, but adjust based on the growth being mowed
* set minSpatialAccuracyMM to 1000mm (to enable GPS 2D localization while in rows)
* set heading error threshold degrees to 52
* set obstacle detection limit (Z) to 9500mm
* set obstacle detection limit (X) to 4200mm
* set min obstacle height to 820mm
* set max obstacle height to 1500mm
* ensure 4 bias settings are off or set to 0

## Open Areas

Open work areas can be any polygonal shape and size, but best practices follow this approach for an work area:
  * Draw your exclusion areas first.
  * Then break the remaining work area down into 4-sided polygons, without any angles that are too acute.
  * Leave 2-3m or so gaps between these work areas and the initial exclusion/hazard areas.
  * Polygon sides should be limited to 50m x 50m maximum, otherwise you lose too much progress when adjusting boundaries mid-mow.
  * Link the polygons like waypoints, in an order that does not send the LCR through an exclusion area while going from one to the next.
* Bad and good example comparison:  
![open area polygons](https://user-images.githubusercontent.com/59752324/179086231-f6dcc530-ed4a-4e46-adfe-e8e88f3805e9.png)
* Always closely monitor the first perimeter pass in a work area, to make sure boundaries are safe and where you want them in the real world.
* When rough mowing open areas for the first time, the robot may stop on a false positive. If this occurs, it will say "Unsafe to move" or "IDLE". In this case, do the following:
  * Open Manual UI
  * Disable OA
  * If color image loads, but you see close obstacles that you can mow down, its a false positive
  * with OA disabled in Manual, go to AGT, and resume autonomy, if you are doing Open Area mowing with obstacles disabled
  * Screenshot:
![WY false obstacles on first open pass](https://user-images.githubusercontent.com/59752324/179086295-e4f1fa0d-1db8-4ce9-98f8-322c4e7073ba.PNG) Here you can see a scenario in which the obstacles in front of the camera can make it believe the camera image is corrupted/unreliable.

# Remote Manual

It is strongly recommend you use the keyboard to control the robot when operating it remotely. See the [remote operation](https://github.com/directedmachines/customer-support/wiki/LCR-Manual-Control-Guide#Remote-Operation) section of the Manual Control Guide.

In general:
  * There is a delay in movement, so operate it like NASA operating a remote craft. Do one second of thrust input, then see what the result is, then do another thrust input, then see what the result is.
  * you can use the keyboard A,D keys for small turns, and W,S for small forward, backward translation
  * In the Settings for manual, pay attention to **turn sensitivity**: you might need to increase it to 25% (0.25) so robot responds
  * ALWAYS leave OA on when doing remote manual
  * If connectivity is bad, and image not updating, use the point cloud visualization, assuming it is updating at 1Hz, to very slowly rotate / move robot, observing the cloud points


![Screenshot from 2022-09-30 15-06-22](https://user-images.githubusercontent.com/978440/193363245-22c99e67-06c4-4f85-b750-9ff251552a14.png)


![Screenshot from 2022-08-09 10-46-56](https://user-images.githubusercontent.com/59752324/183734240-9567d392-df8c-48fa-ba5a-f65f41dd4951.png)

# Telemetry
At the end of each day of AGT, screenshot last 12 hours of telemetry and add to relevant album to show progress.

## Fixed Solar Rows
 > https://photos.app.goo.gl/BPPaa6T3qAKhuKZv9











