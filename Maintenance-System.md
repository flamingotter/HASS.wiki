# Maintenance Logging System

To ensure our home runs smoothly, we have implemented an automated logging system for recurring maintenance tasks.

## How it Works

The system uses a centralized script called `system_log_maintenance_task` to record completion of tasks. 

### The Maintenance Log
All completed tasks are appended to a CSV file located at `climate_control_log.csv`. 
*   **Format**: `"Date","Time","Task Name","Status"`
*   **Storage**: Stored locally on the Home Assistant host for easy export or visualization.

---

## Logged Tasks

We currently track several critical systems:

1.  **HVAC Filter**: Reminder and logging for air filter changes.
2.  **Water Filter**: Tracking the replacement of our home water filtration system.
3.  **Generator Test**: Ensuring the backup generator is tested regularly.
4.  **3D Printer Maintenance**: Logging lubrication and filter changes for the Bambu Lab P1S.

---

## Automation Flow

1.  **Reminder**: A timer or date-based trigger sends a notification when a task is due.
2.  **Action**: Once the task is performed, we trigger the log script (via a button in the UI or a voice command).
3.  **Recording**: The script captures the current timestamp and the task name, then appends it to the CSV.
4.  **Confirmation**: A notification is sent to Josh's mobile device confirming the log has been updated.

## Usage
To log a task manually from the UI, use the dedicated buttons in the **Maintenance Dashboard**, which call scripts like `script.log_hvac_maintenance`.
