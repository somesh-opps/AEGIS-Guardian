# AEGIS Mission Control — Ubuntu/Linux Setup Guide

This guide covers local development on Ubuntu and other Linux distributions. The commands below use Ubuntu-style package management and shell commands. Each Python service has its own `.venv`; do not share environments between services.

> **Repository root:** run `pwd` to check your location. The commands assume you are in the directory containing `aegis_backend/`, `aegis_vision/`, `Hardware/`, `website/`, and `aegisguardian/`.

## 1. Prerequisites

Install or configure the tools needed for the components you plan to run:

- Git
- Python 3.12 for the Python backend and vision environments
- `uv` for managing Python versions and environments (recommended)
- Node.js and pnpm for the Next.js website; use the version required by `website/package.json`
- Flutter SDK and Android development tools for the mobile app
- PlatformIO or Arduino IDE with ESP32 board support for hardware firmware
- MongoDB connection details, Firebase project credentials, and a Gemini API key for integrations that require them
- An NVIDIA driver and supported NVIDIA GPU for the optional CUDA-enabled Vision setup

Install `uv` at user level, outside any virtual environment:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Open a new terminal and verify:

```bash
uv --version
```

Install a managed Python 3.12 runtime:

```bash
uv python install 3.12
```

`uv` can download and manage Python runtimes without replacing Ubuntu's system Python. See the [uv Python installation guide](https://docs.astral.sh/uv/guides/install-python/).

## 2. AI backend (`aegis_backend/`)

The backend contains the FastAPI application, event validation and fusion modules, AI integrations, database access, and WebSocket broadcasting.

### Create and activate the environment

```bash
cd aegis_backend
uv venv --python 3.12 .venv
source .venv/bin/activate
```

Confirm the environment is using Python 3.12:

```bash
python --version
```

### Install dependencies

```bash
uv pip install -r requirements.txt
```

The backend pins Pydantic 2.7.4 / Pydantic Core 2.18.4. Python 3.12 is recommended for this dependency set; Python 3.14 can trigger an unsupported PyO3 build when pip attempts to compile that older Pydantic Core version.

### Configure credentials

From inside `aegis_backend/`, inspect the supplied example configuration and create the local configuration file:

```bash
cp config.py.example config.py
```

Edit `config.py` locally and fill in the values required by the application, such as MongoDB, Firebase, and Gemini credentials. Keep credentials private. Do not commit `config.py`, `.env`, Firebase service-account files, or API keys.

### Run the backend

With `.venv` active and the terminal still inside `aegis_backend/`:

```bash
python -m uvicorn main:app --reload
```

The local API is expected at `http://127.0.0.1:8000`. FastAPI's interactive documentation is at `http://127.0.0.1:8000/docs`.

To leave the environment when finished:

```bash
deactivate
```

## 3. Computer vision (`aegis_vision/`)

AEGIS Vision uses Ultralytics YOLO and OpenCV for person detection and occupancy-related tracking. It has a separate environment from the backend.

### Check the NVIDIA driver (optional GPU path)

For an NVIDIA GPU, check that Linux sees the device:

```bash
nvidia-smi
```

If you are using an RTX 50-series GPU, use the CUDA-enabled PyTorch wheel set documented below rather than the CPU-only PyTorch packages. The CUDA runtime is supplied by the PyTorch wheels; a separate full CUDA Toolkit installation is generally not needed for standard PyTorch inference. The installed NVIDIA driver must support the selected CUDA runtime.

### Create and activate the environment

From the repository root:

```bash
cd aegis_vision
uv venv --python 3.12 .venv
source .venv/bin/activate
```

### Install PyTorch for an NVIDIA GPU

For the project's configured CUDA 13.2 environment, install the matching PyTorch and TorchVision wheels first:

```bash
uv pip install --index-url https://download.pytorch.org/whl/cu132 --extra-index-url https://pypi.org/simple torch==2.16.0 torchvision==0.29.2
```

Then install the remaining Vision dependencies:

```bash
uv pip install -r requirements.txt
```

If your repository has a `requirements-gpu-cu132.txt` file containing the matching PyTorch pins and CUDA 13.2 index, you can instead install it with:

```bash
uv pip install -r requirements-gpu-cu132.txt
uv pip install -r requirements.txt
```

For a CPU-only machine, install the CPU wheels instead of the CUDA wheels:

```bash
uv pip install --index-url https://download.pytorch.org/whl/cpu torch==2.16.0 torchvision==0.29.2
uv pip install -r requirements.txt
```

The expected common `aegis_vision/requirements.txt` entries are:

```text
ultralytics==8.4.253
opencv-python==4.10.0.84
httpx==0.27.0
numpy==1.26.4
```

Keep the PyTorch installation separate from this common requirements file so the GPU-specific wheel index is explicit. If your checked-in requirements use different pins, follow the versions in the repository rather than blindly replacing them.

### Verify PyTorch and GPU availability

```bash
python -c "import torch, torchvision, cv2, numpy, ultralytics; print('PyTorch:', torch.__version__); print('TorchVision:', torchvision.__version__); print('CUDA runtime:', torch.version.cuda); print('CUDA available:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'CPU mode'); print('OpenCV:', cv2.__version__); print('NumPy:', numpy.__version__); print('Ultralytics:', ultralytics.__version__)"
```

For an NVIDIA GPU, `torch.cuda.is_available()` should print `True`. If it prints `False`, check `nvidia-smi`, the installed PyTorch wheel, and driver compatibility.

