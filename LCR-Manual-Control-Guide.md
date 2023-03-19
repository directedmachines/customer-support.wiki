# Table of Contents
  * [Overview](#overview)
  * [Prerequisites](#prerequisites)
  * [Loading the Navigation Page](#loading-the-navigation-page)
  * [User Interface Overview](#User-Interface-Overview)
  * [Settings](#Settings)
  * [Screen Joystick (Touch motion control)](#joystick-touch-motion-control)
  * [GamePad Control](#GamePad-Control)
  * [Remote Operation With Keyboard](#Remote-Operation-with-a-keyboard)
  * [Next Steps](#next-steps)


# Overview

The manual control user interface allows you to directly control your LCR using your device's touch screen or mouse. Use it to manually "drive" the LCR whenever appropriate. Various controls allow you to tune the sensitivity of motion commands, enable/disable advanced functions and the LCR's robot state.

Manual control is the best way to take down tall brush in an area for the first time, especially if the brush is taller than the LCR. Any new and highly-grown areas that you want to have automated later, usually need to be cleared with one manual pass first. This has the added benefit of giving you a heatmap in the cloud for you to base your AGT plan on later.

# Prerequisites

* [First Use Guide](LCR-First-Use-Guide)
* A device (phone, tablet, PC) connected to the LCR WiFi
* The device locked in portrait mode (to prevent page refreshes when it is tilted)
* A web browser open with the LCR dashboard page loaded

# Loading the Navigation Page

## Web browser
If you are using your own phone or a PC,

 * Connect to robot WiFi
 * Launch a Web Browser (Chrome or Safari)
 * type this URL in the address bar and press ENTER: http://edge.directedmachines.com:8000
 * Login, then touch /click the Gamepad icon on Bottom left of the screen

## Provisioned Phone associated with LCR
Touch the Icon for Manual UI in the center of home screen. This will launch a web browser with the Manual UI.

## Gamepad Icon
From any other UI page _Tap_ / _click_ the "gamepad" icon at the bottom right corner of most UI pages to load the manual control screen, including the dashboard (see first use guide on how to launch your browser and display the robot dashboard)

***
![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialBottomBar.png)

# User Interface Overview
![](https://user-images.githubusercontent.com/978440/165596161-fcb16064-f0bc-4df3-bfda-fb1fdea69ff9.png)

## UI Settings

 > ![](https://user-images.githubusercontent.com/978440/165595973-f37666c5-df0e-4389-a5bf-edbab85ea65e.png)

***

Touch / click the **Configure** button to reveal the user motion control settings:

* **Axle side / caster side** - The LCR is bi-directional and these buttons let you control which direction is "forward". You will notice the camera view change when selecting caster side vs axle side. The direction of motion is independently controlled by the autonomous task, these buttons are used for setting direction in manual control only
* **Turn Sensitivity** - The slider makes it easier to drive the LCR in straight lines (smaller values means it takes more deflection on screen joystick to turn). Turning in place (zero turn) will be disabled if sensitivity is very low. The turn sensitivity slider affects:
  * Keyboard control - set high when attempting to turn robot remotely, with keyboard
  * Mouse / touch screen control - set low (0.1) when using mouse or touchscreen to turn robot, in person, especially with wheeled robots
* **Turn for obstacle** - The slider changes how the LCR will react when it encounters obstacles, while user is moving the joystick: low values, LCR will not attempt to turn and go around, it will simply stop, slow down. Large values, the LCR will attempt to turn, blending obstacle avoidance with user suggestion
* **Gamepad Turn Sensitivity** - The slider affects how quickly we turn, only when using a gamepad controller. Same applies to Gamepad translation slider
* **Zero turn** - Controls turning in place when joystick is deflected directly to the left or right of screen. Disable if an attachment is being pulled or pushed that requires restricted radius turns
* **AUX** - Controls the axle side AUX output, which is usually connected to a mower or ePTO. To enable AUX output, touch / click this button, then move the robot using the joystick or gamepad. After 60 seconds of inactivity the AUX toggles off automatically.


## Joystick (Touch motion control)

 > The circle in the middle of the screen is the motion "joystick". On a phone, touch and hold, then slide up, down, left, right to control motion. Please **gently** slide and make sure there are no obstacles or people / animals close by when you first attempt motion control

 > If the finger is lifted from the screen, the LCR will stop

## GamePad Control

A gamepad controller can be used to control robot motion, plus start / stop autonomous navigation.

 > ![](https://user-images.githubusercontent.com/978440/145447787-809ee059-9502-44c3-a55e-ef4c9300b518.png)

  > Please use the user interface to **confirm navigation is enabled and the area is free of obstacles** before attempting motion control with the game pad.

 > Obstacle avoidance, if enabled, **will affect the behavior of the robot** while the controller is used, similar to the touch screen joystick.

### Safety
The robot **will** move when you accidentally touch the right thumb stick and manual control is enabled.

 * **Please be extra cautious and stay away from the robot when the gamepad is in your hands**

### Button Mapping

 > To wake-up the gamepad controller, press A, B, X, Y, you will notice a green LED come on briefly.

 * Right Thumbstick is used to control LCR direction (pushing up on joystick will move LCR forward)
 * START button (middle of pad, black) can initiate autonomy, if a plan is properly configured, destination / route is set
 * Any colored button will stop autonomy: X, Y, A, B
 * Pressing the A button will enable the AUX power output, using the preset power from the Manual UI
 * Pressing any other button, will stop the AUX power output

# Remote Operation With a Keyboard

The Manual UI can be used to control a robot remotely, with a web browser and personal computer. Due to latency, remote operation poses extra risks and care should be taken before using the robot, in manual mode.

## Safety

Please review and perform part of the checklist mentioned in the [remote operation guide](https://github.com/directedmachines/customer-support/wiki/LCR-Remote-Operation-Guide-Level-5#pre-checklist)

Specifically, do the following steps **before** remote operation
 * Check Axle and Caster cameras, make sure they are updating and view is clear of obstacles
 * If warning about obstacles or faults are displayed in the UI, do not operate the robot
 * Keyboard control when active heading control is enabled, uses the magnetic orientation sensor so verify heading indicator (compass icon in upper right) is stable and pointing in the expected orientation (see check list in Guide 5, mentioned above)
 * If internet connection is unreliable, do not operate the robot

 > It is **strongly** recommended obstacle avoidance is always enabled when translating or rotating 

## Keyboard control

With the web browser tab for Manual UI loaded and in focus, you can use the keyboard to send discrete translation and turn suggestions to the robot.

 > To enable keyboard control **you must click on the camera image, anywhere but the joystick**. Keyboard control will be disabled if the Manual UI tab/window looses focus

### Selecting camera image

The camera image displayed depends on the active direction (axle vs caster).

 * Using the mouse click anywhere in the current camera image
 * Color - Press the **C** key
 * Depth - Press the **D** key
 * Wide angle color, axle side only - Press the **W** key. Note this view is not available on all robots.
 * Reverse direction image - Press and hold the **SHIFT** while pressing once the C or D or W keys

<img width="199" alt="Screen Shot 2023-01-22 at 5 26 16 PM" src="https://user-images.githubusercontent.com/978440/213952361-cb7605aa-82b9-4215-9af8-618fe6cbe276.png">
<img width="199" alt="Screen Shot 2023-01-22 at 5 25 58 PM" src="https://user-images.githubusercontent.com/978440/213952364-8831a814-3f4b-457d-a5cc-272fe4993344.png">

### Turning with Left / Right Arrow keys

 > You must hold down the SHIFT key, in addition to the arrow keys

 > Due to to limited field of view from active camera be extra cautious when turning.

 > Turn sensitivity should be at least at 25% (see next section)

 * left turn - press and hold SHIFT and press **once** the Left Arrow key on the keyboard. The robot will take its current heading and add 10 degrees in a counter clock wise direction. For example, if robot is oriented towards 180 deg (south), it will aim for 170 degrees (SSE)
 * right turn - press and hold SHIFT and press **once** the Right Arrow key on the keyboard. The robot will take its current heading and add 10 degrees in a counter clock wise direction. For example, if robot is oriented towards 180 deg (south), it will aim for 170 degrees (SSE)

The robot might stop just short of the 10 degree left/right target heading, due to traction, obstacles. You can press a turn arrow key again to attempt more rotation.

### Adjust turn sensitivity

When controlling a robot remotely with the keyboard, you will likely need to adjust the **turn sensitivity** slider higher, possibly to 0.25, so robot can turn with the brief turn signals from the keyboard.
In the image below, its set to 0.1, which is too low for keyboard control.

 > Remember to restore turn sensitivity to a low number, so direct human control has a safe experience.

<img width="399" src="https://user-images.githubusercontent.com/978440/194920745-fc85b12d-fdb1-4cb2-8013-56594bb3c0ab.png">


### Translating with Up / Down Arrow keys

To translate, for a short fixed interval
 * press and hold the SHIFT key
 * press the Up Arrow key for forward motion
 * press the Down Arrow key for reverse motion
 * let go of a key to stop translation within one second of pressing

## Active Heading control

By pressing the *H* keyboard key, the active heading controller is engaged. Pressing it again, disables active heading control.

1. a Green rectangle will be display in the middle of the camera image
1. turning with keyboard keys or mouse joystick is **disabled**
1. Press and hold the SHIFT key and either the the UP or DOWN arrows, to translate forward or backwards
1. the rectangle will shift as orientation changes (it will move even when stationary due to magnetic sensor noise)
1. The navigation software will attempt to maintain the compass heading when the H key was pressed, while the user uses the Up/Down arrow keys to translate the robot forward/back. This means that latency is no longer an issue: the robot makes local decisions at 10Hz, to keep the robot orientation in the same direction
1. Switching camera (Casters->Axle for example) disables heading control

<img width="400" src="https://user-images.githubusercontent.com/978440/194646591-1972482c-bbae-43a5-ae94-48a0d9d7608e.png">

## Cancelling active heading

Press the **H** key at anytime to cancel heading selection. The green rectangle will no longer be displayed

### Translation with mouse joystick + keyboard

If you use the mouse + joystick to move the robot while the green indicator is active, the robot will attempt to stay centered on the desired orientation, allowing you to drive towards a goal in the horizon without relying on the mouse for turning.

## Media

Please see the following [video](https://photos.app.goo.gl/Tt1HcWs7oTaueXw76) for an example of in place turning and translation while a heading has been selected

# Next Steps
* [Calibration Guide](https://github.com/directedmachines/customer-support/wiki/LCR-Calibration-Guide)
* [Autonomous Task Guide Level 1](LCR-Autonomous-Ground-Task-Guide-Level-1)