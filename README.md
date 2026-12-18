# AEROSENSE-AI
Intelligent Smoke, Aerosol &amp; Air Signature Detection System
<div align="center">

# AEROSENSE AI
### Intelligent Smoke, Aerosol & Air Signature Detection

**Embedded Systems · Edge AI · Environmental Sensing · IoT**

![AEROSENSE AI 3D product concept](images/product-concept.png)

</div>

## Overview

AEROSENSE AI is a proposed intelligent environmental monitoring system designed to analyze airborne particles and gas-sensor patterns, distinguish smoke-like and vapor-like events from common environmental interference, and provide real-time monitoring through an interactive dashboard.

The project combines multi-sensor acquisition, embedded firmware, time-series feature extraction, machine learning, and IoT visualization to explore reliable air-signature classification and reduce false alarms.

> **Project status:** Research and development concept. The illustrations show alternative industrial-design concepts, not photographs of a manufactured prototype or screenshots of tested software. The dashboard values are illustrative. Hardware integration, data collection, model training, and validation are planned; no accuracy or detection performance is claimed.

## Project Objectives

- Collect synchronized environmental sensor readings.
- Research differences between normal air, smoke-like particles, vapor-like aerosols, cooking emissions, and other environmental conditions.
- Train and evaluate a multi-class machine learning model using safely and legally acquired labeled data.
- Implement real-time monitoring, event logging, and confidence-aware alerts.
- Evaluate false-positive rates, sensor drift, and performance across different rooms and environmental conditions.

## Proposed System Architecture

![Proposed architecture](images/system-architecture.png)

```mermaid
flowchart LR
    A[Environmental Air] --> B[Gas and Particle Sensors]
    B --> C[ESP32-S3]
    C --> D[Preprocessing and Feature Extraction]
    D --> E[ML Classification]
    E --> F[Dashboard and Alerts]
    E --> G[Event Logs]
```

## Hardware Configuration

| Component | Proposed Function |
| --- | --- |
| ESP32-S3 | Sensor acquisition, embedded processing and Wi-Fi communication |
| BME688 | Gas-resistance patterns, temperature, humidity and pressure sensing |
| PMS5003 | Optical particulate measurement for PM1.0, PM2.5 and PM10 |
| OLED display | Local operating status and sensor visualization |
| Status LEDs | Power, sensing and event indicators |
| USB power supply | Regulated power appropriate to the selected modules |
| Ventilated enclosure | Protection and a defined air-sampling path |

The exact modules, voltage requirements, current budget, pin configuration, airflow layout and enclosure design must be checked against component documentation before assembly.

## Software & AI Technology Stack

| Layer | Proposed Technology |
| --- | --- |
| Firmware | C/C++ and Arduino framework or ESP-IDF |
| Data collection | Serial or Wi-Fi telemetry, timestamped CSV/JSON |
| Data analysis | Python, pandas, NumPy |
| Machine learning | scikit-learn; candidate Random Forest and other baseline classifiers |
| Deployment | On-device inference if model size and memory allow, or local-server inference |
| Dashboard | HTML, CSS, JavaScript and a local telemetry service |
| Storage | SQLite or CSV event logs |

## Target Classification Categories

| Target label | Intended interpretation |
| --- | --- |
| Normal Air | Baseline environmental conditions |
| Smoke-like | Sensor patterns consistent with smoke-associated particles and gases |
| Vapor-like | Sensor patterns consistent with aerosol or vapor-associated events |
| Cooking Fumes | Common kitchen emission patterns |
| Other VOCs | Changing gas-sensor patterns from other environmental sources |
| Unknown | Low-confidence, ambiguous, mixed, or previously unseen conditions |

These are research labels, not definitive chemical identification. The proposed sensors are not selective enough to prove that a person smoked or vaped; different sources can produce overlapping signatures.

## AI Training Workflow

1. Calibrate sensors and establish stable background baselines.
2. Collect authorized sensor recordings and annotate verified source classes.
3. Record environmental conditions, sensor identity, and session information.
4. Clean readings, identify faulty samples, and construct time-windowed features.
5. Separate training, validation and test recordings by session and ideally by device or location to reduce data leakage.
6. Train baseline classifiers and compare their performance.
7. Evaluate per-class precision, recall, F1 score, confusion matrix, false alarms per monitoring period, and unknown-class handling.
8. Set confidence thresholds and validate the model on independent conditions before any operational deployment.

### Proposed Dataset Schema

| Field | Description |
| --- | --- |
| timestamp | Time of measurement |
| session_id | Independent collection session |
| device_id | Sensor unit identifier |
| temperature_c | Temperature in degrees Celsius |
| humidity_pct | Relative humidity |
| pressure_hpa | Atmospheric pressure |
| gas_resistance_ohm | Raw gas-sensor resistance |
| pm1_ug_m3 | PM1.0 particulate estimate |
| pm2_5_ug_m3 | PM2.5 particulate estimate |
| pm10_ug_m3 | PM10 particulate estimate |
| label | Verified research class or unknown |

## Dashboard Concept

![Dashboard design concept](images/dashboard-concept.png)

Planned interface capabilities include:

- Live environmental readings and time-series charts
- Estimated class and model confidence
- Normal, unusual and uncertain event states
- Session capture and CSV export
- Event history and sensor connectivity indicators
- Configurable notifications with duplicate-alert suppression

## Development Roadmap

- [ ] Design and assemble an initial sensing prototype.
- [ ] Implement firmware and telemetry validation.
- [ ] Build the recording interface and dashboard.
- [ ] Acquire and label safe, authorized datasets.
- [ ] Train and evaluate baseline machine learning classifiers.
- [ ] Test on independent environments and assess false alarms.
- [ ] Optimize inference and document verified operating limits.

## Safety, Privacy & Limitations

- Use existing lawful datasets or qualified laboratory partners for smoke and aerosol recordings where possible. Do not start smoking or vaping for this project or intentionally expose people to hazardous fumes.
- Any controlled tests involving hazardous or flammable vapors must be conducted only by qualified personnel under an approved laboratory safety procedure and applicable law.
- Obtain authorization before collecting data on property used by others. Do not treat a sensor classification as proof of individual misconduct.
- This research prototype is not a certified fire alarm, chemical identification instrument, medical device, or replacement for required safety systems.
- Environmental humidity, airflow, sensor drift and overlapping sources can affect classifications. Report performance only after independent validation.

## Potential Applications

- Indoor air-quality research
- Environmental monitoring experiments
- Embedded AI and IoT education
- Research into false-alarm reduction for aerosol events
- Authorized facility monitoring feasibility studies

## Repository Assets

```text
AEROSENSE-AI/
├── README.md
    ├── product-concept.png
    ├── system-architecture.png
    └── dashboard-concept.png
```

This repository package documents the proposed project and contains original design illustrations. Firmware, collected datasets, trained models and dashboard source code are not included in this concept release.

---

<div align="center">

**AEROSENSE AI** — Exploring intelligent environmental sensing through embedded systems and machine learning.

</div>
