# Air Quality Monitor with Short-Term Prediction

An ESP32-based air quality monitor that reads gas, temperature, humidity and location, shows the readings on an OLED display, logs them to the cloud and is intended to predict short-term air quality.

> **Status: prototype built; code not yet published.** This folder holds the project brief and architecture. The ESP32 firmware, the prediction notebook and demo media will be added here. No accuracy figures are claimed until the evaluation is published alongside the notebook.

## Hardware

| Part | Role |
| --- | --- |
| ESP32 | Microcontroller and Wi-Fi |
| MQ-135 | Air quality (gas concentration) sensing |
| MQ-6 | LPG and combustible gas sensing |
| DHT11 | Temperature and humidity |
| Neo-6M GPS | Location for each reading |
| OLED display | Local readout |

## Software and services

- Google Sheets as the data log
- WAQI API for reference air quality data
- Blynk for the mobile dashboard and alerts

## Architecture

```mermaid
flowchart LR
    subgraph Device["ESP32 device"]
        MQ135["MQ-135"] --> MCU["ESP32"]
        MQ6["MQ-6"] --> MCU
        DHT["DHT11"] --> MCU
        GPS["Neo-6M GPS"] --> MCU
        MCU --> OLED["OLED display"]
    end
    MCU -->|"Wi-Fi"| Sheets["Google Sheets log"]
    MCU -->|"Wi-Fi"| Blynk["Blynk dashboard and alerts"]
    WAQI["WAQI API"] --> Model["Prediction model"]
    Sheets --> Model
```

## Planned contents

- `code/` — ESP32 firmware
- `ml/` — prediction notebook with its evaluation
- `assets/` — circuit diagram, photos and demo video
