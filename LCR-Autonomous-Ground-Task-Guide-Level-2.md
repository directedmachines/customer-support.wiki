# Overview

This is the second tutorial on autonomous tasks. It covers selecting and dragging the position of a work area plus the use of user defined obstacles (exclusion areas) and more settings relating to work areas

## Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* [Navigation Guide](LCR-Navigation-Service-Guide)
* [Calibration Guide](LCR-Calibration-Guide)
* [Autonomous Task Level One](LCR-Autonomous-Ground-Task-Level-1)
* User device (phone, tablet, PC) is connected to robot WiFi
* Web Browser is open and robot dashboard page is loaded
* Phone orientation is locked in portrait mode (to avoid page refresh on tilt)
* Safe environment to operate robot away from objects, people and animals

## Selecting a work area to adjust position

Before any work area or exclusion area can be modified, you must select it, by clicking / touching it first. This will up a dialog with area settings, which you can close.

1. Touch / click on the **Edit** button to "unfreeze" the plan
1. Touch / click on the gray/transparent part of the work area polygon, **not** its center.
1. Dialog comes up with settings. Close dialog
1. Touch and drag anywhere on work area (again, avoid the center arrow icon) to drag the area
1. Touch and drag any corner circle to adjust the area shape.
1. When done with changes touch / click the **Freeze** button

![Video with area position adjustment, disabling motion path so area can be selected](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialAGTUIWorkAreaClickAndDrag.mov)

## Exclusion areas

An exclusion area is a polygon with any number of sides that describes an area that the robot should avoid.

**Safety Note** - Due to GPS noise or limitation of other sensors, always draw a larger area, one with at least six foot safety margin around the physical obstacle or region you want the LCR to avoid. The LCR will keep at least six feet away but obstacle avoidance parameters can be changed by the user so careful trial and error is required.

[Video of drawing an exclusion area](https://photos.app.goo.gl/CbM9MFF7DQvPaLmZ9)

### Examples

* [Three sided exclusion area, row scan work area](https://photos.app.goo.gl/jQp9UEhSC7vt4iT6A)
* [Two sided, arrow shaped exclusion area, spiral work area](https://photos.app.goo.gl/ii9G5JbwmYPTtWPz6)
* [Two sided, L-shaped exclusion area, row scan work area](https://photos.app.goo.gl/oHNmL4c51FAPPs7t8)


