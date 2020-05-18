# Overview

Work in progress, summary of HTTP APIs for integrators

# Services

## General
Please review at least the example core runtime [tutorial](https://github.com/dCentralizedSystems/core/wiki/Example-Service-Tutorial) to get an understanding of the HTTP/REST service model for all robot services. You just need to pay attention to how you interact with a service, from a remote agent.
General communication protocol is HTTP framing with JSON payloads (set content-type to application/json). Login using basic authentication header and supply xenon auth token as a request header on every request after login. Please review core runtime [tutorial on basic auth](https://github.com/dCentralizedSystems/core/wiki/Authentication-and-Authorization-Tutorial)

## Navigation Service
Top level motion controller, fusing velocity vectors from planner and operator. Accessible through its UI front end or programmatically.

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

#### PATCH

Toggle global enable, or various options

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
