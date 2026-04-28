# Automations & Intelligence

Our automation strategy goes beyond simple "if this then that" logic. We employ several centralized "engines" and AI integrations to create a truly smart environment.

## Automation Engines

### [Maintenance Engine](Maintenance-System)
A centralized system to log home maintenance tasks (HVAC filters, water filters, generator tests) into a CSV log file. This ensures we have a permanent record of when tasks were completed.

### Appliance Alert Engine
Monitors the power usage and state of various appliances (Beer Fridge, Freezer, etc.) to notify us of anomalies or when maintenance is required.

### Presence Eco Mode Manager
An advanced manager that adjusts the home's energy consumption (thermostats, lights) based on the presence of occupants (Home, Away, Extended Away, Vacation).

---

## AI-Powered Notifications

We leverage Generative AI to make our notifications more helpful and less repetitive.

### AI Motion Snapshots
When motion is detected by cameras in key areas (Kitchen, Parlor), the system takes a series of snapshots and sends them to a Generative AI model. The AI then:
1.  Analyzes the images.
2.  Counts people or animals.
3.  Determines if the motion was significant (e.g., "Josh is in the kitchen" vs. "No obvious motion detected").
4.  Sends a concise, descriptive notification to our mobile devices.

### Cat Locator
A specialized script (`locate_cats`) that scans snapshots from multiple cameras (Kitchen, Parlor, Garage) to find our cats: **Battle Cat**, **Josie**, and **Custard**. It provides a brief description of where they were last seen.

### Welcome Home Debrief
When someone arrives home, the system generates a creative welcome message using AI. This message accounts for:
*   Who arrived (Josh, MJ, or both).
*   Current time of day and sun position.
*   Security status (if returning from vacation).
*   A "cat update" with a funny or cute observation about one or more of the felines.

---

## Notification Engines

We have standardized our notifications through reusable scripts:
*   `activate_mobile_actionable_notification`: Handles sending messages with action buttons (Done, Ignore, etc.) to mobile devices.
*   `activate_alexa_actionable_notification`: Triggers interactive voice notifications on Echo devices.
