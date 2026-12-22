<div align="center">
  <img src="LOgo.png" alt="AEGIS Mission Control Logo" width="200" />

  # 🛡️ AEGIS Mission Control

  **AI-Powered Campus Emergency Incident Commander**

  <p>
    <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" alt="FastAPI" /></a>
    <a href="https://flutter.dev/"><img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=Flutter&logoColor=white" alt="Flutter" /></a>
    <a href="https://nextjs.org/"><img src="https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" /></a>
    <a href="https://www.arduino.cc/"><img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++" /></a>
    <a href="https://www.mongodb.com/"><img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" /></a>
    <a href="https://firebase.google.com/"><img src="https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=Firebase&logoColor=white" alt="Firebase" /></a>
    <a href="https://www.ultralytics.com/"><img src="https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge" alt="YOLOv8" /></a>
  </p>
</div>

---

## 📖 Overview

**AEGIS Mission Control** is an AI-assisted campus emergency monitoring, incident coordination, and public-advisory ecosystem. It connects ESP32-based sensor nodes, computer-vision processing, an AI-enabled FastAPI backend, a web-based command dashboard, and a Flutter mobile application.

AEGIS is designed to help campus security and response teams understand an incident sooner and communicate useful, location-specific guidance to people who may be affected. Instead of presenting isolated sensor readings, the platform brings evidence from different sources into a shared incident view.

> **Our mission:** Help campuses move from isolated alarms and fragmented information toward coordinated, context-aware emergency response.

AEGIS is a prototype and decision-support platform. It is not a replacement for certified fire alarms, statutory emergency procedures, trained responders, or approved life-safety systems.

## 🚨 The Problem: Why AEGIS Is Needed

Universities, industrial facilities, and large buildings may use separate systems for fire alarms, CCTV, access monitoring, occupancy estimation, and security communication. When these systems operate independently, responders may need to gather information from several places before they can understand the full situation.

AEGIS is designed to address four connected problems:

- **Siloed information:** Environmental sensors, camera feeds, and incident reports may not share one operational view.
- **Insufficient context:** A single sensor threshold can indicate an anomaly, but may not explain what is happening, where it is happening, or whether other evidence supports it.
- **Delayed situational awareness:** Security teams may not immediately know the affected building, floor, nearby occupancy, or latest incident developments.
- **Fragmented communication:** Operators and building occupants need clear, consistent updates instead of raw sensor values or disconnected notifications.

AEGIS brings these information sources together so an operator can review the incident context and distribute a common advisory through the web dashboard and mobile application.

## 🎯 What AEGIS Does

AEGIS follows an end-to-end workflow:

1. **Collects physical-world data:** ESP32 nodes gather configured environmental and movement readings such as temperature, gas, flame, motion, and distance.
2. **Processes visual information:** AEGIS Vision uses YOLO-based computer vision and OpenCV to detect and track people, support occupancy estimation, and identify line-crossing events from configured camera feeds.
3. **Correlates incident evidence:** The backend receives incoming events and combines relevant information by building, floor, and source. Sensor thresholds and event rules provide fast initial checks; configured AI models can then analyse the structured context.
4. **Creates incident intelligence:** The AI reasoning layer is intended to classify the likely incident, describe the available evidence, assign a severity level, and prepare structured operator guidance.
5. **Shares updates:** The FastAPI backend distributes incident and occupancy updates to the Next.js Mission Control dashboard and the AEGIS Guardian Flutter application, including through WebSocket connections where configured.
6. **Maintains an incident record:** Relevant events and incident information can be stored for review, timeline reconstruction, and post-incident reporting.

## ✨ Key Features

- 🔌 **Multi-source sensor ingestion:** Receives environmental and movement data from ESP32-based nodes.
- 🧩 **Context-aware event correlation:** Combines signals from different sources rather than treating every sensor reading as an independent incident.
- 🧠 **AI-assisted incident analysis:** Uses configured Gemini and Qwen2.5 model integrations to interpret structured incident context and generate human-readable explanations and advisories.
- 👁️ **Computer-vision occupancy tracking:** Uses YOLOv8 and OpenCV for person detection, tracking, and virtual-line crossing analysis.
- ⚡ **Real-time incident communication:** Shares updates with connected web and mobile clients through backend APIs and WebSockets.
- 💻 **Mission Control dashboard:** Gives security operators a unified view of buildings, nodes, occupancy events, and active incidents.
- 📱 **AEGIS Guardian mobile app:** Presents campus-wide incident information and general safety instructions to users. The core advisory experience does not require individual indoor-position tracking.
- 🗂️ **Incident history and reporting:** Organises event information so operators can review what was detected and how the incident progressed.

