# Area: Garage & Entry

The Garage is a key entry point and requires high security and automated monitoring.

## "Shuttle Bay" (Garage Door) Monitoring

We refer to the main garage door as the **Shuttle Bay**.
*   **State Tracking**: Monitored via `binary_sensor.shuttle_bay`.
*   **Smart Notifications**: If the door remains open for an extended period, the system sends an actionable notification to our phones, allowing us to **Close** it or **Ignore** the warning (which silences the reminder for 1 hour).
*   **Safety**: Integrated with the alarm system to ensure the door is closed when the house is armed.

## "Man Door" Security

The side entry door (Man Door) is equipped with a Schlage Connect Z-Wave lock and a contact sensor.
*   **Smart Auto-Lock**: A dedicated automation (`Garage: Man Door - Smart Auto-Lock`) locks the door after 5 minutes of no motion and the door being closed.
*   **Manual Override Recovery**: The system ensures the door is locked even if someone forgets, but it is smart enough to wait if motion is detected nearby.

---

## Motion & Lighting

*   **Garage Motion**: Triggers the garage spotlight and interior lights.
*   **Smart Re-Arm**: If the house was disarmed by a "Sitter" and the garage man door is subsequently locked with no further motion, the system can automatically re-arm the alarm.

---

## Surveillance
*   **Garage Camera**: Integrated with the [AI Cat Locator](Automations#cat-locator) and motion alerts.
*   **Daily Log**: Snapshots are logged to a daily camera log for review.
