# Table of Contents
  * [Overview](#overview)
  * [Safety](#safety)
  * [Prerequisites](#prerequisites)
  * [Best Practices](#best-practices)
  * [Bias mode](#bias-mode)
  * [Snap-to-row mode](#snap-to-row-mode)
  * [Examples](#examples)
    * [Blueberry rows](#blueberry-rows)
    * [Solar rows](#solar-rows)
  


# Overview

This is the fourth tutorial on autonomous tasks. It covers:
* general guidance for plan creation in structured rows
* best practices on path parameters
* routes in rows
* examples

# Safety

Please follow the recommendations below, it is **critical** you do so to reduce the chance of harm to living things and structures
 * Design work areas so they do not include known obstacles.
 * Add exclusion areas around known obstacles, with a **10ft margin** between work area and paths, from the obstacles
  * This general rule has to be relaxed when operating in rows. Since the rows are narrow and the LCR will have to rely on its sensors, exclusion areas should be used based on the guidance in the following sections
 * Always observe the robot the first time you design a work area/path and be ready to stop it and adjust the work area/path if it's getting too close to obstacles
 * Do not rely on the robot dynamic obstacle avoidance: The robot cannot always see things, especially things close to ground or skinny posts.
 * Do not enable autonomy in areas where there are people and animals

# Media

 > [Autonomous mowing in apple orchard](https://www.linkedin.com/feed/update/urn:li:activity:6838999849267003392)

 > [Autonomous mowing in filbert orchard, early spring](https://www.linkedin.com/feed/update/urn:li:activity:6775877191378055168)

 > [Autonomous mowing in blueberry rows, dusk, remote activation](https://www.linkedin.com/posts/georgios-chrysanthakopoulos_autonomous-weeding-computervision-activity-6724930389829324800-1Wc8)

 > [Autonomous navigation in solar row, at night, remote operation](https://www.linkedin.com/feed/update/urn:li:activity:6868221784022482945)

# Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* [Manual Control Guide](LCR-Manual-Control-Guide)
* [Calibration Guide](LCR-Calibration-Guide)
* [Autonomous Task Guide Level 1](LCR-Autonomous-Ground-Task-Guide-Level-1)
* [Autonomous Task Guide Level 2](LCR-Autonomous-Ground-Task-Guide-Level-3)
* User device (phone, tablet, PC) is connected to robot WiFi
* Web Browser is open and robot dashboard page is loaded
* Phone orientation is locked in portrait mode (to avoid page refresh on tilt)
* Safe environment to operate robot away from objects, people and animals

# Best practices

## General guidance
When operating in structured rows, waypoint navigation plans require waypoints at the entry and exit of each row, with advanced parameters set in the paths insides the rows. A different set of parameters is needed for paths connecting rows. It is **strongly** recommended to manually drive the LCR in each row, once, and analyze the reported telemetry and path in the fleet management UI.

The following general rules should be used as a starting point:

 * Set a waypoint (WP) on the entry of each row, within the row. Repeat for the row "exit". Since the robot can enter from either end of a row an entry is also an exit
 * Set another WP about a **robot + implement length** past the row exit WP, or twice that if possible and connect to the row exit/entry WP.
 * Connect WPs outside the rows to each other, creating a fully connected graph if there is a safe path to do so.
 * Limit the number of WPs per plan to no more than 50, to limit computational load on the robot CPU.
 * Create additional plans, to cover different areas, or "blocks" of the rows

## Bias mode

In certain applications we want the robot to be offset from the center of the row. For example if the row is really wide and two passes are required to mow, one close to the structure on each side of the row. The plan supports a per path settings to bias the robot to the right or left. Since "right" or "left" depends on the direction of travel, bias can be set based on which WP is the target when traversing the row.

 > Bias is a normalized value, in percent (-1.0 to 1.0) indicating left (negative) or right (positive) bias towards detected structure.

 > A bias of 20% (0.2) means that instead of staying centered between obstacles to left and right, robot will move 20% closer to the obstacle to the right, while still maintaining enough open space to clear the obstacle.

To set bias:

 * Touch / click "Edit Plan"
 * Touch / Click a waypoint to highlight it, on the row path you want to set the bias, when the robot is moving towards that WP
 * Touch / click the path (light gray, or green line)
 * The path settings dialog is displayed
 * Touch click the left/right bias slider to a percent value. Positive values are bias to right of row, negative to left.
 * Use a conservative percent, less than 20% (0.2) when starting. **Always test with close supervision** when trying bias the first time and be prepared to stop the robot

![Bias set to the right, while heading west, solar rows](https://user-images.githubusercontent.com/978440/142875639-8117a521-a99f-44a9-80f1-7dc9c46e900b.png)

![Bias displayed for selected destination](https://user-images.githubusercontent.com/978440/151728122-572ba6ed-efbd-4396-80a3-983535c8d32f.png)

## Snap to row mode

When in a structured row the robot can use obstacle avoidance to center left to right (short axis of row) and only loosely rely on GPS to determine where it is along the row. To enable this mode, the **min spatial accuracy** setting must be set on the path. When the robot is navigating, the UI will show the robot arrow in blue, meaning GPS is not used for precise positioning. This ability to ignore GPS helps immensely in areas with poor GPS (heavy canopy, under solar panels) since the structure guides the robot path.

 > GPS can be wrong as much as a row width on the orthogonal to row axis.

 > GPS is still used to determine where we are along the axis. If GPS is not available at all, robot navigation will pause

 > On row exit / entry GPS accuracy of at least half the row width is required, for the robot to enter the correct row

![Screenshot of active robot in autonomous mode, "snap-to-row" enabled](https://user-images.githubusercontent.com/978440/151719918-335be72d-dd33-4125-9655-ec567efedd66.png)

# Examples

## Blueberry rows

 > [Video of autonomous navigation in blueberry row, at dusk, remote operation](https://www.linkedin.com/feed/update/urn:li:activity:6868221784022482945)

 > ![Detail of north end of plan, block 4](https://user-images.githubusercontent.com/978440/142871953-83489166-ea2e-48c7-9da9-270126a56ef4.png)

### General design
 > Row width is 9ft plant center to center.

 > As plants mature during the season parameters need to adjusted since they reduce the available open space.

 > In early spring, min required opening is set to the width of the robot, later in the season, we relax this requirement since the plants grow into the row leaving less than 4ft of open space. Since the branches are compliant we allow the robot frame and panel to touch them

 > A plan is created per block (about 20 rows, 600ft long)

 > A path per row terminates just past the physical row end, then a smaller path is created to a WP further out

 > To link rows without hitting plants while exiting and turning, the WPs further out from the row are at least a robot plus mower length away

 > Exclusion areas (red) are created to cover adjacent blocks, to act as virtual barriers.

 > Narrow exclusion areas are set at the entry/exit of each row to create a virtual barrier that extends past the physical row end, so robot does not attempt to turn too early

### Detailed settings
 * The robot uses obstacle avoidance sensors to stay centered in rows and poor GPS accuracy can affect performance. To mostly remove GPS influence set the **min spatial accuracy (mm)** parameter, on the edge settings dialog, to less than 500mm
 * The obstacle near detection range distance varies per season. In spring it's set to about 8ft, in summer, when fruit has grown and there is closure of the row, it's set to 2000mm
 * The minimum required opening should match the robot implement if wider than robot. This parameter has to be relaxed in the summer so the robot can squeeze through perceived openings just 3ft wide, of compliant branches.

## Solar rows

 > ![](https://user-images.githubusercontent.com/978440/142877796-74067af9-a40e-4788-a57d-54b294b1d43f.png)

### General design
 > Row width is 15ft from low side panel to high side vertical supports (north panels in this case)

 > Mowing row width is 9ft, about 12" under low side panel mowing (robot is biased to north so mower goes under panels)

 > Collector posts on south side create a pinch point of just 8ft wide. Bias must be used to clear them

 > A plan is created per inverter block, rows have varying length

 > A path per row terminates just path the physical row end, then a smaller path is created to a WP further out

 > To link rows without hitting panel edges while exiting and turning, the WPs further out from the row are at least a robot plus mower length away

 > Exclusion areas (red) are created to cover adjacent blocks, to act as virtual barriers.

 > Narrow exclusion areas are set at the entry/exit of each row to create a virtual barrier that extends past the physical row end, so robot does not attempt to turn too early

### Detailed settings
 * The robot uses obstacle avoidance sensors to stay center in rows and poor GPS accuracy can affect performance. To mostly remove GPS influence set the **min spatial accuracy (mm)** parameter, on the edge settings dialog, to less than 500mm
 * The obstacle near detection range is set to 3000 mm
 * The minimum required opening is set to 1400 mm which is less than mower width used (closer to 2100mm) since the mower is allowed to go under the low side panels

 > ![Autonomy active, plan view of obstacles to right](https://user-images.githubusercontent.com/978440/142742415-8fab1d39-3df8-4192-92f2-c4dafdbeddf5.png)
