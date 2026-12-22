<div align="center">
  <img src="LOgo.png" alt="AEGIS Mission Control Logo" width="200" style="border-radius: 20px; box-shadow: 0 4px 8px rgba(0,0,0,0.2); margin-bottom: 20px;" />

  # 🛡️ AEGIS Mission Control
  
  **AI-Powered Campus Emergency Incident Commander**

  <p align="center">
    <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" alt="FastAPI" /></a>
    <a href="https://flutter.dev/"><img src="https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white" alt="Flutter" /></a>
    <a href="https://nextjs.org/"><img src="https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" /></a>
    <a href="#"><img src="https://img.shields.io/badge/C++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++" /></a>
    <a href="#"><img src="https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" /></a>
    <a href="#"><img src="https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=Firebase&logoColor=white" alt="Firebase" /></a>
  </p>
</div>

<br/>

## 📖 Overview

**AEGIS Mission Control** is a comprehensive, AI-driven emergency response and campus monitoring ecosystem. It fuses real-time hardware sensor data with advanced AI reasoning (powered by Gemini & Qwen2.5) to detect, analyze, and instantly broadcast critical incidents across a campus or facility. 

When an emergency occurs, every second counts. AEGIS connects smart sensor nodes, computer vision feeds, a robust AI brain, a real-time web dashboard, and a mobile application to ensure security teams have absolute situational awareness.

> **Our Mission:** To reduce response times from minutes to seconds by utilizing AI to filter noise, detect genuine threats, and coordinate rapid response protocols.

### 🎯 What Problems Does AEGIS Solve?
Traditional security and monitoring systems often suffer from:
- **Siloed Information:** Data from fire alarms, CCTV, and motion sensors are rarely integrated.
- **High False Alarm Rates:** Non-intelligent sensors cannot distinguish between a minor anomaly and a critical threat.
- **Delayed Response:** First responders lack real-time, context-rich data about the incident before arriving on the scene.

**AEGIS** solves these by acting as a central nervous system. It ingests data from various modalities, uses AI to cross-reference and validate threats (e.g., correlating a temperature spike with visual smoke detection), and instantly pushes actionable intelligence to operators.

### ⚙️ How It Works
1. **Sensory Ingestion:** Edge hardware nodes (ESP32) gather environmental data (Temperature, Gas, Flame, Motion, Distance), while computer vision modules monitor visual feeds using YOLOv8.
2. **AI Reasoning:** The data streams are sent to the FastAPI backend where advanced AI models (Gemini/Qwen) analyze the context. The AI evaluates the severity, filters out noise, and generates a structured incident report.
3. **Instant Dissemination:** Validated threats are broadcasted via sub-second WebSockets to the Mission Control Web Dashboard (Next.js) for central command, and the AegisGuardian Mobile App (Flutter) for boots-on-the-ground responders.

### 🏢 Target Environments
- **University & College Campuses:** Ensuring student safety across large, distributed areas.
- **Industrial Facilities & Warehouses:** Monitoring hazardous conditions and enforcing safety perimeters.
- **Corporate Campuses & Smart Buildings:** Providing integrated security and emergency management.
- **Event Venues:** Real-time crowd monitoring and rapid incident response.

---

## ✨ Key Features

- 🔌 **Real-Time Sensor Fusion:** Gathers multi-modal data from custom ESP32 hardware nodes (Temperature, Gas, Flame, Motion, Distance).
- 🧠 **AI Brain (Backend):** Analyzes fused data streams in real-time. Employs Google Gemini (with fallback models) to identify threats, assess severity, and minimize false positives.
- ⚡ **Instant Alerts:** Dispatches sub-second WebSocket broadcasts directly to web and mobile clients.
- 👁️ **Computer Vision:** Integrates YOLOv8 object detection for visual threat confirmation and perimeter tracking.
- 💻 **Mission Control Web:** A Next.js operational dashboard for centralized monitoring and command.
- 📱 **AegisGuardian App:** A Flutter mobile application designed for on-the-go security personnel and first responders.

---

## 🧩 System Architecture

