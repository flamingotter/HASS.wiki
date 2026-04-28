# Area: Office

The Office is optimized for productivity, with specialized lighting and presence-aware automations.

## Productivity Features

### "On Air" Status
A dedicated `input_boolean.onair` tracks when Josh is in a meeting or recording. 
*   **Visual Indicators**: Lighting changes (e.g., specific colors or brightness) to signal to others in the house that a session is in progress.
*   **Automation**: Triggered manually via Stream Deck or automatically based on workstation activity.

### Office Scenes
We use an `input_select.office_scene_select` to quickly switch between different work modes:
*   **Work**: High-brightness, cool white light for focus.
*   **Reading**: Warmer, dimmed lighting.
*   **Gaming/Relax**: Custom color profiles.

---

## Motion & Presence

### Occupancy Logic
The office uses a sophisticated occupancy model:
1.  **Motion Detection**: Initial trigger via `binary_sensor.motion_indoors_office`.
2.  **Occupancy Boolean**: `input_boolean.occupied_office` stays `on` as long as there is activity, preventing lights from turning off while someone is working at the desk.
3.  **Auto-Off**: Lights and peripherals turn off automatically once the office is confirmed empty via the `timer.timer_office`.

### Hardware Peripherals
*   **Office Strip**: Power control for monitors, chargers, and desk accessories via `switch.office_strip_socket_06`.
*   **Office Echo**: Used for voice-triggered scenes and notifications.