## 🧠 What Makes AEGIS Different? — Our Novelty

AEGIS does not claim that ESP32 sensors, YOLO, cloud dashboards, or AI-based emergency monitoring are individually new. Its intended novelty is in **how these capabilities are connected into one incident-coordination workflow**.

### 1. From isolated readings to shared incident context

A temperature increase, gas reading, movement event, or camera detection is useful evidence, but one signal alone may be ambiguous. AEGIS is designed to associate incoming evidence with a specific building and floor, then assess related signals together before presenting an incident to operators.

### 2. Combining environmental sensing with visual occupancy context

The system combines sensor-node events with computer-vision outputs. This allows the operator to view a hazard indication alongside relevant occupancy or movement information, rather than relying on environmental readings alone.

### 3. One incident view for operators and occupants

The web dashboard is intended for security and response teams that need operational detail. The Flutter app focuses on clear campus-wide incident advisories and instructions. Both clients receive information from the same backend incident record, helping maintain consistent communication.

### 4. AI as an incident reasoning assistant, not just a chatbot

The AI layer is designed to work on structured evidence from the system. Its role is to explain why an incident may be occurring, summarise the evidence, identify uncertainty, and draft actionable guidance for human review—not simply provide a general chat interface.

### 5. A scalable, distributed architecture

The prototype can demonstrate multiple buildings, floors, sensor nodes, and cameras while keeping the reasoning and coordination services centralised. This provides a path to expanding from a small campus demonstration to larger facilities without changing the core event model.

**In short:** AEGIS's differentiator is the integration of distributed sensing, visual occupancy context, AI-assisted incident reasoning, and multi-client emergency communication into a single operational workflow.

## ⚙️ Example: How AEGIS Works During an Incident

Imagine a campus with two buildings, each containing two floors.

1. A sensor node on the first floor of Building A reports an abnormal environmental reading.
2. The backend receives the event with its node, building, and floor identifiers.
3. A nearby camera's Vision service supplies available person-detection or occupancy information for that area.
4. The backend correlates the incoming evidence and invokes the configured AI reasoning service when the event meets the analysis conditions.
5. Mission Control displays the incident location, severity assessment, available evidence, and recommended response for the operator to review.
6. The Guardian app receives a campus-wide advisory, for example: **“An incident has been reported on Floor 1 of Building A. If you are in this building, follow the posted evacuation procedure and use the designated safe exit. Avoid the affected area.”**
7. New events update the incident timeline so operators can monitor how the situation develops.

Actual evacuation routes and instructions must be configured against the building's approved emergency plan and verified by responsible safety personnel. The prototype must not independently declare an exit safe based only on an AI response.

## 🧩 System Architecture

```mermaid
graph TD
    subgraph Edge[Edge Layer]
        HW[ESP32 Sensor Nodes]
        CAM[Camera Feeds]
        VISION[AEGIS Vision: YOLOv8 + OpenCV]
        HW -->|Environmental and movement events| INGEST[Data Ingestion]
        CAM --> VISION
        VISION -->|Person tracking and occupancy events| INGEST
    end

    subgraph Core[Core Services]
        INGEST --> API[AEGIS FastAPI Backend]
        API --> FUSION[Event Correlation and Rule Checks]
        FUSION --> AI[Gemini / Qwen2.5 Reasoning Layer]
        AI --> INCIDENT[Structured Incident and Advisory]
        INCIDENT --> DB[(MongoDB)]
        FB[(Firebase Realtime Database)] <--> API
    end

    subgraph Clients[Client Layer]
        INCIDENT -->|REST / WebSocket updates| WEB[Next.js Mission Control]
        INCIDENT -->|REST / WebSocket updates| APP[AEGIS Guardian Flutter App]
    end
```

## 🛠️ Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Edge hardware | ESP32, C++ | Environmental and movement sensing |
| Computer vision | Python, YOLOv8, OpenCV | Person detection, tracking, and occupancy-related events |
| Backend | Python, FastAPI, Uvicorn | Data ingestion, event coordination, AI orchestration, and client APIs |
| AI reasoning | Google Gemini, Qwen2.5 | Incident explanation, summarisation, and advisory generation |
| Database | MongoDB / MongoDB Atlas | Incident and event storage |
| Realtime data | Firebase Realtime Database | Device-to-service data exchange where configured |
| Web application | Next.js | Security operations and Mission Control dashboard |
| Mobile application | Flutter, Dart | Campus-wide emergency advisories and safety information |

