
<h1 align="center">Zigbee Gateway Prototype</h1>

<p align="center">
  Zigbee-to-WiFi Gateway for Energy Monitoring and IoT Communication
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-Embedded-E7352C?style=flat-square">
  <img src="https://img.shields.io/badge/Zigbee-Wireless-EB0443?style=flat-square">
  <img src="https://img.shields.io/badge/C%2B%2B-Firmware-00599C?style=flat-square">
  <img src="https://img.shields.io/badge/HTTP-IoT-15803D?style=flat-square">
  <img src="https://img.shields.io/badge/HCMUT-Academic_Project-0055A4?style=flat-square">
</p>

## Overview

An ESP32-based Zigbee gateway prototype designed to bridge wireless energy monitoring devices with an HTTP server through WiFi.

The gateway integrates UART data acquisition, JSON-based communication, direct OLED control, and connection status monitoring.

## Key Features

- Zigbee-to-WiFi data forwarding
- UART-based data acquisition
- HTTP POST and JSON communication
- HTTP GET fallback for unsupported POST requests
- Duplicate data filtering
- UART buffer overflow protection
- Direct OLED control through I2C
- Custom 5 × 7 bitmap font
- WiFi connection status monitoring
- Zigbee signal timeout detection
- LED-based status indication
- Multi-device energy telemetry simulation

## System Architecture

```mermaid
flowchart LR
    DEV["Zigbee Devices"] --> ZB["Zigbee Module"]
    ZB -->|UART| ESP["ESP32 Gateway"]
    ESP -->|I2C| OLED["OLED Display"]
    ESP -->|GPIO| LED["Status LEDs"]
    ESP -->|WiFi / HTTP| SERVER["Remote Server"]
```

## Hardware Design

### Gateway Prototype

<p align="center">
  <img src="assets/images/gateway.jpg" width="600">
</p>

### Pin Configuration

| Interface | GPIO | Purpose |
| :--- | :--- | :--- |
| UART RX | 20 | Zigbee data reception |
| UART TX | 21 | Serial transmission |
| I2C SDA | 8 | OLED data |
| I2C SCL | 9 | OLED clock |
| Green LED | 4 | New data indication |
| Red LED | 10 | Signal timeout indication |

## Firmware Design

### Data Processing

```mermaid
flowchart TD
    RX["Receive UART Data"] --> CHECK{"New Non-empty Data?"}
    CHECK -->|No| WAIT["Continue Monitoring"]
    CHECK -->|Yes| JSON["Build JSON Payload"]
    JSON --> POST["HTTP POST"]
    POST --> STATUS{"HTTP 405?"}
    STATUS -->|Yes| GET["HTTP GET Fallback"]
    STATUS -->|No| OLED["Update Status"]
    GET --> OLED
    OLED --> WAIT
```

### Communication Parameters

| Parameter | Specification |
| :--- | :--- |
| UART Baud Rate | 38400 bps |
| UART Configuration | 8N1 |
| I2C Clock | 100 kHz |
| OLED Address | 0x3C |
| OLED Resolution | 128 × 64 |
| Signal Timeout | 10 seconds |
| HTTP Timeout | 5 seconds |
| OLED Check Interval | 5 seconds |
| WiFi Check Interval | 10 seconds |
| Data Format | JSON |

### Energy Monitoring Data

| Parameter | Description |
| :--- | :--- |
| SN | Device serial number |
| UA, UB, UC | Phase voltage |
| IA, IB, IC | Phase current |
| PA, PB | Power fields |
| E | Energy consumption |

The firmware also generates simulated telemetry for three devices to test server communication.

## Tools

| Technology | Purpose |
| :--- | :--- |
| ESP32 | Gateway processing |
| Arduino Framework / C++ | Embedded firmware |
| Zigbee | Wireless device communication |
| UART | Serial data acquisition |
| I2C | OLED communication |
| WiFi | Network connectivity |
| HTTP / JSON | Server communication |

## Project Files

- `firmware/gatewayfull.txt` — Gateway firmware source
- `assets/images/gateway.jpg` — Hardware prototype

## Limitations

- HTTP communication is not encrypted.
- Persistent buffering and automatic retransmission are not implemented.
- Simulated telemetry is included for communication testing.
- Zigbee network management is handled externally.
- Further hardware validation is required.

---

<p align="center">
  Nguyen Minh Thanh
</p>
