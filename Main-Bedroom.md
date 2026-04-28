# Area: Main Bedroom

The Main Bedroom focuses on comfort, sleep hygiene, and ensuring our devices are ready for the next day.

## Routines

### Bedtime & Wakeup
*   **MBR Bedtime**: A scene-based automation that prepares the room for sleep, adjusting lights and ensuring the alarm is set correctly.
*   **MBR Wakeup**: Gradually increases lighting and provides essential information for the start of the day.

### Bedtime Charging Check
To avoid waking up to dead devices, the system runs a `bedtime_charging_check` script. It checks if:
*   Josh's Phone
*   MJ's Phone
*   Josh's Watch
...are actually charging if the occupant is home. If any device is missed, an Alexa notification is sent to the bedroom Echo device as a reminder.

---

## Lighting & Comfort

### Motion-Based Lighting
The bedroom uses motion sensors (`binary_sensor.motion_bedroom`) and a dedicated timer (`timer.timer_bedroom`) to manage lighting seamlessly. The system accounts for "Bedtime" mode to prevent lights from turning on accidentally during the night.

### Climate Control
The bedroom temperature is managed via Honeywell T6 Pro Thermostats, integrated into the home's [Enhanced Eco Mode](Automations#presence-eco-mode-manager).

---

## Entertainment
*   **Bedroom Echo**: Used for voice control, routines, and audio notifications.
*   **Media Integration**: Controlling TV and audio systems for bedtime viewing.
