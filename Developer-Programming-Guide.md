# Overview

Work in progress, summary of HTTP APIs for integrators

# Services

## General
Please review at least the example core runtime [tutorial](https://github.com/dCentralizedSystems/core/wiki/Example-Service-Tutorial) to get an understanding of the HTTP/REST service model for all robot services. You just need to pay attention to how you interact with a service, from a remote agent.
General communication protocol is HTTP framing with JSON payloads (set content-type to application/json). Login using basic authentication header and supply xenon auth token as a request header on every request after login. Please review core runtime [tutorial on basic auth](https://github.com/dCentralizedSystems/core/wiki/Authentication-and-Authorization-Tutorial)

## External agent state machine

An external agent will need to track a state machine, with the following states at its level:
 * IDLE - dont send any messages, to anyone. Our stack will do the right thing
 * TRANSITION_TO_ACTIVE - set the graph, set your destination to AGT (autonomous ground task), enable
 * LCR_ACTIVE - if AGT sample reports ACTIVE and ENABLED just monitor it until ...
 * SERVO (non LCR agent is active) -> AGT has transitioned to IDLE, start sending 5Hz velocity update to Navigation service to rotate in place, to find rock

In general, its not a good idea to send any requests to the AGT unless you want to patch it to a new destination, route, or toggle enable. For safety reasons, you enable / disable autonomy essentially at very long time scales compared to fine nav velocity requests.

There is no single API / component representing the robot, just a collection of cooperating planners that can be used at the right level of abstraction depending on the time scale and space complexity of the task. The closest to a single entry point is the Autonomous Ground Task, explained later.

### LCR Idle determination
There is a set of services, and you decide what services to send requests too and collect data samples from, to determine the overall state.
 * Autonomous Ground Task service - Tells you if autonomy is enabled / Active, configures waypoint destination, route, etc
 * Navigation Service - Gives the active velocity, safety flags, all active planner velocities and allows you to micro control motion if you send it POST with velocity requests.

you determine if the robot planners are idle if
* navigation service data sample reports IDLE
* navigation service data sample defaultVelocity magnitude is zero
* AGT service data sample reports IDLE

## Navigation Service
Top level motion controller, fusing velocity vectors from planners and external users. Accessible through its UI front end or programmatically.

### URI Path

```/actuators/navigators/default```

### HTTP Verbs

#### POST
Velocity suggestion integrated with planners (from user, external agents).
Example code in navClient.js (line 921)

```
{
	"kind": "DriveRequest",
	"velocity": {
		"x": 0,
		"z": 0
	},
	"version": 20,
	"gains": {
		"obsAvoid": {
			"x": 0.25,
			"y": 0,
			"z": 1
		}
	}
}
```

* **version** - must be incremented on every request, use a counter on the sender side, millisecond timestamp, etc


#### PATCH

* toggle global enable
* various options (obstacle avoidance, zero turn, active pose)

#### Enable / disable toggle
```
{
	"isEnabled": false
}
```

#### Option Toggle
Supply the list of active options. To disable OBSTACLE_AVOIDANCE, for example, send a body with out it.
See navClient.js patchNavOptions (line 799)

```
{
	"navOptions": [
		"USER_INPUT",
		"PATH_PLANNING",
		"ZERO_TURN"
	]
}
```

## Autonomous Ground Task Service

Top level autonomous task planner integrating topological, area coverage, obstacle avoidance planner outputs. Relies on selected navigation graph instance to inform planner what waypoints / areas to use for path planning

### URI Path

```/navigation/autonomous-ground-tasks/default```

### HTTP Verbs

#### PATCH

 * Enable / disable autonomous task
 * global task speed
 * set destination and route
 * Set active navigation graph

Example code in agtClient.js patchRoute(), patchEnable()

##### Enable / Disable toggle
If destination and/or route is set, toggle to true to enable autonomous motion

```
{
	"isEnabled": true,
	"velocityGains": {
		"x": 0.2,
		"y": 1,
		"z": 0.2
	}
}
```

##### Route and Destination update

Send list of waypoint, in order you want them to be visited. Do so when task is disabled, but can be done when enabled as well.
```
{
	"route": [
		"w2",
		"w4"
	]
}
```

##### Set active navigation graph

Example code in ngClient.js createGraph() and agtClient.js patchNavigationGraphReference()
```
{
	"navigationGraphReference": "http://54.213.97.10:8001/navigation/graphs/north-south"
}
```

## Navigation Graph Service

Data structure representing a topology of waypoints, paths between them and work areas (plus other markers, such as obstacle markers).

### URI Path

```/navigation/graphs/default```

Note that each robot can have multiple graphs, which you can create dynamically by doing a POST to the factory path ```/navigation/graphs/```

Each graph instance supports the following requests. The active graph is set by doing a PATCH to the the autonomous ground task instance.

### HTTP Verbs

#### PATCH

 * Add/Update/Remove graph elements (Nodes, Edges, Markers)
 * global graph settings and tags

Example code in ngClient.js which is most of the graph manipulation client code.

##### Upsert waypoint (graph node)

You can add, remove or update an existing node. The service will look at the label tag, and if the node exists, it will update it, otherwise it will add a new one

```
{
	"kind": "UpsertNodeRequest",
	"node": {
		"scalars": {
			"widthMM": 1828.5
		},
		"tags": {
			"label": "west",
			"reqGenerateEdgeSamples": "true"
		},
		"defaultPose": {
			"x": -120.78049108226247,
			"y": 47.196856539364724,
			"options": [
				"GLOBAL"
			]
		}
	}
}
```

##### Upsert path (graph edge)

The source and destination tags must already exist as nodes in the graph. You will need to issue two PATCH requests if you want a bi-direction path enabled between waypoints.
```
{
	"kind": "UpsertEdgeRequest",
	"edge": {
		"tags": {
			"label": "west:north",
			"source": "west",
			"target": "north"
		},
		"scalars": {
			"widthMM": 1828.5
		},
		"poses": []
	}
}
```

