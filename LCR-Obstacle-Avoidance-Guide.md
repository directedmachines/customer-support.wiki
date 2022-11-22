# Table of Contents
  * [Overview](#overview)
  * [Configuration](#configuration)
  * [Visualization](#visualization)

# Overview

The Obstacle Avoidance (O.A) Path planner is a SW component used for both manual and autonomous navigation. It integrates several sensors to provide the following functionality

 * Avoid obstacles in the direction of motion
 * Integrate virtual obstacles with physical obstacles, and avoid them, using GPS and IMU data (magnetic heading, odometry) to localize the user defined exclusion areas in relation to robot position
 * Navigate in the presence of structure (rows), using visual cues, eliminating the need for global sensors (GPS, IMU mag)

Obstacles that might seem as benign (robot can go through them) will often cause the robot to react and stop motion. The O.A planner has several layers of filtering to eliminate false positives but it is a very conservative planner, so user defined settings a required to overcome certain situations.

## Prerequisites

 * [First Use Guide Safety Section](https://github.com/directedmachines/customer-support/wiki/LCR-First-Use-Guide#safety)
 * [Exclusion Areas / AGT Guide 2](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-2#exclusion-areas)
 * [Parameter Domains / Bias](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-4#parameter-domains)

# Configuration

The O.A planner is configured through the use of [parameter domain areas](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-4#parameter-domains) overlaid with the waypoint and work areas.
Key configuration parameters are also defined in the AGT task settings and summarized below

 * **Implement Width** (found in AGT Settings) - Defines the width of the robot + implement and guides OA in finding openings and structure. If this setting is not accurate, the LCR will **not be safe to operate**
 * Detection distances (X,Z) - Define the active region of detection (X is left/right, Z is forward). Set through parameter domains and visualized in through the point cloud visualization UI
 * Obstacle height min/max - Define the height of obstacles that will be considered during motion, set through parameter domains

## Rows
The LCR uses depth vision to detect structure, allowing it to operate in GPS denied environments, or when magnetic anomalies are present. It can avoid both static and dynamic obstacles within the field of view of its depth sensors. It requires careful configuration however, for best results, in challenging environments.

For structured row navigation, please review [AGT Guide 4](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-4) and [Remote Operation Guide 5 plan design](https://github.com/directedmachines/customer-support/wiki/LCR-Remote-Operation-Guide-Level-5#plan-design).
Orchards and solar installations need careful plan design and O.A parameter configuration. They usually require at least one day of tuning, before autonomy can run reliably in rows, assuming rows are homogeneous.

## Open areas

Open area mowing requires different configuration of O.A parameters, compared to rows.

### Tall grass / first mow
If the area has not been mowed, tall grass is present, the LCR should be supervised during the first mow.
 
> **Never** enable autonomy in high grass if animals or people are present.

The following settings will need to be set, for autonomy to proceed in areas with high vegetation:

 * Draw a parameter domain that covers the work area
 * Edit the parameter domain by clicking on it 
 * Set min obstacle height to the height of vegetation. Do not set above 900mm. If its higher than 900mm, you will need to use a different setting
 * Set max obstacle height to 1300mm so we can see taller plants and structure.
 * The LCR will collide with anything below 900mm, including grass and anything hiding inside it. Never use these settings unless you are taking responsibility for supervising the LCR closely and stopping it.
 * Click "Close" to save the parameter settings

Even with the settings above, the LCR might refuse to move in overgrown areas. For those cases, you can set the "Obstacle Type" parameter in "Configure Task" Settings, in AGT, to **user-defined*. The LCR will now only consider exclusion areas as obstacles and ignore physical obstacles.

# Visualization

The O.A Point Cloud Visualization UI, accessed through an icon on bottom right of Manual and AGT UI, offers insights into O.A behavior.

 > <img width="271" alt="Screen Shot 2022-08-03 at 8 24 51 PM" src="https://user-images.githubusercontent.com/978440/182756430-f12c705d-802c-403d-b364-3f20b36d680a.png">

## Coordinate system

The robot uses a **left handed coordinate system**, where:
 * the left thumb pointing up is the Y axis + (towards the sky, away from ground)
 * index finger pointing forward and parallel to ground is towards Z+, away from active camera, leading edge of robot
 * middle finger points right, to X+, right side of robot, for active orientation

If an obstacle appears to the right of center of the concentric circles, and towards the top of the image, then its to the front and right of the ** active direction of motion (Axle vs Casters FWD) **.

## Left and Right obstacle Goal Posts

The yellow text at the bottom of the point cloud visualization indicates 3 key pieces of information

* The velocity O.A is suggesting to the planners, based on the obstacles detected:
  * X scalar is the turn magnitude, with negative being a left turn, normalized in the [-1,1] region
  * Z scalar is the translation magnitude, always a positive number in [0,1]. Its value is proportional to opening between obstacles, closest obstacle and other parameters. The value can be multipled by robot top speed to get a meters/second number
* The left "goalpost" or obstacle - the X and Z values indicate what average position from the point cloud, on left of robot, we will use to make decisions. If a far obstacle is of the left of robot center and in the way of the robot + implement, then its left X value will be less than the implement width / 2. For example, an obstacle at -1000mm is 1000mm to the left of the robot, and if the implement of the robot is 2200mm, then, robot + implement will likely *run into the obstacle*
* The **right** "goalpost", same applies in terms of X and Z values, but this time, the value for X will be positive to indicate obstacle is to the right of robot 

See example of a far obstacle, intersecting robot "width", but far and to the left

<img width="473" alt="Screen Shot 2022-10-10 at 10 08 02 AM" src="https://user-images.githubusercontent.com/978440/194929422-29b9517f-d1ae-4011-a38c-b427817a9182.png">


## UI Controls

Use the mouse or touch screen to rotate the visualization or zoom in / out.

## Grid

The grid indicates 1 meter intervals

## Active Detection Region

The green rectangle is the active region where obstacles will be considered:
 * obstacle height min and max defines the height of the active region and its distance from the ground plan
 * detection distance Z defines the length of the rectangle and how far the LCR will consider obstacles before making decisions
 * detection distance X defines the width of the rectangle and how far to the left or right the LCR will consider obstacles

## LCR plus implement Convex Hull

The light brown rectangles represent the LCR frame and implement.

> Please note the implement size: if it appears small, the Implement Width was not set properly in the AGT Settings, a critical parameter for safe navigation

Image below shows LCR in Axle forward mode (implement mounted in 3PT), about 2.5m wide, with obstacle to the right

![Screen Shot 2022-07-31 at 2 04 22 PM](https://user-images.githubusercontent.com/978440/182759157-cf96a677-9ba7-4d50-9b02-7c59fa933118.png)


## Examples

 > View of point cloud from the top, zoomed out. Note obstacle to right and front

<img width="800" alt="Screen Shot 2022-08-03 at 8 32 07 PM" src="https://user-images.githubusercontent.com/978440/182757530-dc445772-7280-497e-9d44-4da1a65422a2.png">

 > Zoomed in view, rotated to right, with actual color + depth image showing obstacle (another LCR!)

<img width="800" alt="Screen Shot 2022-08-03 at 8 38 39 PM" src="https://user-images.githubusercontent.com/978440/182757951-84bcb926-222b-4bd5-b1aa-0af41262a8df.png">

 > AGT view showing a exclusion area on left of robot, with physical obstacle to the right, with point cloud to the right

<img width="1200" alt="Screen Shot 2022-08-03 at 8 44 21 PM" src="https://user-images.githubusercontent.com/978440/182758551-8299ea13-f77f-42af-b271-b4236e0eed16.png">

Exclusion areas will be visualized as "walls" since they are projections of areas onto a depth profile, merged with physical obstacles. If the robot is inside an exclusion area, they will appears as a tight circle of obstacles right next to the robot




