# Table of Contents
  * [Overview](#overview)
  * [Safety](#safety)
  * [Prerequisites](#prerequisites)
  * [Troubleshooting](#troubleshooting)
  * [Waypoint Paths](#Waypoint-paths)
  * [Best Practices](#best-practices)
  * [Bad Practices](#bad-practices)
  * [Pulling Implements / ZTR off](#pulling-implements-with-restricted-turn-radius)
  * [Routes](#Routes)
  * [Single Destination](#single-destination)
  * [Complex Routes](#complex-routes)
  * [Converting LCR Motion Trace To Waypoints](#work-or-exclusion-area-copy-and-paste)
  * [Next Steps](#next-steps)


# Overview

This is the third tutorial on autonomous tasks. It covers:
* Waypoint path creation
* route creation
* connecting waypoint paths to work areas
* converting a motion trace (LCR driven manual by user to trace property features) to waypoints

# Safety

Please follow the recommendations below, it is **critical** you do so to reduce the chance of harm to living things and structures
 * Design work areas so they do not include known obstacles.
 * Add exclusion areas around known obstacles, with a **10ft margin** between work area and paths, from the obstacles
 * Always observe the robot the first time you design a work area and be ready to stop it and adjust the work area and path if its getting too close to obstacles
 * Do not rely on the robot dynamic obstacle avoidance: The robot can not always see things, especially things close to ground or skinny posts.
 * Do not enable autonomy in areas where there are people and animals

# Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* [Manual Control Guide](LCR-Manual-Control-Guide)
* [Calibration Guide](LCR-Calibration-Guide)
* [Autonomous Task Guide Level 1](LCR-Autonomous-Ground-Task-Guide-Level-1)
* [Autonomous Task Guide Level 2](LCR-Autonomous-Ground-Task-Guide-Level-2)
* User device (phone, tablet, PC) is connected to robot WiFi
* Web Browser is open and robot dashboard page is loaded
* Phone orientation is locked in portrait mode (to avoid page refresh on tilt)
* Safe environment to operate robot away from objects, people and animals

# Troubleshooting

The AGT User Interface will display various warnings to aid the operator in resolving potentially unsafe plans, diagnosing issues with obstacles and robot health. Please review the [AGT Troubleshooting Guide](LCR-AGT-Troubleshooting) and search that page for any warnings you encounter, before contacting support.

# Waypoint paths

Previous tutorials covered work areas which are used for open spaces of arbitrary shape. This tutorial covers the creation of a connected graph of waypoints useful when the LCR needs to navigate rows, roads, along fences or features.

## Instructions
To create a waypoint path:

> Touch / click on the **Edit** button to "unfreeze" the plan

> Touch / click anywhere open on the map

> Dialog comes up with options, select "Draw path"

> Touch / click on the map where you want to lay down waypoints. These can be dragged and moved at any time

> To finish path creation touch the last waypoint again, which will bring a dialog to "complete" the path

> You can connect existing waypoints to each other or work areas

[Video of path creation and connection to existing work area](https://photos.app.goo.gl/UvG8MfxfYerLpQsj7)

## Best practices

> Satellite images are out of date and of low resolution so placing waypoints using them is risky

> Drive the robot in manual control, creating a trace, then use that trace to place waypoints and paths

> Always observe the robot when laying out a new path and be ready to stop the task. Slight adjustments to plans are expected, required initialy

> Be patient. Use the user interface slowly, use UNDO button when making a mistake.

> Create different plans! Keep plans simple and close in space. Split large distance plans from local, detail oriented plans

> Do not overlap paths. If you want to specify an order of visitation, use our "route" feature

## Bad Practices

> Complex overlapping paths
> Plans with too many (over 10) waypoints. Create a new plan to capture waypoints not often used with each other
> Waypoints too close to physical obstacles or hazards. Keep a 10ft distance

Counter example below: Complex plan, overlapping edges, too large a span causing zoom to be very far to keep all waypoints in view:

![Complex plan with overlapping paths, counter example to best practices](https://user-images.githubusercontent.com/978440/118571651-5f004380-b733-11eb-93a5-2bc5e6c97bd4.png)

# Pulling implements with restricted turn radius

The LCR can pull carts or various implements that require careful turns. For example, if there is a loose connection (chain) pulling the implement the LCR can not zero turn

> ![](https://user-images.githubusercontent.com/978440/131235801-71da4356-6313-4c0f-bdee-289d6587d6ba.jpeg)

To avoid the situation above, disable zero turn and set the turn velocity really low:

> Touch / click on the **Edit** button to "unfreeze" the plan

> Touch / click on **Configure Task**

> Touch / click on the zero turn button, to disable it (circle becomes empty instead of green)

> Touch / click on slider to set turn limit to 45 degrees / sec. Adjust lower if robot turns too sharply.

> ![](https://user-images.githubusercontent.com/978440/132141749-6c9ceb50-1050-4e81-b61d-6f421c267bbb.png)

## Reducing turn radius on polygon work areas

A big factor in pulling implements is to make work areas with obtuse interior angles, essential approximating circles or ellipses. The LCR will then trace the polygon without having to turn sharply

In the image below area A3 is preferred to A4.
> ![](https://user-images.githubusercontent.com/978440/131235800-b7df45aa-f4cd-4c8d-83cb-581ec284ab40.png)

## Effect on path policy

With zero turn off the robot will take wider paths and will very likely miss part of the work area if the interior angles are too sharp or the task speed is set too high. For example:

> ![](https://user-images.githubusercontent.com/978440/132141836-f202bddf-3476-4ab5-af96-9d92948ac30d.png)

# Routes

A route specifies a sequence of waypoints (including work areas). The robot will visit the waypoints / work areas in the order they were added to the route.

## Single Destination
The simplest route is a single destination which is done by simply clicking on a waypoint or the center of a work area.

## Routes between two or more waypoints

### Clearing a route
If a destination or route is already set, the first step is to clear the route

> Touch / click anywhere on the map

> Dialog comes up with options, select "Clear Route"

### Specifying a route
The second step is to select the waypoints and destination to visit. The order you select them, defines the route

> Touch / click on a waypoint or the center of a work area to start the route

> Continue selecting other waypoints or work areas. For work areas touch the center circle, e.g "A0"

> If you touch / click a waypoint already in the route, nothing happens.

[Video with route clear and creation](https://photos.app.goo.gl/tmpNaRM9fm24pfvp9)

# Converting LCR Motion Trace To Waypoints

Using satellite images of a property to define work areas and waypoint paths can be challenging for areas under canopy, obscured in some other way or because the images are out of date. The user can drive the LCR to the exact location they want to mark, then use the user interface to place a waypoint in the current location of the LCR.
In addition, if the user wants to create a waypoint path that parallels some feature (a fence, wall, berm, plant row) they can drive the LCR in manual mode, then convert the entire motion trace to a high resolution waypoint path.

> Touch / click on the **Edit** button to "unfreeze" the plan

> Touch / click anywhere on the faint yellow motion trace, at the start point of the segment you want to convert
> ![](https://user-images.githubusercontent.com/978440/106942637-449cdf80-66d9-11eb-9b06-371499439a8b.png)

> Dialog comes up with options, select "Convert to waypoints and path"
> Touch / click on the end point of the segment
> ![](https://user-images.githubusercontent.com/978440/106942633-436bb280-66d9-11eb-8ee9-9f92be888e80.png)
> Touch / click end point again to bring final dialog, select "Convert to Waypoints and Path".

> You now have a new path between two waypoints, with many waypoints in between that match exactly the motion trace. If the robot has good GPS reception it will now attempt a faithful reproduction of the trace
> ![](https://user-images.githubusercontent.com/978440/106942633-436bb280-66d9-11eb-8ee9-9f92be888e80.png)

> [Video of a portion of a LCR manual motion trace to waypoint path](https://photos.app.goo.gl/Kh1Se3ANDEWsoHfj9)

# Next Steps
[Autonomous Task Guide, Level 4](LCR-Autonomous-Ground-Task-Guide-Level-4)