```mermaid
graph TD
    subgraph Edge Layer
        HN[ESP32 Hardware Nodes] -->|Sensor Data| FB[(Firebase RTDB)]
        CV[AEGIS Vision YOLOv8] -->|Vision Stream| API
    end
    
    subgraph Core Cloud
        FB --> API(AEGIS FastAPI Backend)
        API <-->|Threat Analysis| AI[Gemini / Qwen AI]
        API --> DB[(MongoDB Storage)]
    end
    
    subgraph Client Layer
        API -->|WebSocket Alerts| WEB[Next.js Dashboard]
        API -->|WebSocket Alerts| APP[AegisGuardian App]
    end
```

---

## 📁 Repository Structure

| Component | Directory | Description |
| :--- | :--- | :--- |
| **Edge Hardware** | `/Hardware` | C++ source code for ESP32-based sensor nodes (`SynapseOS_Node`). |
| **AI Backend** | `/aegis_backend` | Python FastAPI brain. Connects Firebase, MongoDB, and LLMs. |
| **Computer Vision** | `/aegis_vision` | Python tracking system utilizing YOLOv8 for spatial awareness. |
| **Mobile App** | `/aegisguardian` | Flutter application for field operatives. |
| **Web Dashboard** | `/website` | Next.js central command center application. |

---

## 🚀 Setup & Installation Guide

AEGIS is built as a microservices-inspired ecosystem. To run the full suite locally, you will need to set up each component.

### 1. Hardware Nodes (`/Hardware`)
Collects environmental and occupancy data using ESP32 microcontrollers.
* **Prerequisites:** PlatformIO or Arduino IDE, ESP32 board support packages.
* **Setup:**
  1. Navigate to `Hardware/`.
  2. Create a `.env` file with your WiFi and Firebase credentials (reference `#include ".env"` in `config.h`).
  3. Set the target node definition (e.g., `#define BUILD_NODE_A1`) in `config.h`.
  4. Compile and flash to your ESP32 board.

### 2. AI Brain Backend (`/aegis_backend`)


## 🐍 Python Environment Setup

AEGIS uses Python for its AI backend and computer vision services.

To prevent dependency conflicts between projects and ensure reproducible installations, **every Python component must use its own virtual environment**.

### Recommended Python Version

| Requirement | Version |
|---|---|
| Python | 3.12.x (recommended for the backend dependencies) |
| Package manager | pip |
| Virtual environment | Python `venv` |
| Environment directory | `.venv` |

**Important compatibility note:**

The backend currently pins Pydantic 2.7.4, which depends on Pydantic Core 2.18.4. Its older native build dependencies can fail with Python 3.13 or 3.14.

For this version of the backend, use Python 3.12.x to avoid compatibility issues.

### General Rules

- Install Python itself on your operating system, not inside a virtual environment.
- Create a separate `.venv` inside each Python project.
- Install project dependencies only after activating that project's virtual environment.
- Never upload `.venv`, `venv`, or API credentials to GitHub.
- Activate the environment again whenever you open a new terminal.

---

## 2. AI Brain Backend (`/aegis_backend`)

The core AEGIS reasoning engine built using FastAPI. It processes sensor data, communicates with AI models, manages incidents and broadcasts emergency alerts.

### Prerequisites

- Python 3.12.x
- pip
- MongoDB instance or MongoDB Atlas
- Firebase Realtime Database credentials
- Gemini API key

### A. Ubuntu / Linux Installation

**Step 1: Install Python 3.12**

Check whether Python 3.12 is installed:

```bash
python3.12 --version
```

If it is unavailable, install `uv` outside any virtual environment:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Reopen the terminal and install Python 3.12:

```bash
uv python install 3.12
```

**Step 2: Navigate to the backend directory**

```bash
cd aegis_backend
```

**Step 3: Create a virtual environment**

```bash
python3.12 -m venv .venv
```

If you installed Python using `uv` and do not have a system-level `python3.12` command, use:

```bash
uv venv --python 3.12 .venv
```

**Step 4: Activate the environment**

```bash
source .venv/bin/activate
```

Your terminal should now display `(.venv)`.

**Step 5: Upgrade pip and install dependencies**

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Alternatively, when using `uv`:

```bash
uv pip install -r requirements.txt
```

**Step 6: Verify the installation**

```bash
python --version
```

Expected: Python 3.12.x.

```bash
python -c "import fastapi, pydantic, motor; print('AEGIS dependencies installed successfully!')"
```

### B. macOS Installation

**Step 1: Install Python 3.12**

Using Homebrew:

```bash
brew install python@3.12
```

