<h1 align="center">
  <br>
  <img src="https://github.com/home-anthill/docs/blob/master/icons/logo512.png?raw=true" alt="home-anthill logo" width="220">
  <br>
  <br>
  Home Anthill
  <br>
</h1>

<p align="center">
  A self-hosted IoT home automation platform built around ESP32 devices, MQTT, Kubernetes microservices, a React dashboard, and an Android app.
</p>

---

## Start Here

The fastest way to understand or run home-anthill is through the documentation repository:

| Need | Start with |
|------|------------|
| Run the platform locally | [Local development setup](https://github.com/home-anthill/docs/blob/master/local-development.md) |
| Flash and wire ESP32 devices | [Firmware install guide](https://github.com/home-anthill/docs/blob/master/firmwares-install.md) |
| Download the main project workspace | [download-full-project.sh](https://github.com/home-anthill/docs/blob/master/download-full-project.sh) |
| Seed a local development database | [fill-local-db.sh](https://github.com/home-anthill/docs/blob/master/fill-local-db.sh) |
| Understand service flows visually | [Architecture diagrams](https://github.com/home-anthill/docs/tree/master/diagrams) |
| Try the HTTP APIs | [Bruno API collections](https://github.com/home-anthill/docs/tree/master/bruno-collections) |

### Quick Start: Full Checkout

Use the full-project helper when you want the main service, app, firmware, and infrastructure repositories in one local workspace:

```bash
curl -fsSLO https://raw.githubusercontent.com/home-anthill/docs/master/download-full-project.sh
sh download-full-project.sh
cd home-anthill
```

Then follow [Local development setup](https://github.com/home-anthill/docs/blob/master/local-development.md) to start MongoDB, Redis, RabbitMQ, Mosquitto, and the services you need.

After `api-server` and `admission` are running, seed sample homes, rooms, devices, and assignments with:

```bash
curl -fsSLO https://raw.githubusercontent.com/home-anthill/docs/master/fill-local-db.sh
chmod +x fill-local-db.sh
./fill-local-db.sh "<JWT_VALUE>" "oauth_session=<COOKIE_VALUE>"
```

`fill-local-db.sh` defaults to `API_SERVER=http://localhost:8082` and `ADMISSION_SERVER=http://localhost:8099`; override those environment variables if your local services use different addresses.

## What Is Home Anthill?

**home-anthill** is a full-stack home automation project for collecting sensor data, controlling devices, tracking device presence, and sending mobile notifications.

The system starts at the edge: ESP32 microcontrollers run environmental sensor nodes, infrared air-conditioner controllers, or an offline-first thermostat. They communicate over MQTT with a backend that validates, routes, stores, and exposes device state through APIs. Users interact with the platform through a web dashboard and an Android app backed by GitHub OAuth2 authentication.

The project is intentionally split into focused repositories. Each service owns a small part of the system, while the `docs` and `deployer` repositories explain how to run everything together locally or on Kubernetes.

## What It Can Do

- Register homes, rooms, devices, profiles, and sensors.
- Collect temperature, humidity, motion, light, air pressure, and air quality readings from ESP32 devices.
- Control supported devices, including infrared air conditioners and thermostat-style controllers.
- Run an offline-first heating or cooling thermostat with persisted setpoint and tolerance settings, hysteresis control, and dedicated heat, cold, fan, and pump outputs.
- Bench-test the thermostat without a physical thermocouple by using a second ESP32-S3 as an MCP9600 I2C simulator.
- Track whether devices are online by consuming signed MQTT presence messages.
- Store sensor history in MongoDB and online state in Redis.
- Send Firebase Cloud Messaging notifications when monitored devices go offline.
- Provide REST and gRPC APIs for web, mobile, and service-to-service workflows.
- Run locally with Docker-based infrastructure or in production on a K3s Kubernetes cluster.

## Security Model

Device and service messages are designed around signed payloads rather than trusted plaintext messages:

- MQTT sensor and presence messages include signed payloads with timestamp, nonce, and HMAC validation.
- `producer` forwards MQTT messages into RabbitMQ, and `consumer` verifies RabbitMQ message HMACs before applying side effects.
- `consumer` and `alarm-receiver` use Redis `SET NX EX` replay keys to reject reused signed nonces.
- Public user-facing APIs use GitHub OAuth2 and JWT-backed sessions.
- Profile device API tokens are stored hashed and encrypted in MongoDB, not as plaintext token fields.

Production deployments terminate public TLS at the Kubernetes ingress layer. Internal service traffic is expected to run inside the cluster network.

## Firmware Projects

The [`firmwares`](https://github.com/home-anthill/firmwares) repository contains independently buildable ESP32 projects:

| Project | Purpose |
|---------|---------|
| `dht-light` | Publish DHT22 temperature and humidity readings plus Grove digital light measurements. |
| `airquality-motion` | Publish Grove air-quality readings and 24G MmWave HLK-LD2410C motion events. |
| `barometer` | Publish atmospheric-pressure readings from a XENSIV sensor. |
| `ac-beko` | Receive signed MQTT commands and control a Beko air conditioner over COOLIX infrared. |
| `ac-lg` | Receive signed MQTT commands and control an LG air conditioner over LG infrared. |
| `thermostat` | Run offline-first heating or cooling control from an MCP9600 thermocouple, with hysteresis, persisted configuration, safe output initialization, and MQTT integration. |
| `thermostat-mcp9600-simulator` | Emulate an MCP9600 over I2C on a second ESP32-S3 for thermostat bench testing. |

Supported controller work includes Beko `RG52A9/BGEF` and LG `AKB74955603` style IR remotes, with firmware integration built on [`crankyoldgit/IRremoteESP8266`](https://github.com/crankyoldgit/IRremoteESP8266).

The device projects use Arduino CLI and include host-side CMake/GoogleTest suites. The MCP9600 simulator is a standalone ESP-IDF project.

## Core Repositories

| Repository | Language | Role |
|------------|----------|------|
| [api-server](https://github.com/home-anthill/api-server) | Go | Central REST API for homes, rooms, devices, profiles, auth, and web/mobile workflows. |
| [api-devices](https://github.com/home-anthill/api-devices) | Go | gRPC service for device registration and MQTT value publishing. |
| [admission](https://github.com/home-anthill/admission) | Go | REST and gRPC gateway for admitting/registering devices and sensors. |
| [register](https://github.com/home-anthill/register) | Rust | Sensor registration and sensor data retrieval backed by MongoDB. |
| [producer](https://github.com/home-anthill/producer) | Rust | MQTT-to-RabbitMQ bridge for sensor/event ingestion. |
| [consumer](https://github.com/home-anthill/consumer) | Rust | RabbitMQ consumer that verifies and persists sensor messages into MongoDB. |
| [alarm-api](https://github.com/home-anthill/alarm-api) | Rust | REST API for device online state, Redis-backed presence, and FCM token management. |
| [alarm-receiver](https://github.com/home-anthill/alarm-receiver) | Rust | MQTT-to-Redis service that records signed device presence updates. |
| [alarm-notifier](https://github.com/home-anthill/alarm-notifier) | Rust | Offline-device monitor that sends Firebase Cloud Messaging notifications. |
| [gui](https://github.com/home-anthill/gui) | TypeScript / React | Web dashboard for homes, rooms, devices, sensors, and account workflows. |
| [app](https://github.com/home-anthill/app) | Kotlin / Android | Android app with GitHub OAuth2, device management, and push notifications. |
| [firmwares](https://github.com/home-anthill/firmwares) | C++ / Arduino / ESP-IDF | ESP32 sensor nodes, infrared AC controllers, an offline-first thermostat, and an MCP9600 simulator. |

## Infrastructure And Tooling

| Repository | Purpose |
|------------|---------|
| [docs](https://github.com/home-anthill/docs) | Architecture diagrams, local setup guides, deployment docs, firmware install docs, and API collections. |
| [deployer](https://github.com/home-anthill/deployer) | Helm chart for deploying the full platform to Kubernetes. |
| [mosquitto](https://github.com/home-anthill/mosquitto) | Mosquitto MQTT broker image with a dynamic auth entrypoint. |
| [sharded-mongodb-compose](https://github.com/home-anthill/sharded-mongodb-compose) | Docker Compose setup for the local sharded MongoDB cluster used by development and tests. |
| [k8s-config-reloader](https://github.com/home-anthill/k8s-config-reloader) | Kubernetes sidecar that watches mounted ConfigMaps/Secrets and signals another process on change. |
| [esp32-configurator](https://github.com/home-anthill/esp32-configurator) | Python CLI that generates ESP32 C header configuration from YAML. |
| [mqtt-communication-checker](https://github.com/home-anthill/mqtt-communication-checker) | Local end-to-end CLI that preflights the stack, publishes signed sensor, presence, and controller messages, and verifies MongoDB/Redis effects. |

## How The Data Flows

1. An ESP32 publishes signed MQTT sensor or presence data to Mosquitto.
2. `producer` receives sensor messages and writes them to RabbitMQ.
3. `consumer` verifies message integrity and replay state, then stores sensor values in MongoDB.
4. `alarm-receiver` receives presence messages, verifies them, and updates Redis.
5. `online` exposes online state and FCM token APIs.
6. `alarm-notifier` checks Redis for offline devices and sends mobile notifications.
7. `api-server`, `api-devices`, and `admission` manage user-facing device, home, room, profile, and registration workflows.
8. `gui` and `app` give users web and mobile access to the same backend.

The thermostat keeps its heating or cooling control loop on the ESP32, so local temperature control continues without backend connectivity; MQTT connects it to registration, telemetry, and remote configuration workflows.

## Documentation

| Guide | Description |
|-------|-------------|
| [Local development setup](https://github.com/home-anthill/docs/blob/master/local-development.md) | Run the supporting infrastructure and services on a development machine. |
| [Architecture diagrams](https://github.com/home-anthill/docs/tree/master/diagrams) | Visual diagrams for registration, control, sensor ingestion, notifications, and the overall platform. |
| [Firmware install](https://github.com/home-anthill/docs/blob/master/firmwares-install.md) | Wire hardware, configure Arduino tooling, and flash ESP32 firmware. |
| [Hetzner / K8s deployment](https://github.com/home-anthill/docs/blob/master/hetzner-install.md) | Deploy the platform to a K3s cluster with ingress, TLS, and supporting infrastructure. |
| [Bruno API collections](https://github.com/home-anthill/docs/tree/master/bruno-collections) | Ready-to-run API requests for local and deployed environments. |

For a full local checkout, see [`docs/download-full-project.sh`](https://github.com/home-anthill/docs/blob/master/download-full-project.sh), which clones the main service, app, firmware, and infrastructure repositories into one workspace.

## Technology Snapshot

| Layer | Technologies |
|-------|--------------|
| Edge devices | ESP32, Arduino C++, ESP-IDF, MQTT, infrared control, I2C |
| Backend services | Go, Rust, REST, gRPC, Protobuf |
| Web and mobile | React, Mantine, Redux Toolkit, Android, Kotlin, Jetpack Compose |
| Messaging | Mosquitto MQTT, RabbitMQ |
| Data stores | MongoDB, Redis |
| Infrastructure | Docker, Helm, Kubernetes/K3s, NGINX Gateway Fabric, Cilium, cert-manager |

## Development Notes

Most repositories include their own README and service-specific development guidance. In general:

- Go and Rust services use `make build` and `make test` where available.
- The React dashboard uses npm, Vite, Nx, Vitest, React Testing Library, and MSW.
- Android builds use Gradle and Jetpack Compose.
- Firmware device builds use `arduino-cli` and generated configuration headers; host tests use CMake/GoogleTest, and the MCP9600 simulator uses ESP-IDF.
- Local integration testing depends on MongoDB, Redis, RabbitMQ, and Mosquitto running with the documented local settings.

## Next Steps

The current roadmap is tracked in the public [home-anthill project board](https://github.com/orgs/home-anthill/projects/1/views/1). Use the board as the source of truth for planned work, active items, completed work, and priority changes across repositories.

### Active Public Issues

| Item | Repository |
|------|------------|
| [add gas CH4 sensor](https://github.com/home-anthill/firmwares/issues/3) | `home-anthill/firmwares` |

### Project Board Drafts

| Item | Repository |
|------|------------|
| [support real time notifications also from 'motion' sensors](https://github.com/orgs/home-anthill/projects/1/views/1) | Draft item |
| [add sharing home options to invite other users to use your home](https://github.com/orgs/home-anthill/projects/1/views/1) | Draft item |
| [find better names for all repos/services](https://github.com/orgs/home-anthill/projects/1/views/1) | Draft item |
| [improve accessibility of web app and android app](https://github.com/orgs/home-anthill/projects/1/views/1) | Draft item |
