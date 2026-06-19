# Grabber MQTT Server

This directory contains the Docker configuration for the Eclipse Mosquitto MQTT broker used by the Grabber project.

## Overview

The MQTT broker facilitates real-time communication between the robot (firmware), backend services (`robot-service`, `telemetry-service`), and other system components.

**Architecture Flow:**
`Dashboard` -> `API Gateway` -> `Robot Service` -> `MQTT Server` -> `Robot`

## Setup & Running

1. **Start the server:**
   ```bash
   docker compose up -d
   ```

2. **Initialization:**
   The `init-mosquitto` container will automatically run on the first startup to generate the authenticated user credentials in `config/pwfile`.

## Credentials

The default credentials configured for this development environment are:
- **Username:** `grabber_admin`
- **Password:** `grabber_secret`

## Standard Topics

*   `grabber/telemetry` - For sensor data, battery status, and position.
*   `grabber/control` - For movement commands and actuator control.
*   `grabber/status` - For online/offline heartbeat (Last Will and Testament).

## Ports

- `1883`: Standard MQTT port (requires authentication).

*(Note: WebSockets over port 9001 are disabled as the web dashboard communicates via the API Gateway rather than directly to the MQTT broker).*
