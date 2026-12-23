# AEGIS Mission Control — Ubuntu/Linux setup

Use Bash on Ubuntu. Open a separate terminal at the repository root for each service. If you have already configured the project, jump to [daily startup](#9-daily-startup) or [troubleshooting](#troubleshooting).

| Service | Directory | Local address | What it does |
|---|---|---|---|
| [Flask backend](#2-flask-backend) | `backend/` | [Port 5000](http://127.0.0.1:5000/) | Serves the Next.js and Flutter clients |
| [FastAPI backend](#3-fastapi-backend) | `aegis_backend/` | [Port 8000](http://127.0.0.1:8000/health) | Polls Firebase, accepts occupancy counts and stores incidents |
| [Vision](#4-computer-vision) | `aegis_vision/` | Sends counts to port 8000 | Runs camera or simulated tracking |
| [ESP32 nodes](#5-hardware-nodes) | `Hardware/` | Firebase RTDB | Send sensor readings |
| [Dashboard](#6-web-dashboard) | `website/` | [Port 3000](http://localhost:3000) | Displays campus data |
| [Guardian](#7-guardian-app) | `aegisguardian/` | Connects to port 5000 | Runs on Linux desktop or Android |

### Choose what to run

- **Try the interfaces with stored test data.** Complete [prerequisites](#1-prerequisites) and [Flask setup](#2-flask-backend). Then run the [dashboard](#6-web-dashboard) or [Guardian on Linux](#guardian-on-linux). A phone is optional.
- **Test on a phone.** Choose [Android over USB](#android-over-usb) or [Android over Wi-Fi](#android-over-wi-fi).
- **Process live inputs.** Add [FastAPI](#3-fastapi-backend) and your sensor or Vision sources. Both backends must point to the same disposable MongoDB deployment. Flask reads the records FastAPI writes to `aegis_db`.

> **Before starting FastAPI** — Use an isolated, disposable MongoDB deployment. On each startup, including automatic reloads, `aegis_backend/main.py` deletes all documents in five collections and seeds buildings as `SAFE` with zero occupants. [Review the affected collections](#3-fastapi-backend) before continuing. Flask can be tested without starting FastAPI.

## 1. Prerequisites

### Start in the repository root

Open a normal terminal. If a Python environment is active, run `deactivate` first. Start each new terminal in the directory containing both `backend/` and `aegis_backend/`. Replace this example path with your own checkout path, keeping quotes around paths with spaces.

```bash
cd "/mnt/Dump/AEGIS mission control"
pwd
ls -d backend aegis_backend aegis_vision website aegisguardian
```

### Select the tools for each service

| What you are setting up | Tools | Where to install dependencies |
|---|---|---|
| Flask, FastAPI or Vision | Python 3.12 and `uv` | Each Python service has its own `.venv` |
| Next.js dashboard | [Node.js 24 LTS and pnpm 10](#6-web-dashboard) | Normal terminal in `website/` |
| Guardian desktop | [Flutter SDK and Linux build tools](#7-guardian-app) | Normal terminal in `aegisguardian/` |
| Guardian on a phone | [Flutter SDK and Android SDK](#guardian-on-android) | Normal terminal in `aegisguardian/` |

If you only need to set up a client and Flask is already available, skip the Python steps.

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

Keep this terminal open. This command serves local clients on the same computer with debug mode disabled. The same command works for [Android over USB](#android-over-usb). Only [Wi-Fi testing](#android-over-wi-fi) needs a network-accessible Flask server.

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

For GPU inference, expect `Available True` and your GPU name. If the exact wheels above are unavailable for your Python version or hardware, check the [PyTorch installation selector](https://pytorch.org/get-started/locally/) for a supported pair and use the matching index in this environment.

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

Use a normal terminal outside any Python environment. The Next.js dashboard runs on port 3000 and calls Flask on port 5000.

### Install Node.js and pnpm

The supplied `website/package.json` uses Next.js 16.2.6, React 19 and a pnpm override. It does not specify a Node.js engine. This guide uses **Node.js 24 LTS** and **pnpm 10**. If `node --version` and `pnpm --version` already show compatible versions, skip to [installing dashboard dependencies](#install-dashboard-dependencies).

For a new Ubuntu installation, install [NVM](https://github.com/nvm-sh/nvm#installing-and-updating) for your user. This block reuses an existing NVM installation at the configured path.

```bash
export NVM_DIR="${NVM_DIR:-$HOME/.nvm}"
if [ ! -s "$NVM_DIR/nvm.sh" ]; then
  curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
fi
source "$NVM_DIR/nvm.sh"
nvm install 24
nvm use 24
npm install --global pnpm@10
node --version
npm --version
pnpm --version
```

Use [pnpm](https://pnpm.io/10.x/installation) for the project install. The checkout may contain both `package-lock.json` and `pnpm-lock.yaml`. Keep both files intact and use one package manager consistently. NVM installs Node.js under your user account, so you can run the npm command without `sudo`.

### Install dashboard dependencies

From the repository root, enter the website directory.

```bash
cd website
```

**Only when moving an existing checkout from another computer**, move old dependency and build directories aside before installing. Skip this block on a fresh clone. Stop any running Next.js process first. The backup is created beside the repository and leaves `.env.local` and both lockfiles in place.

```bash
if [ -d node_modules ] || [ -d .next ]; then
  if backup=$(mktemp -d ../../aegis-web-backup.XXXXXX); then
    echo "Backup directory: $backup"
    if [ -d node_modules ]; then mv -- node_modules "$backup/"; fi
    if [ -d .next ]; then mv -- .next "$backup/"; fi
  fi
fi
```

Install the versions recorded in the pnpm lockfile. If the [frozen install](https://pnpm.io/10.x/cli/install) reports a mismatch, see [troubleshooting](#troubleshooting) before changing any lockfile.

```bash
pnpm install --frozen-lockfile
```

### Connect Next.js to Flask

Open `website/.env.local` while you are still in `website/`.

```bash
nano .env.local
```

Keep existing settings and add or update this single line. The client in `lib/api.ts` appends the route to the base URL, so omit the `/api` suffix.

```dotenv
NEXT_PUBLIC_API_BASE=http://127.0.0.1:5000
```

Start [Flask](#step-4-start-flask) in a separate terminal. Back in the website terminal, start Next.js. Restart it after changing `.env.local`.

```bash
pnpm run dev
```

Open [Mission Control](http://localhost:3000) or use the URL printed by Next.js. If the page loads without campus data, repeat the [Flask and MongoDB checks](#step-5-verify-flask-and-mongodb-separately).

## 7. Guardian App

Use a normal terminal for Flutter. Choose [Linux desktop](#guardian-on-linux) to run directly on Ubuntu. For an Android phone, choose [USB](#android-over-usb) or [Wi-Fi](#android-over-wi-fi).

### Prepare Flutter once

If `flutter --version` fails, follow the [Flutter SDK installation guide](https://docs.flutter.dev/install/manual) for Linux and add the SDK's `bin` directory to your PATH. The supplied `pubspec.yaml` requires Dart `>=3.11.4 <4.0.0`. Flutter 3.50.3 with Dart 3.14.3 meets that requirement.

Start at the repository root. Stay in `aegisguardian/` for the rest of section 7 unless a step names a different terminal.

```bash
cd aegisguardian
flutter --version
dart --version
if [ ! -e .env ]; then touch .env; fi
flutter pub get
```

The project lists `.env` as a Flutter asset. The command preserves an existing file. For a fresh checkout, fill in any public settings the app reads from that file. You can locate those uses with `grep -RIn 'dotenv' lib/`.

> **Treat Flutter assets as public.** Anyone with a build can extract the contents of the bundled [Flutter .env file](https://pub.dev/packages/flutter_dotenv). Keep database credentials, provider API keys and private tokens on the backend. Ignoring the file in Git does not remove it from the app bundle.

### Guardian on Linux

This is the shortest route to a desktop window on Ubuntu. You can leave the phone disconnected. Android tools and Chrome are optional for this target.

**1. Install system packages once.** The [Flutter Linux toolchain](https://docs.flutter.dev/platform-integration/linux/setup) needs a compiler, CMake, Ninja and GTK headers. Guardian's [audioplayers plugin](https://github.com/bluefireteam/audioplayers/tree/main/packages/audioplayers_linux) also needs GStreamer.

```bash
sudo apt update
sudo apt install -y \
  clang g++ cmake ninja-build pkg-config libgtk-3-dev liblzma-dev mesa-utils \
  libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
  gstreamer1.0-plugins-base gstreamer1.0-plugins-good
```

**2. Verify the desktop toolchain.** Check that Flutter reports a working Linux toolchain, lists the `linux` device and prints versions for GTK and GStreamer.

```bash
flutter doctor -v
flutter devices
pkg-config --modversion gtk+-3.0 gstreamer-1.0 gstreamer-app-1.0
```

**3. Connect to Flask.** Start the [local Flask server](#step-4-start-flask) on the same Ubuntu machine. In `lib/api_service.dart`, check that the Linux client resolves to `http://127.0.0.1:5000`. If your checkout uses `_lanIp` for desktop requests, set the host as follows.

```dart
static const String _lanIp = '127.0.0.1';
```

Check Live Update and SOS for any separate addresses left from an earlier machine. If these tabs already use the shared API client, leave them unchanged.

```bash
grep -nE '_lanIp|baseUrl|:5000' lib/api_service.dart lib/tabs/live_update.dart lib/tabs/sos_tab.dart
curl -sS http://127.0.0.1:5000/
```

**4. Launch the Linux app.** After copying an old checkout or fixing a failed CMake build, run `flutter clean` followed by `flutter pub get` once. On a fresh checkout, the earlier package install is sufficient.

```bash
flutter run -d linux
```

Expect a Guardian desktop window. Open Live Update and compare the result with the [Flask data check](#step-5-verify-flask-and-mongodb-separately). An empty database can produce an empty list. Use test data when checking the SOS screen.

### Guardian on Android

When you are ready to use a phone, follow [Flutter's Android setup](https://docs.flutter.dev/platform-integration/android/setup) to install the Android SDK and Platform Tools if needed. Check the **Android toolchain** entry in `flutter doctor -v`. If it passes, a missing shell command for Java alone does not require another JDK installation. If licenses are pending, run `flutter doctor --android-licenses` and review each prompt.

On the phone, enable Developer Options and USB debugging. Connect a USB data cable, unlock the phone and authorize your computer. Both options below use USB to install the debug build. They differ in how the app reaches Flask.

```bash
flutter doctor -v
export PATH="$HOME/Android/Sdk/platform-tools:$PATH"
adb devices -l
flutter devices
```

If the SDK path in `flutter doctor -v` differs, use its `platform-tools` directory in the export. Repeat the export in new terminals if needed. Continue once ADB shows `device` beside the phone's serial number. Keep the phone connected during `flutter run`.

#### Android over USB

Keep the local Flask command from [section 2](#step-4-start-flask) and the same `127.0.0.1` host as Linux. [ADB reverse forwarding](https://developer.android.com/develop/ui/views/layout/webapps/access-local-server) sends requests on the phone's port 5000 to Flask on your computer. No LAN address is needed.

```bash
read -r -p "Android serial from adb devices: " ANDROID_ID
adb -s "$ANDROID_ID" reverse tcp:5000 tcp:5000
adb -s "$ANDROID_ID" reverse --list
flutter run -d "$ANDROID_ID"
```

Repeat the forwarding command after reconnecting the phone. To verify connectivity, open `http://127.0.0.1:5000/` in the phone's browser and check for Flask's JSON response.

#### Android over Wi-Fi

Use this option when you want the phone to reach Flask over a trusted private network. Connect both devices to that network. The USB cable can still be used for installing and debugging the app.

1. Run `hostname -I` on Ubuntu. Select the Wi-Fi interface's IPv4 address, excluding Docker, VPN and loopback addresses.
2. In `lib/api_service.dart` set `_lanIp` to that address alone. For example, use `static const String _lanIp = '192.168.1.42';` only if the computer has that address. The app adds the protocol and port.
3. In the **Flask terminal**, stop the local server with `Ctrl+C`. From `backend/` with its environment active, run the following command. It listens on every interface. Keep debug mode off and use a trusted development network.

```bash
FLASK_DEBUG=0 python -m flask --app app:app run --host 0.0.0.0 --port 5000
```

Open `http://192.168.1.42:5000/` on the phone, substituting the computer's IP. Check for Flask's JSON response. Return to the **Flutter terminal** in `aegisguardian/` and run the app.

```bash
read -r -p "Android serial from adb devices: " ANDROID_ID
flutter run -d "$ANDROID_ID"
```

When returning to Linux or USB testing, restore `127.0.0.1` in the app and restart Flask with the [local command](#step-4-start-flask). Keep personal LAN addresses out of commits.

## 8. Generated files and local settings

- `aegis_vision/runs/detect/predict/`, `predict2/` and similar directories hold prediction results. Remove them when you no longer need the output. Use `save=False` to avoid recording future webcam tests.
- Check any `0.avi` before removing it. If it is a test input or a recording you need, keep it. From the directory containing the video, use `file 0.avi` to inspect its type.
- `website/node_modules/`, `website/.next/` and `website/tsconfig.tsbuildinfo` are generated locally. Keep the source files and package lockfiles.
- Flutter recreates `aegisguardian/.dart_tool/`, `aegisguardian/build/` and the generated plugin metadata. Keep `pubspec.lock` and the platform source directories.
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
website/node_modules/
website/.next/
website/*.tsbuildinfo
aegisguardian/.dart_tool/
aegisguardian/build/
aegisguardian/.flutter-plugins-dependencies
aegisguardian/android/.gradle/
aegisguardian/android/local.properties
aegisguardian/linux/flutter/ephemeral/
```

Only ignore `*.avi` if the repository does not intentionally store source/test videos. If a video is required for a reproducible test, place it in a clearly named test-assets directory and track it deliberately.

## 9. Daily startup

Once setup is complete, open one terminal per service at the repository root. Reuse the environments and local configuration files.

| Goal | Terminals to open |
|---|---|
| Desktop Guardian with stored records | 2 and 5 |
| Dashboard with stored records | 2 and 4 |
| Both interfaces with stored records | 2, 4 and 5 |
| Both interfaces with live sensor and camera data | 1 through 5, with Firebase and camera sources configured |

> **FastAPI clears the five collections listed in [section 3](#3-fastapi-backend) every time it starts.** Confirm it points to a disposable test deployment before starting it. For a dashboard check using existing records, skip FastAPI and Vision.

**Terminal 1 — FastAPI for live data**

```bash
cd aegis_backend
source .venv/bin/activate
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

**Terminal 2 — Flask for the dashboard and Guardian**

```bash
cd backend
source .venv/bin/activate
FLASK_DEBUG=0 python -m flask --app app:app run --host 127.0.0.1 --port 5000
```

This works for desktop and Android over USB. For a phone connecting over Wi-Fi, use the [LAN command](#android-over-wi-fi) instead.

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

**Terminal 5 — Guardian on Linux**

```bash
cd aegisguardian
flutter run -d linux
```

**Alternative for terminal 5 — Guardian on Android**

Choose one connection method after completing [Android setup](#guardian-on-android). For USB forwarding, start at the repository root with the phone connected.

```bash
cd aegisguardian
export PATH="$HOME/Android/Sdk/platform-tools:$PATH"
adb devices
read -r -p "Android serial: " ANDROID_ID
adb -s "$ANDROID_ID" reverse tcp:5000 tcp:5000 && flutter run -d "$ANDROID_ID"
```

For Wi-Fi, use the [network configuration](#android-over-wi-fi) and run `flutter run -d "$ANDROID_ID"` from the app folder after setting the device ID. Skip the reverse forwarding command.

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
| `node` or `pnpm` is missing | Open a new terminal, run `nvm use 24` and check both versions. If NVM is missing, follow [section 6](#6-web-dashboard). |
| pnpm reports a frozen lockfile mismatch | Verify that `package.json` and `pnpm-lock.yaml` came from the same revision. Use pnpm 10. Only regenerate and review a lockfile when intentionally changing dependencies. |
| Dashboard has no data | Verify `NEXT_PUBLIC_API_BASE` points to port 5000 without an extra `/api`. Restart Next.js and repeat the [Flask checks](#step-5-verify-flask-and-mongodb-separately). |
| CMake cannot find Ninja or a C++ compiler | Install the [Linux desktop packages](#guardian-on-linux). Check `ninja --version` and `clang++ --version`. Then run `flutter clean`, `flutter pub get` and `flutter run -d linux` in `aegisguardian/`. |
| GTK or GStreamer is missing | Install `libgtk-3-dev`, `libgstreamer1.0-dev` and `libgstreamer-plugins-base1.0-dev`. Repeat the `pkg-config` check in [the Linux steps](#guardian-on-linux). |
| Flutter reports newer packages after `Got dependencies!` | Dependency resolution succeeded. Keep the lockfile for setup. Use `flutter pub outdated` to review optional upgrades later. |
| Flutter cannot bundle `.env` | Check that `aegisguardian/.env` exists next to `pubspec.yaml`. Use only public app settings. |
| `adb` is missing | Use the Android SDK path from `flutter doctor -v` and add its `platform-tools` directory to the terminal PATH. |
| ADB shows no device or `unauthorized` | Check the USB data cable, USB debugging and authorization prompt. For Linux permissions, review the [Ubuntu device rules](https://developer.android.com/studio/run/device). Linux desktop mode works without ADB. |
| A phone cannot reach Flask | For USB, reconnect and repeat `adb reverse` on the correct device. For Wi-Fi, check the laptop's current Wi-Fi IP, the server binding and access to port 5000. |
| Live Update or SOS still calls an old host | Inspect the host settings in `lib/api_service.dart`, `lib/tabs/live_update.dart` and `lib/tabs/sos_tab.dart`. Stop and rebuild Guardian after changing a compiled address. |

## Safety and deployment

AEGIS is a development prototype. Treat simulated data, startup defaults and AI summaries as test information requiring human review. Use approved alarms, emergency procedures and professional responders for real incidents.
