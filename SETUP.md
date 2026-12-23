# AEGIS Mission Control — Ubuntu/Linux setup

Use this guide for local development on Ubuntu with Bash. Start with [prerequisites](#1-prerequisites), then choose the service you need. If the environments are already installed and configured, go to [daily startup](#9-daily-startup).

| Service | Directory | Local address | What it does |
|---|---|---|---|
| [Flask backend](#2-flask-backend) | `backend/` | [Port 5000](http://127.0.0.1:5000/) | Serves the Next.js and Flutter clients |
| [FastAPI backend](#3-fastapi-backend) | `aegis_backend/` | [Port 8000](http://127.0.0.1:8000/health) | Polls Firebase, accepts occupancy counts and stores incidents |
| [Vision](#4-computer-vision) | `aegis_vision/` | Sends counts to port 8000 | Runs camera or simulated tracking |
| [ESP32 nodes](#5-hardware-nodes) | `Hardware/` | Firebase RTDB | Send sensor readings |
| [Dashboard](#6-web-dashboard) | `website/` | [Port 3000](http://localhost:3000) | Displays campus data |
| [Guardian](#7-guardian-mobile-app) | `aegisguardian/` | Connects to port 5000 | Displays building information on mobile |

**To test Flask alone**, complete sections 1 and 2. For live data, both backends must use the same MongoDB deployment. Flask reads records that FastAPI writes to `aegis_db`.

> **Before starting FastAPI** — Use an isolated, disposable MongoDB deployment. On each startup, including automatic reloads, `aegis_backend/main.py` deletes all documents in five collections and seeds buildings as `SAFE` with zero occupants. [Review the affected collections](#3-fastapi-backend) before continuing. Flask can be tested without starting FastAPI.

## 1. Prerequisites

### Start in the repository root

Open a normal terminal. If a Python environment is active, run `deactivate` first. Start each new terminal in the directory containing both `backend/` and `aegis_backend/`. Replace this example path with your own checkout path, keeping quotes around paths with spaces.

```bash
cd "/mnt/Dump/AEGIS mission control"
pwd
ls -d backend aegis_backend aegis_vision
```

### Install Python tools once, outside any virtual environment

You need Git, curl and `uv`. If `uv --version` already works, skip the installer. Otherwise, install `uv` for your user and reopen the terminal.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

```bash
uv --version
uv python install 3.12
```

[uv manages Python 3.12](https://docs.astral.sh/uv/guides/install-python/) alongside Ubuntu's system Python. The FastAPI dependencies pin Pydantic 2.7.4 and Pydantic Core 2.18.4, whose native build can fail with Python 3.14.

### Keep the environments separate

Use one terminal and one `.venv` per Python service. Flask and FastAPI pin different PyMongo versions. Each service below creates its environment only if it is missing.

- **Normal terminal** — Install tools, navigate to the service directory and create its environment.
- **Activated service terminal** — Install that service's requirements, run checks and start the service. Check `which python` to see which folder is active.
- **Separate normal terminals** — Run Node.js, Flutter and hardware tools. Install these only for the components you use.

Keep `.env`, `.env.local`, `config.py`, credentials and virtual environments out of Git. See [generated files and local settings](#8-generated-files-and-local-settings).

## 2. Flask backend

The website and Guardian app call `backend/app.py` on **port 5000**. You need access to a development MongoDB deployment. Gemini and Groq keys are needed only for their respective chat providers.

### Step 1. Create and activate the Flask environment

From the repository root in a normal terminal, run the following commands. If you are already inside `backend/`, skip the first line.

```bash
cd backend
if [ ! -x .venv/bin/python ]; then
  uv venv --python 3.12 .venv
fi
source .venv/bin/activate
which python
python --version
```

The path should end in `/backend/.venv/bin/python` and the version should be `Python 3.12.x`. The prompt alone can be misleading because all three environments display `(.venv)`.

### Step 2. Install and check the Flask dependencies

Stay in `backend/` with its environment active. Run the install command on first setup and whenever `backend/requirements.txt` changes.

```bash
uv pip install --link-mode=copy -r requirements.txt
uv pip check
python -c 'import flask, flask_cors, pymongo, dotenv, google.generativeai, groq; print("All Flask dependencies imported")'
```

The final line should print `All Flask dependencies imported`. The older `google.generativeai` package may also print a `FutureWarning`. A successful import verifies the packages only. It does not test the database connection or a live chat request.

### Step 3. Configure `backend/.env`

Keep your existing `.env` if you already have one. The first command creates an empty file with private permissions only when it is missing. Open it in your editor.

```bash
if [ ! -e .env ]; then
  (umask 077 && touch .env)
fi
nano .env
```

Use this example for a new file. Replace the MongoDB URI with your development connection string if you use Atlas or another server. The local example requires MongoDB running on this computer.

```dotenv
MONGODB_CONNECTION_STRING=mongodb://127.0.0.1:27017/
MONGODB_DB_NAME=medicaldata_db

# Optional chat settings
GEMINI_API_KEY_1=
GEMINI_API_KEY_2=
GROQ_API_KEY_1=
GROQ_MODEL=llama-3.3-70b-versatile

PORT=5000
FLASK_DEBUG=0
```

In nano, press `Ctrl+O`, then Enter to save, and `Ctrl+X` to exit. Keep real credentials in the local file.

| Setting | How Flask uses it |
|---|---|
| `MONGODB_CONNECTION_STRING` | Connects to the MongoDB deployment. Use the same deployment as FastAPI's `MONGO_URI` for live data. |
| `MONGODB_DB_NAME` | Selects the database for snapshot routes such as `/api/home`, `/api/live`, `/api/sos` and `/api/building`. The default is `medicaldata_db`. Flask creates indexes in this database during startup. |
| `GEMINI_API_KEY_1`, `GROQ_API_KEY_1` | Chat tries Gemini first, then Groq. Number each provider's keys starting at 1 without gaps. The application stops reading at the first blank or missing key. |

**Live data always comes from `aegis_db` in the current Flask code.** Changing `MONGODB_DB_NAME` only changes the snapshot database. The MongoDB user needs permission to read the live collections and create indexes in the configured snapshot database.

### Step 4. Start Flask

Keep this terminal open. This command serves local clients on the same computer with debug mode disabled. For a physical Android phone, use the [LAN instructions](#7-guardian-mobile-app) instead.

```bash
FLASK_DEBUG=0 python -m flask --app app:app run --host 127.0.0.1 --port 5000
```

Check the startup log for a successful MongoDB connection. If it reports a connection or index error, fix that before relying on the data routes.

### Step 5. Verify Flask and MongoDB separately

Open a **second normal terminal**. No virtual environment is required for these requests.

```bash
curl -sS http://127.0.0.1:5000/
curl -sS http://127.0.0.1:5000/api/aegis/nodes
```

1. The first request checks Flask. Expect `{"success":true,"service":"Backend service","status":"running"}`. This can succeed even when MongoDB is unavailable.
2. The second request reads the latest fused readings. Expect `"success":true` and a `data` array. An empty array is valid before readings arrive. If `success` is false, inspect the Flask terminal even if the HTTP status is 200.

The dashboard also uses `/api/campus` and `/api/nodes`. Guardian uses `/api/aegis/campus` and `/api/aegis/incidents`. Both clients send chat messages to `POST /api/chat`.

If the data requests succeed but chat fails, check the provider keys and model availability. The Flask application uses numbered keys. The older Gemini test scripts read a separate `GEMINI_API_KEYS` variable, so their results can differ from the running app.

## 3. FastAPI backend

FastAPI runs in `aegis_backend/` on **port 8000**. It processes Firebase sensor data, receives Vision counts, stores incidents and broadcasts alerts at `/ws/alerts`.

> **Data loss warning** — At startup, `aegis_backend/main.py` runs `delete_many({})` on `campus_status`, `incidents`, `occupancy_readings`, `sensor_readings` and `fused_readings`. It then resets configured buildings to `SAFE` with zero occupants. Use a disposable test deployment. Avoid automatic reloads. A manual restart also clears these records.

### Create the environment and install dependencies

Open a new normal terminal at the repository root. Leave Flask running if you are using it.

```bash
cd aegis_backend
if [ ! -x .venv/bin/python ]; then
  uv venv --python 3.12 .venv
fi
source .venv/bin/activate
which python
python --version
uv pip install --link-mode=copy -r requirements.txt
uv pip check
```

Confirm Python 3.12 and a path ending in `/aegis_backend/.venv/bin/python`.

### Configure the AI service

Keep any existing local configuration. The copy command skips an existing file.

```bash
cp -n config.py.example config.py
nano config.py
```

- Set `MONGO_URI` to the disposable MongoDB deployment used by Flask. Keep `DB_NAME = "aegis_db"` for the current live routes.
- Set `FIREBASE_RTDB_URL` to your Firebase Realtime Database JSON endpoint. Check that `NODE_BUILDING_MAP` matches the sensor IDs and buildings.
- Configure the Gemini keys and a model available to your account. If using the local fallback, check `OLLAMA_BASE_URL` and `OLLAMA_MODEL`.
- Set a private `VISION_PUSH_SECRET` and use the same value for `VISION_SECRET` in `aegis_vision/config.py`.

### Start and verify FastAPI

After confirming the database is disposable, run the server from the activated FastAPI terminal.

```bash
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

From another terminal, check the service and the current sensor snapshot.

```bash
curl -sS http://127.0.0.1:8000/health
curl -sS http://127.0.0.1:8000/api/v1/sensor/nodes
```

The health response should include `"status":"ok"`. Open [FastAPI docs](http://127.0.0.1:8000/docs) to inspect routes. The root URL serves an HTML dashboard. The web and Flutter API clients expect Flask's JSON response on port 5000.

## 4. Computer vision

The current `aegis_vision/main.py` selects the OpenCV worker for real cameras and a simulator for simulated cameras. The YOLO webcam test below runs separately.

### Create the Vision environment

Open another normal terminal at the repository root.

```bash
cd aegis_vision
if [ ! -x .venv/bin/python ]; then
  uv venv --python 3.12 .venv
fi
source .venv/bin/activate
which python
python --version
```

Confirm the path ends in `/aegis_vision/.venv/bin/python`. Use the following commands inside this environment.

### Install Vision dependencies

Choose **one** PyTorch option. The commands below keep the CUDA 13.2 and CPU version pair from this project's Linux setup. Follow the repository's requirements files if your checkout pins different versions.

**NVIDIA GPU, including RTX 50-series** — Check that `nvidia-smi` lists the GPU and that the driver supports the selected CUDA runtime. Use the project's CUDA requirements file when present.

```bash
nvidia-smi
if [ -f requirements-gpu-cu132.txt ]; then
  uv pip install --link-mode=copy -r requirements-gpu-cu132.txt
else
  uv pip install --link-mode=copy --index-url https://download.pytorch.org/whl/cu132 --extra-index-url https://pypi.org/simple torch==2.16.0 torchvision==0.29.2
fi
```

**CPU only** — Use this option if you want to run inference on the CPU.

```bash
uv pip install --link-mode=copy --index-url https://download.pytorch.org/whl/cpu torch==2.16.0 torchvision==0.29.2
```

**For both options**, install the remaining packages from the Vision requirements file and check the environment.

```bash
uv pip install --link-mode=copy -r requirements.txt
uv pip check
python - <<'PY'
import torch, torchvision, cv2, numpy, ultralytics
print("PyTorch", torch.__version__, "TorchVision", torchvision.__version__)
print("OpenCV", cv2.__version__, "NumPy", numpy.__version__, "Ultralytics", ultralytics.__version__)
print("CUDA runtime", torch.version.cuda, "Available", torch.cuda.is_available())
print("Device", torch.cuda.get_device_name(0) if torch.cuda.is_available() else "CPU")
PY
```

For GPU inference, expect `Available True` and your GPU name.

### Optional YOLO webcam test

Use a trusted `yolov8n.pt` checkpoint. This command shows a preview for person detection (COCO class 0) and disables video saving. For CPU inference, replace `device=0` with `device=cpu`.

```bash
yolo predict model=yolov8n.pt source=0 device=0 classes=0 show=True save=False conf=0.4
```

Stop the preview with `Ctrl+C` to release the webcam before starting the service. This test alone does not send occupancy counts to FastAPI.

### Configure and run Vision

```bash
cp -n config.py.example config.py
nano config.py
```

- Set `BACKEND_URL = "http://127.0.0.1:8000/api/v1/occupancy"` when running on the same computer.
- Match `VISION_SECRET` to FastAPI's `VISION_PUSH_SECRET`.
- In `CAMERAS`, check the building name, camera index and line coordinates. Set `simulated` to `True` for a test camera without hardware.

With FastAPI running, start Vision.

```bash
python main.py
```

Check the FastAPI terminal for occupancy updates. If the camera fails to open, check permissions and close other programs using it. On `Ctrl+C`, the current Vision service attempts to send zero headcounts for all configured cameras.

## 5. Hardware nodes

The hardware directory contains the ESP32 firmware.

1. Install PlatformIO or Arduino IDE and the ESP32 board support required by the firmware.
2. Open the hardware project in the relevant tool.
3. Review `config.h` and the supplied configuration example.
4. Add the local Wi-Fi and Firebase credentials using the project's expected configuration mechanism.
5. Select the intended node/build definition (for example, `BUILD_NODE_A1`) as required by the firmware.
6. Compile and flash the firmware to the ESP32.

Check the actual hardware pin mapping and sensor voltage requirements before connecting components. Do not connect 5 V signals directly to ESP32 GPIO pins unless the board and circuit are designed for them.

## 6. Web dashboard

Install Node.js and pnpm for your user. Use the Node.js version required by `website/package.json`. Open a normal terminal at the repository root.

```bash
cd website
pnpm install
nano .env.local
```

The API client in `website/lib/api.ts` defaults to `http://localhost:5000`. To set the local address explicitly, add or update this line in `website/.env.local`. Keep other settings intact.

```dotenv
NEXT_PUBLIC_API_BASE=http://127.0.0.1:5000
```

The client adds each route, so leave off the `/api` suffix. Start or restart Next.js after editing the file.

```bash
pnpm run dev
```

Open [Mission Control](http://localhost:3000). If data is missing, repeat the [Flask checks](#step-5-verify-flask-and-mongodb-separately).

## 7. Guardian mobile app

Install the Flutter SDK and Android tools for Linux. Open a normal terminal at the repository root.

```bash
cd aegisguardian
flutter doctor
flutter pub get
```

The app reads its Flask address from `lib/api_service.dart`. Flutter web on this computer uses `http://127.0.0.1:5000`. For a physical Android phone, follow these steps.

1. Connect the phone and Ubuntu computer to the same trusted Wi-Fi network. Run `hostname -I` on Ubuntu and select the computer's Wi-Fi IPv4 address.
2. In `aegisguardian/lib/api_service.dart`, replace the value of `_lanIp` with that address alone. For example, use `static const String _lanIp = '192.168.1.42';` if that is your computer's IP. The app adds the protocol and port.
3. In the activated **Flask terminal** inside `backend/`, stop the local Flask process with `Ctrl+C` and restart it using the command below. This exposes the development server on all network interfaces. Keep debug mode off and use only a trusted private network.

```bash
FLASK_DEBUG=0 python -m flask --app app:app run --host 0.0.0.0 --port 5000
```

On the phone, open `http://192.168.1.42:5000/` with your computer's actual address. Expect Flask's JSON response. Then return to the **Flutter terminal** inside `aegisguardian/` and run the app.

```bash
flutter run
```

When you finish phone testing, stop the LAN server and return to the loopback-only command in [section 2](#2-flask-backend).

## 8. Generated files and local settings

- `aegis_vision/runs/detect/predict/`, `predict2/` and similar directories hold prediction results. Remove them when you no longer need the output. Use `save=False` to avoid recording future webcam tests.
- Check any `0.avi` before removing it. If it is a test input or a recording you need, keep it. From the directory containing the video, use `file 0.avi` to inspect its type.
- Keep all three virtual environments, Python caches, logs, local credentials, Firebase service-account files and generated recordings out of version control.

Review the root `.gitignore` and add any missing patterns that apply to your checkout.

```gitignore
**/.venv/
**/venv/
**/__pycache__/
*.py[cod]
.env
.env.*
!.env.example
config.py
!config.py.example
**/runs/
*.avi
```

Only ignore `*.avi` if the repository does not intentionally store source/test videos. If a video is required for a reproducible test, place it in a clearly named test-assets directory and track it deliberately.

## 9. Daily startup

Once setup is complete, open one terminal per service at the repository root. Reuse the environments and local configuration files. Run only the components you need.

> **FastAPI clears the five collections listed in [section 3](#3-fastapi-backend) every time it starts.** Confirm it points to a disposable test deployment before starting it. For a dashboard check using existing records, skip FastAPI and Vision.

**Terminal 1 — FastAPI for live data**

```bash
cd aegis_backend
source .venv/bin/activate
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

**Terminal 2 — Flask for web and mobile**

```bash
cd backend
source .venv/bin/activate
FLASK_DEBUG=0 python -m flask --app app:app run --host 127.0.0.1 --port 5000
```

Use the [LAN command](#7-guardian-mobile-app) for a physical phone.

**Terminal 3 — Vision, after FastAPI is ready**

```bash
cd aegis_vision
source .venv/bin/activate
python main.py
```

**Terminal 4 — Next.js dashboard**

```bash
cd website
pnpm run dev
```

**Terminal 5 — Flutter Guardian**

```bash
cd aegisguardian
flutter run
```

Stop services with `Ctrl+C`. Stop Vision before FastAPI so its shutdown requests can reach the server. Run `deactivate` in each Python terminal when finished.

## Troubleshooting

| Symptom | What to check |
|---|---|
| `python` is missing or packages fail to import | Run `source .venv/bin/activate` in the right service folder, then `which python` and `uv pip check`. |
| You installed dependencies before activation | `uv` can discover a local `.venv`. Activate it and run the import check in [section 2](#2-flask-backend). Avoid uninstalling system packages based solely on a missing prompt. |
| PyO3 fails while building Pydantic Core | Check `python --version`. Use Python 3.12 for FastAPI. If an environment uses the wrong version, deactivate it, move it aside and repeat that service's setup. |
| `uv` warns about hardlinks | The cache and project may be on different filesystems. The install commands use `--link-mode=copy` to avoid this warning. |
| Flask responds but data requests fail | Check the Flask startup log, MongoDB URI, database permissions and index creation. A successful root response only proves Flask is serving HTTP. |
| Flask returns an empty node list | Compare both MongoDB deployments, check the FastAPI sensor snapshot and confirm that Firebase readings have arrived since the last restart. |
| Vision receives HTTP 403 | Check that the two Vision secret settings match. Restart Vision after editing its local configuration. |
| CUDA is unavailable | Check `nvidia-smi` and the installed PyTorch wheel inside the Vision environment. |
| The phone cannot reach Flask | Verify the Wi-Fi IP, LAN binding, port 5000 and local firewall. The address `127.0.0.1` on a physical phone points to the phone itself. |

## Safety and deployment

AEGIS is a development prototype. Treat simulated data, startup defaults and AI summaries as test information requiring human review. Use approved alarms, emergency procedures and professional responders for real incidents.
