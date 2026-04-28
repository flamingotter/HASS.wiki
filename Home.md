# The Guide to Our Smart Home

Welcome to the documentation for our Home Assistant deployment. This wiki serves as a detailed guide to how our home is connected, automated, and maintained.

## Core Principles

While developing our smart home over the years, we have followed these guiding principles:

*   **Seamlessness**: Automations should happen without the occupant knowing and without requiring interaction.
*   **Accessible**: Critical components must always work. The system should not be internet-dependent and must be usable by guests, house/pet sitters, or when other components fail.
*   **Helpful**: Every automation and component must provide tangible value.

## System Overview

Our smart home is powered by **Home Assistant** acting as the central "brain" or glue that holds everything together.

### [Infrastructure](Infrastructure)
Detailed information about our hardware (Shuttle DS61) and the Docker-based software stack including MariaDB, InfluxDB, MQTT, and Node-RED.

### [Automations & Intelligence](Automations)
An overview of our automation philosophy and the specialized "engines" that handle appliance alerts, system maintenance, and AI-powered notifications.

---

## Home Areas

Documentation is organized by area to reflect how we interact with the home:

*   **[Kitchen](Area-Kitchen)**: Zooz ZEN35 Scene Controllers and AI-powered motion snapshots.
*   **[Main Bedroom](Area-Main-Bedroom)**: Wakeup/Bedtime routines and device charging checks.
*   **[Office](Area-Office)**: Scene management and "On Air" status for productivity.
*   **[Garage & Entry](Area-Garage)**: "Shuttle Bay" monitoring and smart auto-locking for the man door.
*   **[3D Printing](3D-Printing)**: Integration with the Bambu Lab P1S, including safety and monitoring.
*   **[Boudoir](Area-Boudoir)**: Motion-based lighting and comfort logic.

---

## [Maintenance & Logging](Maintenance-System)
How we track home maintenance (HVAC, Water Filters, etc.) using automated logging to CSV.
