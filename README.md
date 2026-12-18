<!-- faceonlive-brand:start -->
<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
<a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/docs.svg" alt="Read the docs" width="137" height="28"></a>&nbsp;
<a href="https://huggingface.co/FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/demos.svg" alt="Try live demos" width="142" height="28"></a>&nbsp;
<a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/evaluation.svg" alt="Request evaluation" width="152" height="28"></a>
<br>
<a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux" title="FaceOnLive website"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/faceonlive.svg" alt="FaceOnLive website" width="24" height="24"></a>&ensp;
<a href="mailto:contact@faceonlive.com" title="Email FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/email.svg" alt="Email FaceOnLive" width="24" height="24"></a>&ensp;
<a href="https://www.linkedin.com/company/faceonlive-sdk/" title="FaceOnLive on LinkedIn"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/linkedin.svg" alt="FaceOnLive on LinkedIn" width="24" height="24"></a>&ensp;
<a href="https://x.com/face_on_live" title="FaceOnLive on X"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/x.svg" alt="FaceOnLive on X" width="24" height="24"></a>&ensp;
<a href="https://huggingface.co/FaceOnLive" title="FaceOnLive on Hugging Face"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/huggingface.svg" alt="FaceOnLive on Hugging Face" width="24" height="24"></a>
<br>
<a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/agent-solutions-badge.png" alt="Agent Solutions" width="168" height="23" align="absmiddle"></a>&nbsp;
Self-hosted identity checks for AI agents via MCP and REST.
</p>

<p align="center"><sub><b>On-premise face liveness detection (face anti-spoofing) server for Linux. Passive, single-image presentation attack detection for photos, screen replays and masks. REST API + Docker. FaceOnLive.</b></sub></p>

> Part of the [FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux) on-premises identity verification suite · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux) · [Face-Liveness-Detection-SDK-Linux on GitHub](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux)
<!-- faceonlive-brand:end -->

# FaceOnLive Face Liveness Detection SDK for Linux — Passive Anti-Spoofing, On-Premise REST API

<!-- faceonlive-overview:start -->
<p align="center">
<img src="https://img.shields.io/badge/platform-Linux-7A5BC4?style=flat-square&logo=linux&logoColor=white" alt="badge">
<img src="https://img.shields.io/badge/runs-100%25_offline-2A1E3D?style=flat-square" alt="badge">
<img src="https://img.shields.io/badge/liveness-passive-C0541A?style=flat-square" alt="badge">
<img src="https://img.shields.io/badge/by-FaceOnLive-EC8A3A?style=flat-square" alt="badge">
</p>

On-premise **face liveness detection (face anti-spoofing) server for Linux**. Send one image and get a Real / Spoof verdict with a score. It detects printed photos, screen replays and masks, and runs fully offline.

| | |
| --- | --- |
| **Platform** | Linux |
| **Integration** | REST API · Docker · Python |
| **Deployment** | On-premise server — your hardware, your network |
| **Website** | [faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux) · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux) |

### Highlights

- **Passive liveness detection** — a single RGB image, no user interaction
- **Presentation-attack detection** — printed photo, screen replay and mask spoofs
- **Private by design** — offline, no cloud calls; images stay on your server
- **Production licensing** — license keys bound to your machine code

### Use cases

eKYC and customer onboarding · access control and face attendance · visitor and workforce check-in · fraud prevention · presentation-attack detection.
<!-- faceonlive-overview:end -->

<!-- faceonlive-seo:start -->
## Face liveness detection on Linux: FAQ

**What is passive face liveness detection for Linux?**
It checks that the face in front of the camera is a live person, from a single capture and with no blinking or head turns. This SDK is built to reject printed photo, screen-replay and mask attacks, and it runs on your own server with no cloud calls.

**Does it detect deepfakes?**
Yes. Printed photo, screen replay, 3D mask and deepfake detection run in the same call. See the [deepfake detection guide](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux).

**How does liveness detection stop spoofing in an eKYC flow?**
Run it on the selfie before you trust the face match. Combine it with a check that the ID document is genuine, and keep a manual review path for borderline scores.

