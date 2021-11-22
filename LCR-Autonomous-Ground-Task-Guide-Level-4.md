# Table of Contents
  * [Overview](#overview)
  * [Safety](#safety)
  * [Prerequisites](#prerequisites)
  * [Best Practices](#best-practices)
  * [Complex Routes](#complex-routes)
  * [Next Steps](#next-steps)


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
  * This general rule has to be relaxed when operating in rows. Since the rows are narrow and the LCR will have to rely on its sensors, exclusion areas should be used base don the guidance in the following sections
 * Always observe the robot the first time you design a work area and be ready to stop it and adjust the work area and path if its getting too close to obstacles
 * Do not rely on the robot dynamic obstacle avoidance: The robot can not always see things, especially things close to ground or skinny posts.
 * Do not enable autonomy in areas where there are people and animals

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
When operating in structured rows waypoint navigation plans require waypoints at the entry and exit of each row, with advanced parameters set in the paths insides the rows. A different set of parameters is needed for paths connecting rows. It is **strongly** recommended to manually drive the LCR in each row, once, and analyze the reported telemetry and path in the fleet management UI.

The following general rules should be used as a starting point:

 * Set a waypoint (WP) on the entry of each row, within the row. Repeat for the row "exit". Since the robot can enter from either end of a row an entry is also an exit
 * Set another WP about a **robot + implement length** past the row exit WP, or twice that if possible and connect to the row exit/entry WP.
 * Connect WPs outside the rows to each other, creating a fully connected graph.
 * Limit the number of WPs per plan to no more than 50, to limit computational load on the robot CPU.
 * Create additional plans, to cover different areas, or "blocks" of the rows

# Examples

## Blueberry rows (9ft width)

![Detail of north end of plan, block 4](https://user-images.githubusercontent.com/978440/142871953-83489166-ea2e-48c7-9da9-270126a56ef4.png)

### General design
 > Row width is 9ft plant center to center.

 > As plants mature during the season parameters need to adjusted since they reduce the available open space.

 > In early spring, min required opening is set to the width of the robot, later in the season, we relax this requirement since the plants grow into the row leaving less than 4ft of open space. Since the branches are compliant we allow the robot frame and panel to touch them

 > A plan is created per block (about 20 rows, 600ft long)

 > A path per row terminates just path the physical row end, then a smaller path is created to a WP further out

 > To link rows without hitting plans while exiting and turning, the WPs further out from the row are at least a robot plus mower length away

 > Exclusion areas (red) are created to cover adjacent blocks, to act as virtual barriers.

 > Narrow exclusion areas are set at the entry/exit of each row to create a virtual barrier that extends past the physical row end, so robot does not attempt to turn too early

### Detailed settings
 * The robot uses obstacle avoidance sensors to stay center in rows and poor GPS accuracy can affect performance. To mostly remove GPS influence set the ** min spatial accuracy (mm) ** parameter, on the edge settings dialog, to less than 500mm
 * The obstacle near detection range distance varies per season. In Spring its set to about 8ft, in summer, when fruit has grown and there is closure of the row, its set to 2000 mm
 * The minimum required opening should match the robot implement if wider than robot. This parameter has to be relaxed in the summer so the robot can squeeze through perceived openings just 3ft wide, of compliant branches.

 