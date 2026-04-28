# System Infrastructure

Our smart home runs on a robust, locally-hosted infrastructure to ensure reliability and speed.

## Hardware: Shuttle XPC Slim DS61
The system is hosted on a **Shuttle DS61** barebone PC, which provides a compact yet powerful platform for our automation needs.
*   **Form Factor**: Ultra-small form factor (USFF)
*   **Reliability**: Heatpipe cooling system for stable 24/7 operation.

## Environment: Docker Stack
We use a containerized approach to manage our services, ensuring isolation and easy updates. The stack includes:

*   **Home Assistant Container**: The core automation platform.
*   **MariaDB**: Primary database for recorder and history data.
*   **InfluxDB**: Time-series database for long-term sensor data and analytics.
*   **Mosquitto MQTT**: The message broker used for communication between many devices and HA.
*   **Zwave JS UI**: Manages our extensive Z-Wave network (Zooz 800LR Stick).
*   **Node-RED**: Used for complex flow-based automations that complement HA's native automations.
*   **Frigate**: AI-powered NVR for local person and object detection on our cameras.

## Core Services & Integrations

### Network Storage & Media
*   **UniFi Integration**: Deep integration with our UniFi Dream Machine Pro and access points for presence detection and network monitoring.
*   **Monitor Docker**: Used to monitor the health and status of all containers in our stack directly within Home Assistant.

### Communications
*   **MQTT**: Acting as the backbone for many custom sensors (D1 Minis, ESP32s) and third-party integrations.
*   **Mobile App**: Primary interface for notifications and geo-location (Josh & MJ's devices).