**Does it work offline? Where does biometric data go?**
It works offline. Images and biometric data stay on your server; nothing is sent to FaceOnLive.

**How do I get a license?**
Request a trial at [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux). License keys are bound to your server's machine code, which the server prints on startup.

**Prefer an API to hosting it yourself?**
See the [hosted API option](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux): the same kinds of checks as REST endpoints, with nothing to host.

### Related repositories

| Need | Repository |
|---|---|
| Face recognition + liveness (Linux) | [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) |
| ID card, passport & driver license OCR (with document liveness) (Linux) | [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) |
| ID document liveness & forensics (Linux) | [ID-Document-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux) |
| Deepfake detection (Linux) | [DeepFake-Detection-SDK-Linux](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux) |
| Liveness web demo (browser camera) | [Face-Liveness-Detection-SDK-Web](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Web) |
| Liveness metrics: APCER, BPCER, EER | [liveness-eval-toolkit](https://github.com/FaceOnLive/liveness-eval-toolkit) |
| Python client for the Identity Hub API | [faceonlive-python](https://github.com/FaceOnLive/faceonlive-python) |
| eKYC, liveness and ID verification guides | [kyc-guides](https://github.com/FaceOnLive/kyc-guides) |
| Identity verification for AI agents (MCP) | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) |

**Next step:** [read the Linux docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux#fl-linux) or [request a trial](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux).

<!-- faceonlive-seo:end -->


Jump: [Quick start](#quick-start) · [Get the runtime](#get-the-runtime) · [Start the API](#start-the-api) · [SDK License](#sdk-license) · [Try it](#try-it) · [Setup on your own app](#setup-on-your-own-app) · [About SDK](#about-sdk)

## Quick start

- [ ] **Native Linux:** download `runtime.zip` from [Releases](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux/releases) and extract it into `lib/cpu/`, then `./run.sh` — [Get the runtime](#get-the-runtime)
- [ ] Confirm it is running: `curl -s http://127.0.0.1:8093/api/v1/health` (no license needed yet)
- [ ] Contact FaceOnLive with your machine code for a license key, then `POST /api/v1/license/activate`
- [ ] Try it with Postman, curl, or the Gradio demo on **9093** (`python3 demo.py`)

## Features

| Feature | API |
| ------- | --- |
| **Passive face liveness** — score one RGB image for presentation attacks | `POST /api/v1/liveness/detect` · `sdk.liveness` |
| Printed photo, screen replay, 3D mask and deepfake detection | same call |
| Score, Real/Spoof verdict, pass flag | `data.score` · `data.result` · `data.pass` |
| Health / machine code / activate / license | `GET /api/v1/health` · `GET /api/v1/license/device-id` · `POST /api/v1/license/activate` · `GET /api/v1/licenseStatus` |
| Which runtime is loaded | `GET /api/v1/backend` |

Score **≥ 0.5** → `result: "Real"`, `pass: true`. Score **< 0.5** → `result: "Spoof"`, `pass: false`.

Liveness inference is `POST /api/v1/liveness/detect`. Shared routes (`/api/v1/health`, `/api/v1/licenseStatus`, `/api/v1/backend`) have no `/v1` segment; every `/api/*` path answers `OPTIONS` for browser preflight.

The call takes one image and nothing else — there is **no model or algorithm to choose**. The runtime fuses every RGB estimator it holds into the single score you get back, and `pass` is `score >= 0.5`, fixed in native code and not settable over HTTP.

Liveness here is **passive only**. There is no active (challenge–response) liveness over HTTP; for that, use the Android or iOS SDKs.

## Before you start

| Step | What you need |
| ---- | ------------- |
| 1 | Linux x86_64 with glibc 2.38+ and Python 3.10+ |
| 2 | The runtime in `lib/cpu/` — see [Get the runtime](#get-the-runtime) |
| 3 | Start **without** a license, copy the machine code from the logs, send it to FaceOnLive, then activate with your license key |

You do **not** need a license to start the API. Product endpoints unlock after you activate.

### System requirements

| Item | Minimum | Recommended |
| ---- | ------- | ----------- |
| CPU | 2 cores | 4 cores |
| RAM | 4 GB | 8 GB |
| Disk | 4 GB | 8 GB |
| OS (native) | Linux x86_64, glibc **2.38+** | Ubuntu 24.04 |
| Python (native) | 3.10+ | 3.12 |

Check your glibc with `ldd --version`. Debian Bookworm ships 2.36 and is **too old** for a native run.

## Get the runtime

`lib/cpu/` is empty on GitHub because the native libraries and model files are too large. This product is **CPU-only** — there is no `gpu/` package.

**Download the runtime from [Releases](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux/releases)**

The release holds one archive, **`runtime.zip`** — there is a single runtime for this product.

1. Go to the project folder:

```bash
cd FaceLivenessDetection-Linux
```

2. Open the release page above and download **`runtime.zip`**.
3. Extract it and place the files **directly** in `lib/cpu/`, not in a subfolder.

```text
FaceLivenessDetection-Linux/
└── lib/
    └── cpu/
        ├── libLiveEngine.so
        ├── libfacerec.so
        ├── livesdk_models.dat
        ├── libonnxruntime.so
        ├── libonnxruntime_providers_shared.so
        └── ... (remaining files from the archive)
```

> ⚠️ Move the extracted files up if the archive nests them, so you do not end up with `lib/cpu/SomeFolder/libLiveEngine.so`.

## Start the API

You do **not** need a license to start the API. The server prints your machine code on startup, which you need to [get a license](#how-to-get-a-license). Product endpoints unlock after you activate.

### Native Linux (`./run.sh`)

```bash
pip3 install -r requirements.txt
./run.sh
```

API: **http://127.0.0.1:8093**. The machine code is printed in the terminal.

## SDK License

Licenses are **offline** and bound to your machine. Offline cryptography is pre-packaged within the SDK — no third-party licensing libraries or external OpenSSL installations are required.

### How to get a license

1. **Start the server** ([above](#start-the-api)). A license is not required for the first start.
2. **Copy the machine code** from the logs — it looks like **bare base64 machine code** — or fetch it with `GET /api/v1/license/device-id`.
3. **Send that machine code** to FaceOnLive. We will issue a license key for that code.
4. **Activate** with the license key:

```bash
# Save the key, then post it
curl -s -X POST http://127.0.0.1:8093/api/v1/license/activate \
  -H "Content-Type: text/plain" --data-binary @license.txt
```

### License capabilities

This product exposes **liveness** APIs only. A key labelled **Liveness only** or **Recognition + Liveness** unlocks `/api/v1/liveness/detect`; a **Recognition only** key leaves it unavailable here.

```bash
curl -s http://127.0.0.1:8093/api/v1/licenseStatus
```

The Gradio demo shows the same summary as **License:** at the top of the page.

## Try it

### Health

```bash
curl -s http://127.0.0.1:8093/api/v1/health
```

### Liveness

```bash
curl -s -X POST http://127.0.0.1:8093/api/v1/liveness/detect \
  -H "Content-Type: application/json" \
  -d '{"image":"<base64-jpeg>"}'

# or multipart, with the file in the `image` field (`file` is accepted too)
curl -s -X POST http://127.0.0.1:8093/api/v1/liveness/detect -F "image=@face.jpg"
```

The native JSON is passed through verbatim:

```json
{ "success": true, "code": 0, "message": "OK", "result": { "score": 0.72, "result": "Real", "pass": true } }
```

Common failures (`success: false`, `data: null`):

| `message` | Meaning |
| --------- | ------- |
| `NO_FACE` | No usable face in the image |
| `Image not suitable` | Missing or undecodable image |

### Security

This API has **no authentication**. By default it listens on **0.0.0.0** — every interface — and answers browser requests from any origin.

| Variable | Purpose |
| -------- | ------- |
| `FACESDK_BIND_HOST` | Listen address. Default `0.0.0.0`. Set it to `127.0.0.1` for this machine only. |
| `PORT` / `FACESDK_PORT` | API port. Default `8093`. |
| `LICENSE` | A license key (bare base64 license key) or a path to a license file. Default `./license.txt`. |
| `FP_NO_LICENSE_PROMPT` | Set to `1` to skip the interactive paste prompt — for services and CI. |

Put it behind your own gateway, or publish the port only to a private network, before exposing it anywhere untrusted.

### Postman

Import [`postman/FaceLiveness-API.postman_collection.json`](postman/FaceLiveness-API.postman_collection.json). See [`postman/README.md`](postman/README.md) for the flow and failure messages.

Default base URL: `http://127.0.0.1:8093`. Liveness: `POST /api/v1/liveness/detect`; licensing: `GET /api/v1/license/device-id`, `POST /api/v1/license/activate`.

### Demo UI (Gradio) — local only

A local FaceOnLive Face Liveness demo in the browser. The API must already be running on port 8093.

```bash
pip3 install -r requirements-demo.txt
DEMO_PORT=9093 API_BASE=http://127.0.0.1:8093 python3 demo.py
```

Open **http://127.0.0.1:9093**. Sample spoof images are in `assets/examples/samples/`.

Each run shows **Score**, **Result** (`Real` or `Spoof`) and **Pass**, with the raw JSON beside it.

## Setup on your own app

Two ways to call the same engine.

| Path | When to use |
| ---- | ----------- |
| **HTTP API** (`./run.sh`) | Any language. Keep the API running and `POST` a base64 JPEG to it. |
| **`sdk.py`** | Python on the **same** Linux machine as `lib/cpu/`. No HTTP hop. |

**HTTP (any language)**

1. Start the API and activate it once.
2. `POST /api/v1/liveness/detect` with `{"image":"<base64-jpeg>"}`.
3. Read `data.pass` for the verdict, and check `success` / `code` on every response.

**Python in-process**

1. Copy [`sdk.py`](sdk.py) and `lib/cpu/` into your project.
2. Put `lib/cpu` on `LD_LIBRARY_PATH` (that is all `run.sh` does).
3. Call `get_machine_code` → `activate` → `init_sdk`, then `liveness`.

The Gradio demo (`demo.py`) is a local test UI. You do not need it in production.

## About SDK

[`sdk.py`](sdk.py) is the Python binding. Every call returns `0` on success, or an error code.

**1. Get the machine code and request a license**

```python
import sdk

print(sdk.get_machine_code())   # bare base64
```

**2. Activate, then initialize**

```python
ret = sdk.activate("license.txt")   # 0 on success
if ret == 0:
    ret = sdk.init_sdk()            # 0 on success

status = sdk.get_license_status()   # what the key unlocks
```

**3. Score a face**

```python
result = sdk.liveness(base64_image)   # JSON string
```

`data` is `{ "score": <float>, "result": "Real" | "Spoof", "pass": <bool> }`. Every RGB engine in the runtime is run and the scores are combined into that one verdict. Images arrive as base64 JPEG (a `data:` prefix is accepted); anything else is converted and re-encoded, and over 8 MB is downscaled.

HTTP endpoints: `/api/v1/health`, `/api/v1/license/device-id`, `/api/v1/licenseStatus`, `/api/v1/backend`, `/api/v1/license/activate`, `/api/v1/liveness/detect`.

<!-- faceonlive-footer:start -->
---

## More from FaceOnLive

| Product | Platforms |
| ------- | --------- |
| **Face Recognition + Liveness** | [Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows) · [.NET](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows-DotNet) |
| **Face Liveness Detection (anti-spoofing)** | [Android](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-iOS) · [Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) |
| **ID Card, Passport & Driver License** | [Android](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows) |
| **ID Document Liveness** | [Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux) |
| **DeepFake Detection** | [Linux](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux) |
| **AI agents & MCP** | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux) |

**Website** [faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux) · **Docs** [solutions.faceonlive.si/docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Liveness-Detection-SDK-Linux) · **Demos** [Hugging Face](https://huggingface.co/FaceOnLive) · **Contact** [contact@faceonlive.com](mailto:contact@faceonlive.com) · [LinkedIn](https://www.linkedin.com/company/faceonlive-sdk/) · [X](https://x.com/face_on_live)
<!-- faceonlive-footer:end -->