### Test YOLO with a webcam

The repository includes `yolov8n.pt`. If that checkpoint is from a trusted source, test it with:

```bash
yolo predict model=yolov8n.pt source=0 device=0 show=True conf=0.4
```

Use `device=cpu` for CPU-only inference. Press `Ctrl+C` to stop the webcam prediction.

The configured COCO class list (`YOLO_CLASSES = [0]`) selects the `person` class. This model/configuration supports person detection; it is not a fire- or smoke-detection model.

### Configure and run the Vision service

Review `config.py.example` and the existing `config.py` before running the complete service. The local configuration maps camera sources to buildings and configures the backend occupancy endpoint, camera line, YOLO model, confidence threshold, and push interval.

Do not overwrite an existing `config.py` containing local settings. If a local config is missing, create it from the example:

```bash
cp config.py.example config.py
```

Check the configured backend URL and shared secret locally. Do not paste or commit secret values.

Run the service from `aegis_vision/` with its environment active:

```bash
python main.py
```

If the camera cannot open, check camera permissions and whether another application is already using it. If the backend is on another machine, `localhost` will refer to the Vision machine itself; update the backend URL to the backend host's reachable LAN address and configure network access accordingly.

## 4. Hardware nodes (`Hardware/`)

The hardware directory contains the ESP32 firmware.

1. Install PlatformIO or Arduino IDE and the ESP32 board support required by the firmware.
2. Open the hardware project in the relevant tool.
3. Review `config.h` and the supplied configuration example.
4. Add the local Wi-Fi and Firebase credentials using the project's expected configuration mechanism.
5. Select the intended node/build definition (for example, `BUILD_NODE_A1`) as required by the firmware.
6. Compile and flash the firmware to the ESP32.

Check the actual hardware pin mapping and sensor voltage requirements before connecting components. Do not connect 5 V signals directly to ESP32 GPIO pins unless the board and circuit are designed for them.

## 5. Web dashboard (`website/`)

The Next.js website is the operator-facing Mission Control interface.

```bash
cd website
```

Install Node.js and pnpm on Ubuntu/Linux, using a Node.js version compatible with the project's `package.json`. Then run:

```bash
pnpm install
```

Create or edit `.env.local` using the variable names expected by the website. Set the API and WebSocket addresses to the reachable AEGIS backend address. Do not commit `.env.local`.

Start the development server:

```bash
pnpm run dev
```

Open `http://localhost:3000` in a browser.

## 6. Guardian mobile app (`aegisguardian/`)

The Flutter app presents building-level incident advisories and safety information. It does not need to track an individual user's location for the shared campus alert flow.

Install the Flutter SDK and Android toolchain for Linux, then check the environment:

```bash
flutter doctor
```

Fetch the Dart/Flutter packages:

```bash
cd aegisguardian
flutter pub get
```

Configure the backend API address in the location expected by the app. For a physical Android device, do not use `localhost` to refer to the Ubuntu host; use the host machine's reachable LAN IP address. Then run:

```bash
flutter run
```

## 7. Generated files and local artifacts

Some tools create output files while running. These are normally local test results, not source code:

- `aegis_vision/runs/detect/predict/`, `predict2/`, and similar directories are Ultralytics prediction outputs. They can be removed when you no longer need the saved results; YOLO recreates them on the next prediction run.
- `0.avi` is a video file, but its purpose depends on which script created it. Inspect it before deleting it:

  ```bash
  file 0.avi
  grep -RInE '0\.avi|VideoWriter' . --exclude-dir=.venv --exclude='*.pt'
  ```

  Keep it if it is a test input or a recording you need. Otherwise, generated recordings should stay out of Git.
- Python `.venv/` directories, `__pycache__/`, local model outputs, logs, and credentials should not be committed.

A root `.gitignore` should include at least:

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

## 8. Daily development workflow

Open separate terminals for services that need to run concurrently. Activate each Python service's own environment before starting it.

**Backend terminal:**

```bash
cd aegis_backend
source .venv/bin/activate
python -m uvicorn main:app --reload
```

**Vision terminal:**

```bash
cd aegis_vision
source .venv/bin/activate
python main.py
```

**Web terminal:**

```bash
cd website
pnpm run dev
```

**Flutter terminal:**

```bash
cd aegisguardian
flutter run
```

Stop a running service with `Ctrl+C`. Deactivate a Python environment with `deactivate` when finished.

## Troubleshooting

- **`python` not found before activation:** use `uv` to create the environment, then activate it. Inside `.venv`, use `python`.
- **Pydantic Core build fails on Python 3.14:** recreate the backend environment with Python 3.12 and reinstall the pinned requirements.
- **`uv` hardlink warning:** this is normally a performance warning when its cache and project are on different filesystems. To use copies, run `export UV_LINK_MODE=copy` in that terminal.
- **CUDA unavailable:** verify the NVIDIA driver with `nvidia-smi` and confirm that the CUDA-enabled PyTorch wheel is installed in the active Vision environment.
- **Web/mobile clients cannot reach the backend:** replace `localhost` with the Ubuntu host's LAN IP address when the client runs on another device, and ensure the relevant port is reachable.

## Safety and deployment note

AEGIS is a prototype and decision-support system. AI-generated classifications and recommendations require human review. It is not a certified life-safety system and must not replace approved alarms, emergency procedures, or professional responders.
