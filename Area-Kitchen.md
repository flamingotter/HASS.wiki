# Area: Kitchen

The Kitchen is a high-traffic area that utilizes sophisticated lighting control and AI-based monitoring.

## Lighting Control

### Zooz ZEN35 Scene Controllers
We use multiple Zooz ZEN35 wall controllers to manage lighting. 
*   **LED Syncing**: A specialized script (`update_kitchen_zen35_leds`) ensures that the LED indicators on all controllers are synchronized with the actual state of the lights (Big Kitchen Lights, Island).
*   **Color Coding**: 
    *   **White**: Light is OFF (acting as a nightlight).
    *   **Blue**: Light is ON.

### Adaptive Lighting
The kitchen lights are integrated with the **Adaptive Lighting** component, which automatically adjusts brightness and color temperature throughout the day to match natural light cycles.

---

## Intelligence & Monitoring

### AI Motion Snapshots
The kitchen camera is part of the [AI Motion Alert](Automations#ai-motion-snapshots) system. When motion is detected, the system analyzes snapshots to determine if a notification is necessary, helping to reduce "noise" from pet movement or shadows.

### Timer & Occupancy
Kitchen lighting is managed by a combination of motion sensors and timers (`timer.timer_kitchen`). This ensures lights are only on when needed and turn off automatically after activity ceases.

---

## Appliances
The kitchen setup includes monitoring for appliances (details to be expanded as more sensors are added).
*   **Refrigerator**: Power monitoring to ensure consistent operation.
