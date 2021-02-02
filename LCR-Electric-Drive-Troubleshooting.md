# Symptoms
  * Pressing on the "gamepad" icon, or refreshing the Manual Control UI gives an error
  * Robot drives in circles, only one wheel seems to move, dragging along the robot
  * PTO / Mower does not start
  * Manual Control UI mentions "Electric Drive Fault"

# Diagnostic steps

## Manual Control UI

In some cases the MCs are fine, motion is just disabled through the user interface, or obstacle avoidance is enabled and obstacles nearby prevent motion

<a href="#COMM">
<img alt="Communication Error, Reload Page" src="https://user-images.githubusercontent.com/26174810/103253963-7e830500-4927-11eb-88db-47d01f0150b3.png" height="100" />
</a>
<a href="#DISABLED">
<img alt="DISABLED" src="https://user-images.githubusercontent.com/26174810/103252398-c9e5e500-4920-11eb-8fd6-21f729deca85.png" height="100" />
</a>
<a href="#ACTIVE_OAD">
<img alt="ACTIVE (Obstacle Avoidance Disabled!)" src="https://user-images.githubusercontent.com/26174810/103252333-7bd0e180-4920-11eb-831d-6837297ca2d8.png" height="100" />
</a>
<a href="#ACTIVE">
<img alt="ACTIVE" src="https://user-images.githubusercontent.com/26174810/103252438-06b1dc00-4921-11eb-8d4e-cb5b672da718.png" height="100" />
</a>


### DISABLED status<a id="DISABLED"></a>

If the status is DISABLED, Activate Configure Manual and change the Enable status to green. The red Emergency Stop (ESTOP) buttons must be 
in the up position. There are two E-Stop buttons on opposite ends of the solar panel. Twist to release both of them, then change the 
Enable status (setting it to green)

![Configure Manual](https://user-images.githubusercontent.com/26174810/103252051-4d063b80-491f-11eb-9938-9a20bdeb79f3.png)
![Enable (green)](https://user-images.githubusercontent.com/26174810/103252133-8c348c80-491f-11eb-88e2-d60e0be479cf.png)

### ACTIVE status<a id="ACTIVE"></a>

If necessary and safe to do so, temporarily disable obstacle avoidance by changing the green circle to white.

![Configure Manual](https://user-images.githubusercontent.com/26174810/103252051-4d063b80-491f-11eb-9938-9a20bdeb79f3.png)
![Avoid Obstacles (green)](https://user-images.githubusercontent.com/26174810/103252235-fea56c80-491f-11eb-82d9-7c47e106e43b.png)

### ACTIVE (Obstacle Avoidence Disabled)<a id="ACTIVE_OAD"></a>

Obstacle avoidance may interfere with operation if obstacles are near. Consider safety including the environment in judgement and enable or disable accordingly.

![Configure Manual](https://user-images.githubusercontent.com/26174810/103252051-4d063b80-491f-11eb-9938-9a20bdeb79f3.png)
![Avoid Obstacles (green)](https://user-images.githubusercontent.com/26174810/103252235-fea56c80-491f-11eb-82d9-7c47e106e43b.png)