Verify:

```bash
python3.12 --version
```

**Step 2: Navigate to the backend directory**

```bash
cd aegis_backend
```

**Step 3: Create a virtual environment**

```bash
python3.12 -m venv .venv
```

**Step 4: Activate the environment**

```bash
source .venv/bin/activate
```

**Step 5: Install dependencies**

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**Step 6: Verify**

```bash
python --version
```

```bash
python -c "import fastapi, pydantic, motor; print('AEGIS dependencies installed successfully!')"
```

### C. Windows Installation

These instructions work with Windows PowerShell.

**Step 1: Install Python 3.12**

Download Python 3.12 from:

https://www.python.org/downloads/

During installation:

- Enable the Python Launcher.
- Enable Add Python to PATH.
- Complete the installation.

Verify:

```powershell
py -3.12 --version
```

**Step 2: Navigate to the backend directory**

```powershell
cd aegis_backend
```

**Step 3: Create a virtual environment**

```powershell
py -3.12 -m venv .venv
```

**Step 4: Activate the environment**

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation scripts, temporarily allow them in the current terminal session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate again:

```powershell
.\.venv\Scripts\Activate.ps1
```

Alternatively, using Windows Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

**Step 5: Install dependencies**

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**Step 6: Verify**

```powershell
python --version
```

```powershell
python -c "import fastapi, pydantic, motor; print('AEGIS dependencies installed successfully!')"
```

---

### 3. Configure Environment Variables

After installing dependencies, configure the backend credentials.

From the `aegis_backend` directory:

```bash
cp config.py.example config.py
```

On Windows PowerShell:

```powershell
Copy-Item config.py.example config.py
```

Configure the required values:

- MongoDB connection URI.
- Gemini API key.
- Firebase project credentials.
- Other required application settings.

**Security warning:** Never commit `config.py`, `.env`, private keys, or Firebase service account credentials to GitHub.

### 4. Start the Backend

Make sure the virtual environment is active.

Run:

```bash
python -m uvicorn main:app --reload
```

The backend should become available at:

```text
http://127.0.0.1:8000
```

FastAPI interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 5. Working With the Project Later

Whenever you reopen the project or start a new terminal, activate the existing environment again.

**Ubuntu / macOS:**

```bash
cd aegis_backend
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
cd aegis_backend
.\.venv\Scripts\Activate.ps1
```

After activation, start the backend:

```bash
python -m uvicorn main:app --reload
```

When finished working, deactivate the environment:

```bash
deactivate
```

### 6. Recreating the Environment

If the virtual environment becomes corrupted, you can safely delete and recreate it. Your source code and configuration files will remain untouched.

**Ubuntu / macOS:**

```bash
deactivate
rm -rf .venv
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

**Windows PowerShell:**

```powershell
deactivate
Remove-Item -Recurse -Force .venv
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

For a fresh environment, always reinstall packages from `requirements.txt`.

---

**Note:** If installation fails, check the Python version first, make sure the correct virtual environment is active, and inspect the dependency error before changing package versions.



### 3. Computer Vision (`/aegis_vision`)
Tracks spatial events using YOLO.
* **Prerequisites:** Python 3.9+
* **Setup:**
  1. `cd aegis_vision`
  2. Install dependencies: `pip install -r requirements.txt`
  3. Copy configuration: `cp config.py.example config.py`
  4. Run the vision tracker: `python main.py`

### 4. Mission Control Dashboard (`/website`)
The Next.js operational dashboard for operators.
* **Prerequisites:** Node.js 18+, `pnpm` (or npm/yarn).
* **Setup:**
  1. `cd website`
  2. Install packages: `pnpm install`
  3. Configure `.env.local` with necessary API backend URLs.
  4. Run development server: `pnpm run dev`
  5. Open `http://localhost:3000` in your web browser.

### 5. Guardian Mobile App (`/aegisguardian`)
The Flutter mobile application for field operatives.
* **Prerequisites:** Flutter SDK, Android Studio and/or Xcode.
* **Setup:**
  1. `cd aegisguardian`
  2. Fetch packages: `flutter pub get`
  3. Configure your API endpoints (e.g., creating a `.env` file or updating constants).
  4. Run the app on an emulator or device: `flutter run`

---

## 📄 License
This project is licensed under the terms specified in the [LICENSE](./LICENSE) file.
