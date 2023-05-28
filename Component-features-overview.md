Common: 

	- Contains useful/core functions shared by other components
	- AI Sub-skills
		- Automatically apply global sub skills when AI is spawned (off by default)
	- Custom arsenal configuration
		- Settings to whitelist and blacklist items in the arsenal (only applies to arsenals created by STX)
		- Ability to use a local character dummy to avoid MP lag when players are switching items quickly (off by default)
		- Ambient idle animations (off by default)

Civilians:
(Older code: May need restructured and optimized)

	- Ambient aircraft
		- Random aircraft flybys that can be customized with CBA settings
		- Auto-start via settings or toggle with the zeus module
	- Ambient civilians
		- Spawns pedestrians, driving and parked vehicles around players. Customize via CBA settings
		- Blacklist Area module to prevent spawning in certain areas
	- Populate module
		- Force populates an area with civilians which are not managed by the ambient civilian system
	- Add Panic Feature module
		- Civlians will flee combat
		- Automatically applied to civilians spawned via STX

Military: 
(Older code: May need restructured and optimized)

	- AI management system for groups to fulfill certain tasks and respond to threats automatically.
	- Occupy module to automatically populate an area with military AI
	- Simple caching system to save performance (WIP)
	- Customize via CBA settings

Logistics:

	- Canteen system to refresh stamina when used
	- Construction vehicle system to deploy, build, and manage objects.
	- Resupply module to spawn supplies in various ways
	- Deployable resupply ability (customize via CBA settings)
	- Logistics hub module
		- Edit nearby inventories
		- Spawn equipment boxes
		- Refill canteens
		- Resupply construction vehicles
		- Arsenal
	- Save cargo preset module
	- Fuel consumption system (Customize via CBA settings)
	- 

Helicopters:
	
	- Utilize a custom pathing/control system for AI helicopters
	- Land module: Land precisely at selected location
	- Helocast module: Hover or drift over the ocean surface
	- Slingload module: Pickup and dropoff any object using a custom slingload script
	- Hover module: Hover at precise location
	- Release control module: Releases helicopters from the manual control system

Support:

	- Module that allows air vehicles to perform a scripted strafe run

Effects:

	- Infinite smokes, flares, chemlights, and IR modules

Extras: 

	- Ability to create a virtual driver in vehicles (useful as a solo gunner)
	- Get class names module
	- HALO drop module
	- Reset object module
