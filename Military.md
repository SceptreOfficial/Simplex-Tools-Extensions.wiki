## Setup

### Zeus
1. Place the AI groups you wish to assign. The location of the group leader determines the origin point of the group.
2. Select the desired assignment module and place on any member of the group. You can also place the module on the ground to start the selection function: Select all the groups you wish to assign and hit the Enter key.
3. Set your desired settings using the assignment dialog, and the AI will then be assigned to the management system.

***Be aware: Zeus players should refrain from modifying any group waypoints, as this could break the group's functionality within the system. If zeus deletes a waypoint, the system will reset the group. This does not apply to 'Free' groups, unless the group is currently fulfilling a request. This is also important for any other scripts that would delete AI waypoints. If an external script deletes waypoints, then it's almost guaranteed to break things.***

## Assignments

There are currently 5 different assignments that can be applied to AI. These basically setup the idle roles for the AI when it is not engaged.
Each assignment module has some different settings, but each module has these fundamental options:

- **Assistance request distance:** Group(s) will request assistance from other groups within this distance. Setting to 0 will make this group go dark, never requesting assistance.
- **Max assistance response distance:** Group(s) will only respond to assistance requests that are within this distance. Setting to 0 will disable the AI from responding to assistance requests.
- **Transfer to server:** Transfers group locality to the server. (Can increase client FPS in many scenarios)

Regardless if 'Assistance request distance' or 'Max assistance response distance' is set to 0, groups will still respond to immediate threats they discover.
Below are further details for the different assignment types.

### Free

'Free' groups will not be given any idle roles. This allows them get custom waypoints. If they respond to a request, the waypoints will be cached and re-added after the engagement is over.

### Garrison

'Garrison' groups will garrison the nearby structures around the their origin. There are 3 garrison types that can be applied to expand on how the group behaves while garrisoned:

- **Responsive:** Units garrison until engaged or requested. The group will return to its origin and re-garrison after engagment is over.
- **Repositioning:** Units move around the area when engaged. Will not respond to requests. (Basically encourages more movement and 'life' in the area when in a firefight.)
- **Static:** Units remain stationary. Will not respond to requests. (This will set the units in building positions indefinitely. They will only report new threats.)

You can also set whether the units will be immediately teleported to the garrison positions, which may be useful for initial setup purposes.

### Patrol

'Patrol' groups will patrol around their origin until engaged or requested. There are a few additional settings to setup the patrol routes.

- **Patrol Radius:** This will determine the area the patrol route will cover.
- **Patrol Route Type:**
	- Random: A random position will be generated from the origin and radius setting after each waypoint is reached.
	- Cyclical: Creates a circular patrol path that the AI will follow. These waypoints can be moved and will be cached, so if the AI returns to patrol it will follow the waypoints it had priort to its engagement.
- **Patrol route style:** Currently only applicable if the Patrol Route Type is set to cyclical. Sets the waypoint path direction to either clockwise or counter-clockwise.

### QRF

'QRF' groups will remain ready at their origin position and wait until any assistance is requested. QRF will always be prioritized as the first to respond when assistance is requested from nearby groups. The AI will return to the origin position after an engagment is over.

### Sentry

Similar to 'QRF' groups, however, 'Sentry' groups are not prioritized in the same manner. Sentry groups simply remain at the origin position until requested, then return to the origin position when an engagment is over.

