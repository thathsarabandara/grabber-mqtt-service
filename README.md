# 📡 Grabber MQTT Server

> **Repository `10`** · Eclipse Mosquitto MQTT broker configuration and credential provisioning setup for the Grabber ecosystem. Facilitates low-latency, real-time message routing between physical hardware (ESP32 controllers, ESP32-CAMs), microservices (`robot-service`, `telemetry-service`, `ai-service`), and the web operator control hubs.

[![Broker](https://img.shields.io/badge/Broker-Eclipse%20Mosquitto-3C3C3D?logo=eclipse&style=flat-square)]()
[![Port](https://img.shields.io/badge/Port-1883-blue?style=flat-square)]()
[![Network](https://img.shields.io/badge/Network-Bridge-brightgreen.svg?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg?style=flat-square)]()

---

## 🎥 Video Demonstration

<div align="center">
  <a href="https://youtu.be/Mtr7tXCaWqA?si=lXsAIlDwQiaO7-oY">
    <img src="https://img.youtube.com/vi/dQw4w9WgXcQ/maxresdefault.jpg" alt="Grabber Demo Video" width="70%">
  </a>
  <br/>
  <sub>Click the image above to watch the demonstration video on YouTube.</sub>
</div>

---

## 🧭 What Is This Repository?

The **MQTT Server** is the real-time communications backbone of the entire Grabber platform. Running Mosquitto, it coordinates command distribution and sensor telemetry with sub-millisecond latencies.

### Key Core Functions
1. **Decoupled Messaging Hub**: Enables asynchronous messaging between system components.
2. **Auto-provisioning Auth Engine**: Leverages a startup container (`init-mosquitto`) to automatically generate salted, SHA-256 encrypted authentication hashes.
3. **Data Persistence**: Configured to persist broker states, subscriptions, and active message databases to disk across container restarts.
4. **Isolated Shared Network**: Runs on a dedicated internal network, exposing only the default port (1883) to authorized services.

---

## 📦 Project Structure

```
10-grabber-mqtt-server/
├── config/
│   ├── mosquitto.conf      # Core broker settings, listeners, and logging levels
│   └── pwfile              # Generated binary password hashes (created on startup)
├── data/                   # Persistent storage volume for broker states (.db)
├── log/                    # Persistent storage volume for mosquitto.log file
├── .env                    # System authentication credentials (injected to init script)
├── docker-compose.yml      # Service composition configurations
└── README.md
```

### Module Code Index

* **Configuration Modules**:
  * [config/mosquitto.conf](config/mosquitto.conf): Defines listener interfaces (port `1883`), disables anonymous requests (`allow_anonymous false`), maps the target password database (`pwfile`), enables message database saves, and routes logs to both console stdout and `/mosquitto/log/mosquitto.log`.
  * [docker-compose.yml](docker-compose.yml): Coordinates the multi-stage docker initialization. Executes the helper `init-mosquitto` container to generate a hashed password file before starting the main `mosquitto` server.

---

## 🔐 Credentials & Authentication Provisioning

To prevent unauthorized remote operation of the arm, the broker rejects all anonymous messages. Authentication is handled on startup:

```
[docker compose up]
       |
[init-mosquitto Container starts]
       |---> Checks if config/pwfile exists and is not empty
       |        |
       |        +---> NO: Runs 'mosquitto_passwd -b' with .env credentials to generate pwfile
       |        +---> YES: Skips initialization
       |
[grabber-mqtt-server Container starts]
       |---> Mounts config/pwfile and checks credentials for all client connections
```

### Configuration Environment
The following credentials are read from `.env` on first launch:
* **Username**: `thathsara`
* **Password**: `BandaPutha`

---

## 📡 Message Topic Schema & Routing

```
        +------------------[ Mobile App / Dashboard ]------------------+
        |                                                              |
        |  REST Commands                       Websocket Telemetry     |
        v                                                              ^
+-----------------[ Grabber Robot / Telemetry Service ]-----------------+
|                                                                       |
|  Publish Command Topics                     Subscribe Sensor Topics   |
v                                                                       ^
+-------------------------[ MQTT SERVER (1883) ]------------------------+
^                                                                       v
|  Subscribe Commands                         Publish Sensor Telemetry  |
+-------------------[ Physical ESP32 / Firmware ]-----------------------+
```

### 1. Inbound Commands (Published by Backend Services)
* **Joint Movement**: `robot/{robot_id}/commands/move`
  * Payload: `{"servo": 0, "angle": 90.0}`
* **Emergency Halt (E-Stop)**: `robot/{robot_id}/commands/estop`
  * Payload: `{}`
* **Clear E-Stop Lock**: `robot/{robot_id}/commands/clear_estop`
  * Payload: `{}`
* **Home Calibration**: `robot/{robot_id}/commands/home`
  * Payload: `{}`
* **Execute Named Pose**: `robot/{robot_id}/commands/execute-pose`
  * Payload: `{"j1": 90.0, "j2": 100.0, "j3": 60.0, "j4": 90.0}`

### 2. Outbound Telemetry (Published by ESP32 Firmware)
* **Telemetry Data**: `robot/+/telemetry`
  * Payload: `{"angles": {"base": 90.0, "shoulder": 100.0, ...}, "power": {"voltage": 5.0, ...}}`
* **Heartbeat Feed**: `robot/+/heartbeat`
  * Payload: `{"state": "IDLE/BUSY/ERROR", "firmware": "1.0.0"}`
* **Status Updates**: `robot/+/status`
  * Payload: `{"status": "IDLE/BUSY"}`
* **Error Diagnostics**: `robot/+/errors`
  * Payload: `{"errorCode": "SERVO_OVERLOAD", "details": "..."}`

---

## 🚀 Getting Started

### 1. Environment Configurations
Create a `.env` file in the project root:
```env
MQTT_USERNAME="thathsara"
MQTT_PASSWORD="BandaPutha"
```

### 2. Run via Docker Compose
Build and run the Mosquitto container:
```bash
# Deploys both init script and mosquitto server
docker compose up -d --build
```

### 3. Verify Operations
You can monitor connections using the generated log file:
```bash
tail -f log/mosquitto.log
```

---

## 🔗 Related Grabber Repositories

| Repository | Purpose |
|---|---|
| [`01-grabber-architecture`](https://github.com/thathsarabandara/01-grabber-architecture) | System blueprints, MQTT schemas, and database designs |
| [`02-grabber-firmware`](https://github.com/thathsarabandara/02-grabber-firmware) | ESP32 main controller firmware and servo controls |
| [`05-grabber-api-gateway`](https://github.com/thathsarabandara/05-grabber-api-gateway) | Inbound router proxying app REST & WebSocket requests |
| [`06-grabber-auth-service`](https://github.com/thathsarabandara/06-grabber-auth-service) | Service managing user profiles, image updates, and JWT sessions |
| [`07-grabber-robot-service`](https://github.com/thathsarabandara/07-grabber-robot-service) | Service processing joint commands and homing schedules |
| [`08-grabber-telemetry-service`](https://github.com/thathsarabandara/08-grabber-telemetry-service) | Core service publishing live telemetry and webcam captures |
| [`09-grabber-ai-service`](https://github.com/thathsarabandara/09-grabber-ai-service) | Engine orchestrating autonomous sorting tasks and YOLO models |

---

<div align="center">
  <sub>Part of the <strong>Grabber</strong> AI-Powered Industrial Robotic Arm Platform</sub>
</div>
