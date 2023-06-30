# Table of Contents
  * [Overview](#overview)
  * [Telemetry Details View](#telemetry-details-view)

# Overview

The Directed Machines fleet management portal enables detailed analysis of robot telemetry: work done, energy use, distance travelled, with work plan overlays, multi robot reports plus a rich query language for searching across the hundreds of metrics each robot reports.
This tutorial is an introduction to the telemetry user interface.

# Telemetry Details View

To inspect robot telemetry, click on the robot icon you want to inspect, in the fleet management list
![Fleet view](https://user-images.githubusercontent.com/978440/91235201-e57a7e00-e6e9-11ea-8c43-206eb67b8770.png)

In the robot specific page, called the Details View, click on the "Inspect Telemetry" button to expose the following controls.
A heatmap will not be displayed until a time span has been selected and you click refresh.
All times and dates use GMT in the format: YYYY-MM-DDTHH:MM:SS (I.E. "2023-06-28T10:32:00")

![Telemetry Settings](https://github.com/directedmachines/customer-support/blob/master/documentation/media/TelemtryData1_1.PNG)<!--(https://user-images.githubusercontent.com/978440/91236514-fa0c4580-e6ec-11ea-8539-d3dbb73d27cb.png)-->

A more detailed walkthrough of the sequence can be seen in the video:

[Visualizing motion and metrics video](https://photos.app.goo.gl/AcBp9ixWRoUQYWG97)

## Charge state

Click / touch the battery icon on the upper left corner to see the latest charge rate (in watts) and estimate time to full charge (in hours)

![Screenshot from 2022-11-18 11-58-13](https://user-images.githubusercontent.com/978440/202792469-0f6a1cab-3466-4025-b9f1-c9f5c1db79fe.png)
![Screenshot from 2022-11-18 11-58-25](https://user-images.githubusercontent.com/978440/202792474-f7bc4ddd-24a1-4a71-91ee-a563c2e3a8ac.png)



## Metrics and motion path

The user can select a timespan, touch/click refresh, then inspect the motion path of the robot. By clicking on the path itself you can see relevant metrics for that point in time and quickly traverse the timeseries +/- a minute around that point in space and time.  If a specific point on the heatmap is not selected, the aggregate data will be shown for the whole timeline.

Some examples of statistics to display telemetry data for are as follows:<br>
"left_motor"<br>
"amps"<br>
"volts"<br>
"watts"<br>
"e-stop"<br>
"temp" - degrees in Celsius


![](https://github.com/directedmachines/customer-support/assets/8802194/d59e0e18-1580-41b9-8817-09fd13caf47e)


<!--![](https://user-images.githubusercontent.com/978440/91234801-e959d080-e6e8-11ea-8a38-cec605f42048.png)-->

The video below shows the sequence from fleet management page all the way to clicking on the robot motion path and typing in the metrics you want to visualize for that point in the path:

[Visualizing metrics on motion path](https://photos.app.goo.gl/JLUZzDVU6eaUot45A)

## Third Party Topographic Maps
CalTopo has high-resolution topo maps of much of the use ([Details here](https://training.caltopo.com/all_users/base-layers/layers#normal) | [coverage map](https://caltopo.com/l/CM87)). See an example at the link below:
https://caltopo.com/map.html#ll=47.54066,-122.33736&z=15&b=r&a=c

![Marg Office Topo](https://user-images.githubusercontent.com/8184416/198715247-0ab7efb7-001f-422c-9641-e40008d20ef9.png)


