<div align="center">
  <img src="LOgo.png" alt="AEGIS Mission Control Logo" width="180" />

  # 🛡️ AEGIS Mission Control

  **AI-Assisted Campus Emergency Monitoring & Response**

  [![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
  [![Flask](https://img.shields.io/badge/Flask-222222?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
  [![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
  [![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
  [![ESP32](https://img.shields.io/badge/ESP32-C++-E7352C?style=for-the-badge)](https://www.espressif.com/)
  [![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
  [![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=firebase)](https://firebase.google.com/)

</div>

## What is AEGIS?

**AEGIS Mission Control** is a campus safety prototype that combines ESP32 sensor readings, camera-based occupancy estimates and AI-assisted incident summaries. Security teams can review conditions by building in the Next.js dashboard and the Flutter Guardian app.

[Ubuntu/Linux setup](./SETUP.md) · [Flask backend setup](./SETUP.md#2-flask-backend) · [Daily startup](./SETUP.md#9-daily-startup)

## Why it is needed

A gas alarm tells an operator that a sensor has triggered. To respond, the operator also needs to know which room is affected, what nearby sensors report and how many people may be inside. AEGIS brings those details together so operators can assess an incident without switching between separate systems.

## What it does

- ESP32 nodes send readings such as temperature, gas, flame and motion to Firebase Realtime Database.
- AEGIS Vision estimates occupancy from camera input or generates simulated counts for testing.
- FastAPI combines readings, records incidents in MongoDB and can use Gemini or a local model to draft advisories for human review. It also exposes a WebSocket alert stream.
- Flask reads the stored data and serves campus summaries, sensor readings, reports and chat to the web and mobile clients.

## What is novel about the approach?

AEGIS links sensor evidence and occupancy estimates to the same building and incident. For example, an operator can review a temperature spike alongside a flame reading and a headcount, then share the resulting advisory across both interfaces. The prototype uses building-level counts without requiring individual location tracking.

## System architecture

```mermaid
flowchart TD
    ESP["ESP32 sensor nodes"] --> FB[("Firebase RTDB")]
    FB -->|Sensor readings| FAST["FastAPI · port 8000"]
    VISION["AEGIS Vision"] -->|Occupancy counts| FAST
    FAST <-->|Incident analysis| AI["Gemini or Ollama"]
    FAST -->|Readings and incidents| DB[("MongoDB · aegis_db")]
    DB -->|Stored campus data| FLASK["Flask · port 5000"]
    FLASK <-->|Chat| CHAT["Gemini or Groq"]
    FLASK -->|HTTP API| WEB["Next.js dashboard"]
    FLASK -->|HTTP API| APP["Flutter Guardian"]
```

**Both backends are needed for the full live system.** FastAPI processes incoming data. Flask serves the API used by the current clients. The services share data through MongoDB, so you can test Flask against stored records with FastAPI stopped.

## Repository layout

| Component | Directory | Purpose |
|---|---|---|
| ESP32 hardware | `Hardware/` | Sensor-node firmware |
| AI backend | [`aegis_backend/`](./SETUP.md#3-fastapi-backend) | FastAPI, sensor fusion, incident analysis and WebSockets |
| Client API | [`backend/`](./SETUP.md#2-flask-backend) | Flask endpoints for the dashboard and Guardian app |
| Computer vision | `aegis_vision/` | Camera tracking and simulated occupancy |
| Web dashboard | `website/` | Next.js operator interface |
| Mobile app | `aegisguardian/` | Flutter campus alerts and advisories |

## Current scope and safety note

The default Vision entry point uses OpenCV for real cameras. The separate YOLOv8 Nano test selects people (COCO class 0). It does not detect fire or smoke.

AEGIS is a prototype. Responsible personnel must review AI-generated assessments. Continue to follow certified alarms, approved emergency procedures and instructions from professional responders.

## Setup

Follow the [Ubuntu/Linux setup guide](./SETUP.md) to configure the three Python environments and connect the clients. **Use a disposable MongoDB deployment for development.** The current FastAPI startup code clears incident history, sensor readings and occupancy data.

## License

This project is licensed under the terms specified in the [LICENSE](./LICENSE) file.
