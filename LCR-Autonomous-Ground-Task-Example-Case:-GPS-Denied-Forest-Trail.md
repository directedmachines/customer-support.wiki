# Table of Contents
  * [Overview](#overview)
  * [Approach](#approach)

# Overview
This guide goes over establishing a plan in tough, GPS denied, brush/forest roads, using Demeter in North Carolina as our example.

# Approach
The area in question that needed to be traversed was a 300+m forest trail surrounded by tall trees that had poor GPS signal.
We drove the LCR down the trail to get a heatmap to place waypoints on.
Then set up a parameter domain over the path to tune the obstacle avoidance parameters.

![demeter stats](https://user-images.githubusercontent.com/59752324/204413565-3b09e80c-5a0d-408f-81bb-e1df04f716ed.PNG)

As shown above, the following parameters were used in the Parameter Domain
* min spatial accuracy ~400 mm
* obstacle detection limit (Z) ~6000 mm
* obstacle detection limit (X) ~3400 mm
* min obstacle height ~440 mm
* max obstacle height ~1600 mm
* min obstacle width ~45 mm

![](https://lh3.googleusercontent.com/pw/AL9nZEXKjzvh1dgowQUDiQRT8Y9-cKVgj9mvo_9fUdRfibNP5hggO5rS95E37yiIBWKloU2LbPXjgIBsFugBD_MTtNsv-QZgAQGCMIrtiPOp1d6X3JzqqjtTzIabh-jgTf5yvwue-AE0rQQ8E7okk0wk_kK3SA=w1600-h679-no)

GPS is disabled, so we use POMDP esitmation mode with Obstacle Avoidance on. For more on POMDP (Partially Observable Markov Decision Process), see the "Topological Probabilistic Navigation" section at https://directedmachines.com/technology.html

Video of result: https://photos.app.goo.gl/HzuFAuAMMuyBHXhc7