## 📁 Repository Structure

```text
AEGIS Mission Control/
├── Hardware/             # ESP32 firmware and sensor-node code
├── aegis_backend/         # FastAPI backend and AI reasoning services
├── aegis_vision/          # YOLOv8 and OpenCV vision-processing service
├── aegisguardian/         # Flutter mobile application
├── website/               # Next.js Mission Control dashboard
├── LOgo.png               # Project logo
└── README.md
```

---

# 🚀 Setup & Installation — Ubuntu / Linux

The instructions below are for Ubuntu/Linux. Each Python service uses its own virtual environment so backend and computer-vision dependencies do not conflict.

## 1. System Prerequisites

Install the basic tools:

```bash
sudo apt update
sudo apt install -y git curl build-essential pkg-config
```

Install `uv` as a user-level Python environment and package manager:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close and reopen the terminal, then verify:

```bash
uv --version
```

Install Python 3.12 through `uv`:

```bash
uv python install 3.12
```

> Python itself and `uv` are installed outside project virtual environments. Python packages for each service are installed inside that service's `.venv`.

## 2. AI Backend — `aegis_backend`

### Create and activate the environment

```bash
cd aegis_backend
uv venv --python 3.12 .venv
source .venv/bin/activate
```

### Install dependencies

```bash
uv pip install -r requirements.txt
```

### Configure credentials

If `config.py` does not already exist, create it from the example:

```bash
cp config.py.example config.py
```

Fill in the values required by the configuration, including:

- MongoDB connection URI.
- Gemini API key and any configured model-provider settings.
- Firebase Realtime Database URL and credentials.
- The shared Vision service secret, if required by the backend.

For Firebase service-account authentication, store the JSON key securely outside source control and configure the credential path as documented by Firebase. Do not commit service-account JSON files or API keys.

### Start the backend

With `.venv` active:

```bash
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

- API base: `http://127.0.0.1:8000`
- Interactive API documentation: `http://127.0.0.1:8000/docs`

When finished:

```bash
deactivate
```

## 3. Computer Vision — `aegis_vision`

AEGIS Vision uses a separate Python 3.12 environment. The GPU instructions below target a Linux machine with a compatible NVIDIA driver and CUDA-enabled PyTorch wheels. The project setup described here targets an NVIDIA RTX 5060 with the CUDA 13.2 PyTorch wheel index.

### Create and activate the environment

```bash
cd ../aegis_vision
uv venv --python 3.12 .venv
source .venv/bin/activate
```

### Check the NVIDIA driver

```bash
nvidia-smi
```

Confirm that the NVIDIA GPU and driver are visible before installing CUDA-enabled PyTorch.

### Install GPU-enabled PyTorch

Install the CUDA 13.2 PyTorch and TorchVision builds first:

```bash
uv pip install --index-url https://download.pytorch.org/whl/cu132 --extra-index-url https://pypi.org/simple torch==2.16.0 torchvision==0.29.2
```

### Install the remaining Vision dependencies

The `aegis_vision/requirements.txt` file should contain the application's non-PyTorch dependencies, for example:

```text
ultralytics==8.4.253
opencv-python==4.10.0.84
httpx==0.27.0
numpy==1.26.4
```

Install them:

```bash
uv pip install -r requirements.txt
```

Keep the PyTorch CUDA installation separate so contributors without an NVIDIA GPU can install an appropriate CPU build instead.

### Verify GPU availability

```bash
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA runtime:', torch.version.cuda); print('CUDA available:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'Not available')"
```

For the CUDA setup, `torch.cuda.is_available()` should return `True` and the GPU name should identify the NVIDIA card.

### Verify YOLO and test a webcam

Load the local model checkpoint:

```bash
python -c "from ultralytics import YOLO; YOLO('yolov8n.pt'); print('YOLO model loaded successfully')"
```

Run a webcam detection test on GPU 0:

```bash
yolo predict model=yolov8n.pt source=0 device=0 show=True conf=0.4
```

Press `Ctrl+C` to stop the prediction process.

### Configure and run the AEGIS Vision service

If `config.py` does not already exist:

```bash
cp config.py.example config.py
```

Review the camera list, camera source, building mapping, virtual line coordinates, backend URL, and shared service secret. Ensure the secret matches the value configured in the backend. Keep private credentials out of Git.

