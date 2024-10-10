# Overview

Commercial deployments of multiple LCRs are often associated with a geographic location, a work site. Fleet management uses the Site construct to group robots, their navigation plans and their telemetry, simplifying operations.

# Planning

Use github to create a project for the site using the proper naming template. Each site project must have the following settings
* A In Progress column for all work planned in the current week
* A Blocked column for repairs/upgrades blocked due to various factors (waiting on parts)
* A ToDo column for items scheduled further out
* A Landscaping column for manual landscaping work
* The Project Settings README must contain
  * Site ID
  * KML link to site, used in all plans
  * Links to robot albums
  * A site specific section with guidance on hazards and parameters
  * Example README: https://github.com/orgs/dCentralizedSystems/projects/26/settings

Please clone one of the existing projects and rename, for example: https://github.com/orgs/dCentralizedSystems/projects/26

## Onboarding Issues

When work first starts on a site, after project has been created, the following GitHub issues should be created and set to In Progress:
 * Inverter Pad cleanup, with a check list for all inverters
 * Overview plan creation with domains covering each inverter generation area
 * Robot plan synchronization (onboarding to site plans), with checklist for each robot assigned to site

Note

# Site creation
1. Log into fleet management dashboard
2. Find an existing site from the same organization (if possible) and click **Clone**.
3. Edit the name (alias) and commit changes
4. Refresh Fleet page, search for new site by alias and click on its marker.
5. Drag the marker to the proper site location on the map.
6. In fleet view, search for a robot meant for this site, click **Inspect** and enter the site ID in the robot siteId field. Click **Commit Changes**.
7. Repeat siteId update for all robots, remembering to **Commit Changes** each time.
   1. Update the NTRIP caster information as well in `sensors-ntrip-corrections-default.json`

# Media
The operator should create media albums in Google Photos for both the site activity (using site ID and alias) and for each robot.
The album name template is
 * (Site ID) (Alias) Activity
 * (Robot ID) (Alias) Activity

# Fleet Management Information

Verify robot details are correct in fleet management before associating a robot with a site:
 * Stage is set to DEPLOYED
 * Model is set to LCR24Z
 * Site ID is set to desired site
 * If any changes are made, please commit them

# Plan aggregation

## Site-Associated Plans
* AGT plans can either be:
  1. Robot-specific - editable on robots, not shared
  2. Site-associated - editable on the site's page in the fleet management dashboard, shared between robots.
