<div align="center">
  <img src="LOgo.png" alt="AEGIS Mission Control Logo" width="180" />

  # 🛡️ AEGIS Mission Control

  **AI-Assisted Campus Emergency Monitoring & Response**

  [![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
  [![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
  [![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
  [![ESP32](https://img.shields.io/badge/ESP32-C++-E7352C?style=for-the-badge)](https://www.espressif.com/)
  [![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
  [![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=firebase)](https://firebase.google.com/)
</div>

## What is AEGIS?

**AEGIS Mission Control** is a multi-building campus safety prototype that brings together ESP32 sensor nodes, computer vision, AI-assisted incident analysis, a web command dashboard, and a Flutter mobile app.

It is designed to help campus security teams understand an incident sooner and share clear, building-wide safety advisories with students, staff, and visitors.

## The problem

Safety information is often spread across separate alarms, cameras, and monitoring systems. During an incident, responders may have to piece together information from several places before they can understand what is happening.

AEGIS brings these sources into one workflow so that sensor events and visual context can be correlated, reviewed, and shared through a common operational picture.

## What it does

- **Collects building data:** ESP32 nodes provide environmental and occupancy-related readings such as temperature, gas, flame, motion, and distance, depending on the connected hardware.
- **Tracks people:** AEGIS Vision uses YOLO-based person detection and line-crossing logic to estimate entrance and exit movement.
- **Correlates events:** The FastAPI backend validates incoming data, combines related signals, and builds incident records.
- **Uses AI for decision support:** Gemini and the configured local-model integration can help summarize incident context, assess reported evidence, and draft operator-facing guidance.
- **Shares alerts:** The web dashboard and Flutter app are designed to present the same building-level incident information and public advisories.
- **Keeps an incident record:** MongoDB and the configured Firebase integration support persistence and synchronization across the system.

## Why it is needed

A single sensor reading does not always explain an incident. A temperature increase, a gas reading, or unusual movement may need more context before an operator can decide what to do.

AEGIS is intended to reduce that information gap by combining multiple inputs and presenting a clearer incident view, including its location, supporting signals, status, and recommended next steps.

## What is novel about our approach?

AEGIS does not claim that ESP32, YOLO, sensor fusion, or generative AI are new individually. Its project-level contribution is the way these capabilities are connected into one campus response workflow:

1. **Multi-source context:** environmental readings and occupancy-related visual events can be considered together rather than viewed as isolated alerts.
2. **Central incident reasoning:** a backend validation and fusion layer prepares structured evidence before AI-assisted analysis and summaries are produced.
3. **Building-wide communication:** the same incident advisory can be shared with operators through Mission Control and with occupants through the Guardian app, without requiring individual location tracking.
4. **Multi-building design:** buildings and floors are represented as identifiable parts of one system, allowing the prototype to demonstrate a response that can scale beyond a single room.

The novelty is in this integrated workflow and its demonstrable coordination—not in claiming a new detection algorithm.

## System architecture

```mermaid
graph TD
    subgraph Edge[Edge layer]
        ESP[ESP32 sensor nodes]
        VISION[AEGIS Vision: camera and YOLO person tracking]
    end

    subgraph Core[Core services]
        FB[(Firebase RTDB)]
        API[FastAPI backend]
        AI[Gemini / configured local model]
        DB[(MongoDB)]
    end

    subgraph Clients[User interfaces]
        WEB[Next.js Mission Control]
        APP[Flutter AEGIS Guardian]
    end

    ESP --> FB
    FB --> API
    VISION --> API
    API <--> AI
    API --> DB
    API -->|Live updates| WEB
    API -->|Incident advisories| APP
```

## Repository layout

| Component | Directory | Purpose |
|---|---|---|
| ESP32 hardware | `Hardware/` | Sensor-node firmware |
| AI backend | `aegis_backend/` | FastAPI, event validation, sensor fusion, AI, storage and WebSockets |
| Computer vision | `aegis_vision/` | YOLO-based person detection, tracking and occupancy events |
| Web dashboard | `website/` | Central operator interface |
| Mobile app | `aegisguardian/` | Building-wide alerts and safety information |

## Current scope and safety note

The supplied YOLOv8 Nano COCO model is configured for person detection (`class 0`). It supports occupancy-related tracking; it does **not** by itself detect fire or smoke. Those capabilities require an appropriate model or other validated detection source.

AEGIS is a prototype and decision-support system. AI-generated assessments must be checked by responsible personnel. It is not a replacement for certified fire alarms, statutory emergency procedures, or professional emergency services. Do not use prototype-generated routes or instructions as the sole basis for a real evacuation.

## Setup

The project setup instructions are maintained separately to keep this overview short.

➡️ **[Read the Ubuntu/Linux Setup Guide](SETUP_UBUNTU.md)**

## License

This project is licensed under the terms specified in the [LICENSE](./LICENSE) file.
