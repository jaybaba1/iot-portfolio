# Day 1 — IoT Architecture & Ecosystems

## What I Built
A complete 3-tier IoT architecture for a smart factory floor.

## Architecture
- **Tier 1 (Perception):** 30 ESP32 sensors (temp, vibration, pressure, gas)
- **Tier 2 (Network/Edge):** Raspberry Pi gateway running Node-RED + Mosquitto
- **Tier 3 (Application):** AWS IoT Core → Lambda → InfluxDB → Grafana

## Key Concepts Learned
- 3-tier IoT architecture
- MQTT protocol over WiFi (IEEE 802.11)
- Edge vs Fog vs Cloud computing
- IoT vs IIoT differences
- Hard vs soft real-time systems

## Interview Questions I Can Now Answer
- Walk me through a complete IoT data pipeline from sensor to dashboard
- When would you choose fog computing over cloud?
- What is the difference between IoT and IIoT?
