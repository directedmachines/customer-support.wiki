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

 * Implement Width (found in AGT Settings) - Defines the width of the robot + implement and guides OA in finding openings and structure. If this settings is not accurate, the LCR will **not be safe to operate**
 * Detection distances (X,Z) - Define the active region of detection (X is left/right, Z is forward). Set through parameter domains and visualized in through the point cloud visualization UI
 * Obstacle height min/max - Define the height of obstacles that will be considered during motion, set through parameter domains

In environments of high grass / brush, O.A will prevent autonomy, unless the user overrides default behavior in work area settings, or parameter domain.


