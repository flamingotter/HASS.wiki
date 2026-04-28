# Area: Boudoir

The Boudoir features specialized lighting designed for comfort and ambiance, all managed through automated motion logic.

## Lighting

We have several layers of lighting in the Boudoir:
*   **Main Light**: The primary overhead illumination.
*   **Lamps**: Bedside or accent lamps for softer lighting.
*   **Fairy Lights**: Decorative lighting for ambiance.

---

## Motion Automations

Lighting in the Boudoir is managed by the `Motion Boudoir` automation, which uses:
*   **Trigger**: `binary_sensor.boudoir_sensor_motion_detection`
*   **Timer**: `timer.timer_boudoir`

### Dynamic Lighting Logic
The system intelligently chooses which lights to activate based on the time of day and the home's state:
*   **Daytime/Active**: Turns on the main light and lamps for visibility.
*   **Relax/Evening**: May only activate the fairy lights or dimmed lamps.
*   **Adaptive Sync**: Integrated with our [Adaptive Lighting](Area-Kitchen#adaptive-lighting) system to ensure color temperature is appropriate for the time of day.
