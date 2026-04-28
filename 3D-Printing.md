# 3D Printing

Our 3D printing setup is fully integrated into Home Assistant for monitoring, safety, and convenience.

## Bambu Lab P1S Integration
We use the **Bambu Lab custom component** to track the state of our P1S printer.

### Monitored Data
*   **Print Progress**: Percentage completion and remaining time.
*   **Temperatures**: Nozzle, Bed, and Chamber temperatures.
*   **Status**: Printing, Finishing, Idle, or Error.

---

## Automations

### Safety First
*   **Power Management**: The printer is connected to a smart socket. The system can automatically cut power if safety thresholds are exceeded or if a print failure is detected (via `input_boolean.3dprinter_safety`).
*   **Fan Control**: The chamber fan is automatically set to 100% if the chamber temperature exceeds 106°F to prevent heat creep or part warping. It turns off once the printer is idle and has cooled down.

### Monitoring & Lighting
*   **Chamber Light**: Automatically turns on when a print starts and off when it finishes (or after a delay when idle).
*   **Progress Notifications**: We receive notifications at key milestones (Start, 25%, 50%, 75%, Finish) to keep us informed without needing to check the app manually.

---

## Maintenance
*   **Lead Screw Lubrication**: Tracked via the maintenance engine.
*   **Air Filter Replacement**: Reminder based on print hours.
