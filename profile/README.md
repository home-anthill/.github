<h1 align="center">
  <br>
  <img src="https://github.com/home-anthill/docs/blob/master/icons/logo512.png?raw=true" alt="ks89/home-anthill" width="220">
  <br>
  <br>
Home Anthill
  <br>
</h1>

**home-anthill** is an IoT home automation system where ESP32 microcontrollers send sensor data (temperature, humidity, motion, air quality, light, air pressure, etc.) over MQTT. A Kubernetes-based microservice backend collects, stores, and exposes that data via REST/gRPC APIs. A React web UI and an Android mobile app let users manage their devices remotely.

## Architecture

```
ESP32 devices
    │  MQTT (TLS)
    ▼
Mosquitto (MQTT broker)
    ├──► online-receiver ──► Redis ◄── online ◄── online-alarm ──► FCM (push)
    └──► producer ──► RabbitMQ ──► consumer ──► MongoDB (sensors DB)

api-devices (gRPC) ◄──► admission (REST/gRPC)
api-server (REST) ──► MongoDB (main DB)
    ▲
  gui (React) / app (Android)  ──  GitHub OAuth2
```

## Firmware types

There are 3 types of ESP32 firmwares:
- **`controllers`** — control devices like Air Conditioners (supports Beko `RG52A9/BGEF` and LG `AKB74955603`; extendable via [`crankyoldgit/IRremoteESP8266`](https://github.com/crankyoldgit/IRremoteESP8266))
- **`sensors`** — read temperature, humidity, light (lux), air quality, motion, air pressure
- **`hybrid`** — both control and sense

## Services

| Repository | Language | Role |
|------------|----------|------|
| [api-server](https://github.com/home-anthill/api-server) | Go | Central REST API: homes, rooms, devices, profiles, auth |
| [api-devices](https://github.com/home-anthill/api-devices) | Go | gRPC service: device registration + MQTT value publishing |
| [admission](https://github.com/home-anthill/admission) | Go | REST + gRPC: device/sensor registration gateway |
| [register](https://github.com/home-anthill/register) | Rust | Sensor registration and data retrieval (MongoDB) |
| [producer](https://github.com/home-anthill/producer) | Rust | MQTT → RabbitMQ bridge |
| [consumer](https://github.com/home-anthill/consumer) | Rust | RabbitMQ → MongoDB: persists sensor data |
| [online](https://github.com/home-anthill/online) | Rust | Tracks device online status in Redis; manages FCM tokens |
| [online-receiver](https://github.com/home-anthill/online-receiver) | Rust | MQTT → Redis: stores device presence with timestamps |
| [online-alarm](https://github.com/home-anthill/online-alarm) | Rust | Polls Redis for offline devices; sends FCM push notifications |
| [gui](https://github.com/home-anthill/gui) | TypeScript (React) | Web dashboard: homes, devices, sensors |
| [app](https://github.com/home-anthill/app) | Kotlin (Android) | Mobile app: GitHub OAuth2, device management, FCM notifications |
| [firmwares](https://github.com/home-anthill/firmwares) | C++ (Arduino) | ESP32 firmware: sensor, controller, thermostat variants |
| [deployer](https://github.com/home-anthill/deployer) | Helm | Kubernetes Helm chart for full platform deployment |
| [mosquitto](https://github.com/home-anthill/mosquitto) | Go + Docker | MQTT broker with dynamic auth entrypoint |
| [esp32-configurator](https://github.com/home-anthill/esp32-configurator) | Python | CLI: generates C header files from YAML config for ESP32 firmware |
| [mqtt-communication-checker](https://github.com/home-anthill/mqtt-communication-checker) | Python | Local development helper: publishes MQTT messages and verifies local stores |
| [k8s-config-reloader](https://github.com/home-anthill/k8s-config-reloader) | Go | K8s sidecar: watches ConfigMaps/Secrets, sends SIGHUP on change |
| [docs](https://github.com/home-anthill/docs) | — | Architecture diagrams, setup guides, API collections |

## Documentation

| Guide | Description |
|-------|-------------|
| [Local development setup](https://github.com/home-anthill/docs/blob/master/local-development.md) | Run the full stack locally with Docker |
| [Hetzner / K8s deployment](https://github.com/home-anthill/docs/blob/master/hetzner-install.md) | Production deployment on a K3s cluster (Hetzner) |
| [Firmware install](https://github.com/home-anthill/docs/blob/master/firmwares-install.md) | Flash ESP32 firmware with arduino-cli |
| [Architecture diagrams](https://github.com/home-anthill/docs/tree/master/diagrams) | Draw.io diagrams: register, control, sensor, notification flows |
| [Bruno API collections](https://github.com/home-anthill/docs/tree/master/bruno-collections) | Ready-to-use API request collections |
