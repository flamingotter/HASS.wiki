# The Guide to Our Smart Home.

## How Everything Works Together.

There are a lot of of components that work together to make our home "Smart". Sensors, cameras, voice assistants, lights, switches, locks, thermostats and Home Assistant (HA) 🔨, that is the glue holds everything together. Our home current has around 40 different integration the work together, via HA, to hopefully make our lives better.

While developing our smart home over the years I have tried to hold some principles to place to guide the implementation. 

* Seamlessness - Happening without the occupant knowing and without interaction.
* Accessible - Critical components always work. Not internet dependent, can be used by a guest or house/pet sitter and when other components fail.
* Helpful - If not helpful then why is it there?

## How components and automation are organized.

Components have been organized in a way the make management and automation make sense. Today things are groups by area, such as by room, house floor, outside and system.



* House Floors group the room on the respective floor. (example: 1st, 2nd, and basement)
* Rooms group the smart components and automations (example: Kitchen - lights, thermostat, blinds, motion, vacuum and door sensors)
* Outside groups the outdoor camera and automations the trigger notification of motion and doorbell presses.
* System is anything that doesn't fit in the above categories or supports an action that effect the whole home. (example: Alarm panel, trash day notification, etc...)