Start the service:

```bash
python main.py
```

When finished:

```bash
deactivate
```

### Vision outputs and generated files

Ultralytics creates prediction output folders such as `runs/detect/predict/`, `predict2/`, and later numbered folders. These contain generated inference results and are not application source code. They can be deleted when the results are no longer needed.

A file such as `0.avi` may be a recorded camera stream or an output produced by a video writer. Check its purpose before deleting it. To identify its file type:

```bash
file 0.avi
```

To locate code that references the file or creates video output:

```bash
grep -RInE '0\.avi|VideoWriter' . --exclude-dir=.venv --exclude='*.pt'
```

Keep a video only if it is intentionally used as a test input or sample asset. Otherwise, treat it as a generated local output and exclude it from Git.

## 4. ESP32 Hardware — `Hardware`

### Prerequisites

- ESP32 development board and the required sensors.
- Arduino IDE or PlatformIO installed on Ubuntu/Linux.
- USB data cable and the relevant ESP32 board support package.

### Setup

1. Open the `Hardware/` directory in Arduino IDE or the configured PlatformIO environment.
2. Review the hardware configuration and select the intended node definition, for example `BUILD_NODE_A1`.
3. Configure Wi-Fi and Firebase settings using the local configuration mechanism expected by the firmware.
4. Select the correct ESP32 board and serial port.
5. Compile and flash the firmware.
6. Confirm that the node can reach the configured network and publish its readings.

Do not commit Wi-Fi passwords, Firebase credentials, private keys, or other secrets.

## 5. Mission Control Web Dashboard — `website`

### Prerequisites

- Node.js version required by the project's `package.json`.
- pnpm, or the package manager corresponding to the lockfile.

### Setup

```bash
cd ../website
pnpm install
```

Configure `.env.local` with the backend API URL and any other settings expected by the website. Then start the development server:

```bash
pnpm run dev
```

Open `http://localhost:3000` in your browser.

## 6. AEGIS Guardian Mobile App — `aegisguardian`

### Prerequisites

- Flutter SDK installed on Ubuntu/Linux.
- Android Studio and Android SDK for Android development, or a connected Android device with USB debugging enabled.

Check the Flutter installation:

```bash
flutter doctor
```

### Setup

```bash
cd ../aegisguardian
flutter pub get
```

Configure the backend base URL using the app's API configuration. When testing on a physical phone, use the development machine's reachable LAN IP address instead of `localhost`.

Run the application:

```bash
flutter run
```

---

## ▶️ Recommended Local Startup Order

For an end-to-end local demonstration, start the components in this order:

1. **MongoDB and Firebase configuration:** Ensure the required database and realtime services are available.
2. **FastAPI backend:** Start `aegis_backend` and verify its health/API endpoint.
3. **AEGIS Vision:** Start `aegis_vision` after confirming the configured camera and backend URL.
4. **ESP32 nodes:** Power on the hardware and verify that telemetry reaches the backend/Firebase path configured for the project.
5. **Web dashboard:** Start `website` and confirm that it connects to the backend.
6. **Mobile app:** Run `aegisguardian` and confirm that it can reach the backend from the emulator or device.

Each Python service must be started in its own terminal with its own `.venv` activated.

## 🔐 Security, Safety, and Project Limitations

- Never commit `.env` files, `config.py`, Firebase service-account keys, API keys, or Wi-Fi credentials.
- Do not commit `.venv/`, generated YOLO prediction folders, temporary recordings, or large local model outputs unless they are deliberately included as project assets.
- The default `yolov8n.pt` COCO model is configured for object classes such as people. It does **not**, by itself, provide fire or smoke detection. A dedicated model or another validated detection method is required for those capabilities.
- AI-generated incident classifications and instructions are decision support for human operators. They must be reviewed and validated against approved building emergency plans.
- Do not use the prototype as the sole means of detecting emergencies, determining that an exit is safe, or directing a real evacuation.

## 📚 Technical References

- [PyTorch installation guide](https://docs.pytorch.org/get-started/locally/)
- [PyTorch previous-version installation commands](https://pytorch.org/get-started/previous-versions/)
- [Ultralytics prediction documentation](https://docs.ultralytics.com/modes/predict/)
- [Firebase Admin SDK setup](https://firebase.google.com/docs/admin/setup)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [Flutter documentation](https://docs.flutter.dev/)

## 📄 License

This project is licensed under the terms specified in the [LICENSE](./LICENSE) file.
