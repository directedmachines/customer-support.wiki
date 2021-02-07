# Table of Contents
  * [Overview](#overview)
  * [Prerequisites](#prerequisites)
  * [Waypoint Paths](#Waypoint-paths)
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

# Waypoint paths

Previous tutorials covered work areas which are used for open spaces of arbitrary shape. This tutorial covers the creation of a connected graph of waypoints useful when the LCR needs to navigate rows, roads, along fences or features.

![](https://user-images.githubusercontent.com/978440/106844261-eaf6cf80-665c-11eb-91c4-2fbc7062690d.png)

To create a waypoint path

> Touch / click on the **Edit** button to "unfreeze" the plan

> Touch / click anywhere open on the map

> Dialog comes up with options, select "Draw path"

> Touch / click on the map where you want to lay down waypoints. These can be dragged and moved at any time

> To finish path creation touch the last waypoint again, which will bring a dialog to "complete" the path

> You can connect existing waypoints to each other or work areas

[Video of path creation and connection to existing work area](https://photos.app.goo.gl/UvG8MfxfYerLpQsj7)

# Routes

A route specifies a sequence of waypoints and work areas to visit.

## Single Destination
The simplest route is a single destination which is done by simply clicking on a waypoint or the center of a work area.

## Complex Routes
The first step is to clear any existing route or selected destination.

> Touch / click on the **Edit** button to "unfreeze" the plan

> Touch / click anywhere on the map

> Dialog comes up with options, select "Clear Route"

The second step is to select the waypoints and destination to visit. The order you select them, defines the route

> Touch / click on a waypoint or the center of a work area to start the route

> Continue selecting other waypoints or work areas. For work areas touch the center circle, e.g "A0"

> When done with selecting the route touch / click the **Freeze** button

[Video with route clear and creation](https://photos.app.goo.gl/YFe2H2tkxR4wzR81A)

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