* If a robot is associated with a site, its plans should, in general, also be associated with that site so they can be shared with other LCRs
* To synchronize site plans, a user must click **Synchronize** on the robot AGT UI.
* How to create site associated plans:
  * Associate an existing plan with a siteID (see [Initial Synchronization](#initial-synchronization))
  * Create a new plan on the LCR from a plan already associated with a site (siteID is automatically applied)
  * Create a new plan from within an existing plan in the fleet management dashboard
* Associate a KML with the plan (see section below)

## Initial synchronization

 > Once you have at least one plan associated with the same site, across all robots, you can synchronize with that plan selected, and **all** site plans will be brought down to a robot.

To associate a robot with site plans (assuming the robot does not have any plans associated with the site ID)

1. Connect to one of the robots that will operate on the site
1. Using a web browser, navigate to the AGT UI
1. Load the *default* plan on the robot AGT UI
1. Verify default plan does not have a site ID
1. Create a new plan using the following naming scheme: `<robot-alias>-<site alias>-<onboarding>`
1. Edit the plan and associate the site ID with the plan
    *    Click anywhere on the map
    *    Copy and paste the site ID into the input box of the dialog, then close the dialog
    *    Click anywhere on the map
    *    Select "Synchronize Plan"
1. the Plan Selector will now show all plans associated with the site. A page refresh might be required
1. Repeat with all the remaining robots for the site
1. Avoid making changes to site plans, directly on the robot. Use Fleet Management instead, then synchronize on the robots.
1. Any change made to a site associated plan affects **all** robots

If robots coming from another site, we need to remove old plans from that site. Do the following:
1. SSH into each robot
1. `cd dCentralizedSystems/cap-config`
1. `git status` (this will give you a list of all local files not tracked by git, these are plans synchronized in the past)
1. `rm config/navigation-graphs-<org>-<old site name>-*`
1. exit (stops ssh session)

# Plans for all sites
All sites should have the following plans
1. Overview
1. Access Roads

 > PDF and KML files for sites should be placed on SharePoint under Operations/<Customer Name>/Maps

# Plan Naming Conventions
When creating plans for a site follow the following naming convention

* `<organization>-<site name>-inv<lower number>-<higher number>-(oa)`
* `<organization>` - use acronym if possibly.  for example `dm` for directed machines
* `<site name>` - primary name of a site.  If a solar site is called Sunfields Solar Array, just use `sunfields`
* `<lower number>` - if creating a plan for multiple inverters put the lower number here.  If doing a block of inverters from 1101 to 1104 put `1101` here
* `<higher number>` - if creating a plan for multiple inverters put the higher number here.  If doing a block of inverters from 1101 to 1104 put `1104` here
* (oa) - include `oa` if this is a plan for open areas

Complete example: `dm-sunfields-inv1101-1104` for rows and `dm-sunfields-inv1101-1104-oa` for open areas around those inverters 

# Work Reports

The plan view in fleet management should be used to generate activity reports. First, a special "overview" plan needs to be associated with the site

## Overview plan

 1. Connect remotely to a robot associated with a site
 1. Create a plan (or clone an existing site plan) using this naming scheme: `<org>-<site>-overview`
 1. Associate plan with siteId if it was not cloned
 1. Create a parameter domain for each section of the site that needs to be tracked, or one large domain covering the entire site
   1. ![Example showing per inverter parameter domains](https://github.com/user-attachments/assets/7de62d6a-cdc4-4af7-9341-6eeadcb615bc)
 1. Enter a name for each domain and **Commit Changes**
 1. Set the **Work Unit** to a distance or area unit, for each domain (towing vs mowing tasks)
 1. In Plan Settings set the implement width (for mowing applications)
 1. Wherever the Charging Docks are located, mark a WP and select WP type "Charge Dock"
 1. Name the charge dock something unique and relevant, i.e. "South Charging Dock", "GCDN" (Ground Charge Dock North), etc.
 1. In the "average daily generation in KWH" field, use the equation [Avg Sun producing hours * number of panels * min(SCC_watts, panel_watts)] to return the input. For example, a 12 panel ground dock that produces 300W per panel, use 4 hours * 12 * 300W -> 14kWh/Day.
 1. Use a conservative estimate to account for cloudy days.

 > Overview plan with named domains
<img src="https://github.com/directedmachines/customer-support/assets/978440/64eb6849-c558-4348-8af5-ee6f9b3deb39" width=600>
<img src="https://github.com/directedmachines/customer-support/assets/978440/aaabda07-7060-4c1d-86f3-198f63e1f7ec" width=600>

## Access Road Plan
Access road plans are used to navigate the sites.  When navigating a site mowing will be disabled until you are at the appropriate section.  Access road plans will contain the following:
* Waypoints along physical access roads to navigate the site
* Waypoints around the outside of inverter blocks to allow navigation to the staging areas of mowing plans
* Exclusion areas around all solar panel blocks
* Exclusion areas around obstacles such as charging docks, containers, or other physical obstacles
* One parameter domain that encompasses the entire site with the following settings in the any orientation
     * 20 degree error threshold
     * Aux motor disabled
     * 4000 mm x and z object detection range
     * 1000mm to 2000mm object height
     * 150mm object width

See example of access road plan below
![image](https://github.com/directedmachines/customer-support/assets/8802194/14f3050e-616c-4d60-93e6-ba01fab738ee)

## Key Areas of Concern for AGT
### Generation Areas
Generation areas concern all areas within solar panel rows.  There are multiple variations of generation areas to be concerned about:
1. Fixed Panels with Collector Posts
1. Fixed Panels with CAB
1. Tracker Panels with CAB
1. Tracker Panels with Collector Posts
Each of the different areas will require different parameters.  Please review [plan design](https://github.com/directedmachines/customer-support/wiki/LCR-Remote-Operation-Guide-Level-5#plan-design) for general parameter values.

When dealing with CAB sites, if growth is minimal, return back to the beginning of the row using caster forward.  If growth is dense, carefully turn around at the end of the row and maintain axle forwards.  This will prevent the deck from catching on tall growth and being pulled upwards.

### Open Areas
Areas surrounding generation areas.  These are completed using work areas with a spiral pattern.  Open areas should minimally be 50ft of area outside generation areas up to extending to fence lines.  

When designing open area plans ensure to do the following:
1. Place exclusion areas around all generation areas concerned in the specific plan
1. Place exclusion areas on any known obstacles (i.e. inverters)
1. Set a large parameter domain that will encompass all open areas for the specific plan. Set parameters under the any orientation as follows
     * ensure aux motor is enabled (~65% use higher for denser growth)
     * set object detection to 4000mm for x and z values
     * set object height from 1000mm to 2000mm
     * set object width to 150mm
1. Review [AGT Guide 2](https://github.com/directedmachines/customer-support/wiki/LCR-Autonomous-Ground-Task-Guide-Level-2) for work area design.  The following parameters for a work area are generalized:
     * For 48 inch deck with 2x 24 inch extensions, set grid size to ~1850mm
     * Set completion percentage to 100%


### Road Margins
These areas will be along access roads within generation areas or the entry side of generation areas.  These can be done autonomously using GPS or bias settings, whichever is safer to maintain a line away from obstacles.  Ensure there are exclusion areas over the physical obstacles to prevent the robot from going into that area. These can generally be completed in one pass per side of the access road or the row entry side of generation areas.

### Fence Lines
Borders of generation sites.  Some fences are large enough to use bias settings within a parameter domain along a path to cut along the fence.  If the fence is too small for the object detection to use bias, use gps to cut along the fence line.  Ensure there is an exclusion area placed along the fence line to ensure the robot does not swing into the fence or attempt to mow the fence as this will damage both the mowing deck and the fence.

## Charging
When setting up a charging station in a plan, you should first place a waypoint that is approximately 3 meters away from the charging dock location.  If the dock is pointing North, place the waypoint 3 meters North of that.  This will allow autonomy to get near the dock without fear of crashing into it.  See image below.

![image](https://github.com/directedmachines/customer-support/assets/8802194/1f4e659b-122a-4219-9961-3033dae69137)

The CNXX waypoints are the lead up to the dock.
If there are more robots than charging stations, it is good practice to include a staging area as well for docking.  This will allow robots to congregate in the charging area, and avoid risk of crashing robots into each other when moving around the charging area.  If there is not enough space directly near the charging stations, then the staging area can be offset.  See the 3 different examples of charging areas below:
![image](https://github.com/directedmachines/customer-support/assets/8802194/e29d3470-f864-416c-bd3d-9af1cf7eed4f)
![image](https://github.com/directedmachines/customer-support/assets/8802194/ac2bd307-71a9-4cfd-a3e1-307c16c2402e)
![image](https://github.com/directedmachines/customer-support/assets/8802194/fe9bc62b-9af2-4ddd-b0e3-7469893e075f)


## Report generation

With the overview plan loaded,
 1. click on the **Telemetry** button and specify a time range
 1. click **Refresh** and wait until the telemetry processing status stops updating. A time span of over a week can take several minutes depending on activity
 1. click on **Generate Report**. A JSON human readable document will be downloaded with per robot, per work area aggregations and a site level summary. The heat map visualized on the map should also be included using a screenshot. 
* For a daily report use the "UTC 24H" button to auto set the start and end times for a 24 hour period.  This uses GMT as the time zone. (See image below)

![image](https://github.com/directedmachines/customer-support/assets/8802194/620b74db-7a81-4338-b501-4273b9e201d3)

# Site Overlays
Overlays provide additional context to remote operators and can replace outdated or low-resolution satellite images. Below are instructions on how to create these overlays.

## KML overlay
KML files contain civil engineering data used for site construction. Our UI code renders them in addition to our navigation graph primitives.

1. Download [Google Earth Pro](https://www.google.com/earth/versions/#earth-pro). Or use online [Google Earth](https://earth.google.com/web/@0,-0.22680005,0a,22251752.77375655d,35y,0h,0t,0r). A few tips to make using Google Earth a little bit better:
   1. Disable the tilt while zooming (Tools -> Options -> Navigation -> "Do not automatically tilt while zooming")
   2. Reset tilt + compass (View -> reset -> tilt + compass)
   3. Google Earth may open in a 0x0 window. On windows machines, to fix this, left click Google Earth Pro on your taskbar, and press Alt+Space, release, and press M for Maximize (or select Maximize if able), this will maximize the window and display it properly.
2. Open the KML file in Google Earth Pro and remove any unnecessary layers. Try to keep the file as small as possible. 
   1. Save as a KML
3. Save the file with a filename created using `uuidgen`:
   1. `4bfe2580-dd85-472c-ba18-39d6579e016e-<customer>-<site-name>.kml`
4. Upload the image to the AWS image folder `s3://retail-ui-media/maps/`, ensure you make the file public.
5. To visualize the KML, edit a plan either directly on the robot or on fleet management for a site plan
6. Click anywhere on the map and add the KML file URL under the second green box labeled `Type site KML reference...`
7. Click "Close Dialog" then "Freeze Plan" and refresh the page and the KML should now be visualized

## Image overlay
See examples of google maps image overlays here: [Custom Overlays](https://developers.google.com/maps/documentation/javascript/customoverlays)
Image overlays are positioned on a map using a boundary defined by four numbers:
1. The latitude + longitude of the south-west corner of the image
2. The latitude + longitude of the north-east corner of the image

 > **Be cautious with overlays, especially with sites that do not have GPS data. Small distortions can lead to large differences between what 
 is shown on the overlay and the actual GPS location.**

The image can be stored locally on robots, or on public URLs. 

### Generating image from PDF
1. Ensure the PDF image is to scale 
2. Open the PDF with an image editing program (the following instructions assume you are using [GNU Image Manipulation Program (GIMP)](https://www.gimp.org/)
3. An "Import from PDF" screen should pop up, leave the Width/Height as default, set the Resolution to 300 dpi
4. Use the crop tool (`shift + c`) to crop the image to show only the overlay you want. Ensure the edges of the cropped image have distinct features that can be lined up with the satellite image or a survey point (we can use our robots in RTK mode to get gps coordinates if necessary)
5. If you want a transparent image, navigate to Select -> By Color (`Shift+O`), select the background color you wish to remove, and press delete.
6. Go to File -> Export As... (`Shift+Ctrl+E`) and save the image as a png (to preserve transparency) with a random name (on linux computers can use uuidgen to generate something like `abb9498f-2b67-4fbc-bba8-4f88be6d8b8f.png`)
7. Upload the image to the AWS image folder `s3://retail-ui-media/images/`
8. Go to Google Maps and right click on the map features that are correlated with the overlay image and copy the coordinates. Continue until you have properly defined the south-west and north-east corners of the image with lat/lon values. 

### Generating image from satellite source
Different satellite image providers can provide a large image with the 2x pairs of lat/long values that define the boundaries or tiled images with individual lat/long boundaries to allow visualization of the images.
Ensure the image is compatible with the projection used by Google so it aligns with GPS

## Processing an AutoCAD DWG file for PDF and KML Outputs
1. Save copy of DWG and open in AutoCAD Map 3D

### Assign Coordinate System
1. Click the "Autocad Map 3D Coordinate System" button at the bottom of the window (Marked FLHP-EF in the image below)
2. If no coordinate system is defined, look for coordinate system information in the drawing. If none given, assume the State Plane Coordinate System (SPCS) in feet for the US, and find the system that matches the site (e.g., Florida East Zone, US)

![331421684-461d8a12-7d55-4b43-9ea7-62fd622a98d2](https://github.com/directedmachines/customer-support/assets/8184416/d4561f5a-673e-4617-ac2a-47dd824d44a5)

### Determine layers to export
1. Open layers view (LAYER PROPERTIES MANAGER)
2. Right click "All" and create a New Group Filter + drag to copy all layers from "All" into that filter
3. Set active layer to 0, and freeze all layers besides 0.
4. Unfreeze/freeze layers and freeze then delete from the group filter if we don't want to include them in the export
5. Can update Name or Description to be more descriptive and/or update colors/line styles. These descriptions won't be exported to KML

### Clean up layers
1. Layer may be constructed from blocks and these must be "exploded" before they can be exported
2. Go to "Express tools" at the top of the page
3. Hide all layers we don't want to export, and select all objects by clicking then dragging a box over the map
4. Click "Explode" to explode the block references
5. Continue until no block references are shown when you select all the objects (shown under properties in top left corner of the screen when objects are selected)
 
![331420468-e5cde27e-2779-4e38-a00b-f5a1b92dab07](https://github.com/directedmachines/customer-support/assets/8184416/8c299dc6-18ac-47d7-888e-c4932edcfea0) 

### Export PDF
1. Go to the Output tab at the top and click "Plot"
2. Set "What to plot:" to "Extents"
3. Click "Fit to paper" under Plot Scale
4. Set the Drawing orientation to match the shape of the drawing
5. Click "Preview" and ensure everything looks good
6. Click "Ok" and save the PDF with the name of the site

![331422315-8b533ceb-1036-4b31-b4b0-7ec0b1ae7034](https://github.com/directedmachines/customer-support/assets/8184416/2a4c2c63-2e69-4e76-9b45-5cea98d6f9d2)


### Export KML/KMZ
- Click the AutoCAD button in the top-left corner, then Export -> Other GIS Formats
- Enter a File name and select OGC / Google KML (*.kml, *.kmz)
- Keep all settings default except set a coordinate conversion to `LL84` in the "Options" <br>
![331423095-0ea62b94-044f-4b2b-a26a-1b6f02a440b9](https://github.com/directedmachines/customer-support/assets/8184416/9ca62692-d953-4056-aa31-58e088f31594)
- The export does not preserve layers, so it's better to hide layers and export each layer to an individual KML/KMZ file then combine later. 
- Open the output in google earth and ensure that the coordinate conversion was completed successfully and delete any erroneous outputs (e.g. lines that span across multiple continents)
- Follow steps in [KML Overlay](#kml-overlay) section to prepare the KML for upload to AWS


