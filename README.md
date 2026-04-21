# 🧾 ReceiptGuard
### QR Payment Receipt Fraud Detection System

> An offline edge-device solution for street merchants to verify QR payment receipts in real time — detecting fake, edited, reused, or expired payment screenshots before accepting a transaction.

---

## Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [Objectives](#objectives)
- [Hardware](#hardware)
- [Supported Banks](#supported-banks)
- [System Architecture](#system-architecture)
- [Software Stack](#software-stack)
- [Pipeline — Stage by Stage](#pipeline--stage-by-stage)
  - [Stage 1 — Camera Capture & Stillness Detection](#stage-1--camera-capture--stillness-detection)
  - [Stage 2 — Image Preprocessing](#stage-2--image-preprocessing)
  - [Stage 3 — Bank Identification](#stage-3--bank-identification)
  - [Stage 4 — OCR Field Extraction](#stage-4--ocr-field-extraction)
  - [Stage 5 — Validation & Confidence Scoring](#stage-5--validation--confidence-scoring)
  - [Stage 6 — Output — LED + Audio](#stage-6--output--led--audio)
  - [Stage 7 — SQLite Logging](#stage-7--sqlite-logging)
- [Bank Profiles](#bank-profiles)
- [Fraud Detection Logic](#fraud-detection-logic)
- [Live Demo Stream](#live-demo-stream)
- [Performance Budget](#performance-budget)
- [Optional — MacroDroid Phone Integration](#optional--macrodroid-phone-integration)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)
- [Development Priorities](#development-priorities)
- [Risk Register](#risk-register)
- [Roadmap](#roadmap)
- [Contributing — Adding a New Bank](#contributing--adding-a-new-bank)

---

## Overview

**ReceiptGuard** runs on a **Rock Pi 4C+** single-board computer with a USB camera, USB speaker, RGB LED, and optional Bluetooth speaker. When a customer pays via QR (Maybank, BSN, Touch 'n Go, DuitNow, etc.), they show their payment receipt screenshot to the camera. The system reads the receipt image, verifies it against multiple fraud signals, announces the result aloud, and lights the LED — all within a few seconds, entirely offline.

The merchant does not need to touch anything. The device runs continuously and handles verification automatically.

---

## The Problem

Street merchants accepting QR payments face a specific fraud vector: customers showing a **fake, edited, or previously-used receipt screenshot** instead of a real one. Because merchants are busy and only glance at the screen, they cannot reliably catch:

| Fraud Type | Description |
|---|---|
| **Fake receipt** | Screenshot edited to show a payment that never happened |
| **Reused receipt** | Real receipt from a previous transaction shown again |
| **Wrong amount** | Real receipt but edited to show a larger amount than paid |
| **Wrong receiver** | Receipt addressed to a different merchant |
| **Expired receipt** | Old receipt from a previous day shown again |

A human glancing at a phone screen cannot reliably catch these. A local computer vision pipeline can.

---

## Objectives

- Detect which bank's receipt is shown (Maybank, BSN, TNG, and others) using a trained ML model
- Extract transaction fields — amount, reference number, date/time, receiver name — using OCR
- Validate the receipt against reuse, date mismatch, amount tampering, and receiver name
- Announce the result audibly: *"RM 12.50 received from Maybank — payment valid"*
- Indicate result instantly via RGB LED (green = valid, red = invalid, amber = processing)
- Stream an annotated live camera feed over the local network for demo/monitoring
- Run entirely **offline** on a Rock Pi 4C+ with no cloud dependency

---

## Hardware

| Component | Spec | Role |
|---|---|---|
| **SBC** | Rock Pi 4C+ (4GB RAM) | Main compute — runs all inference, OCR, validation, streaming |
| **Camera** | USB webcam, 1080p recommended | Captures customer's phone screen showing the receipt |
| **Speaker** | USB speaker | Announces payment result via TTS and pre-recorded clips |
| **LED** | RGB LED (GPIO) | Green = valid, Red = invalid, Amber = processing |
| **Network** | Ethernet cable (preferred) | Stable connection for live demo stream — avoid hackathon WiFi |
| **Storage** | microSD 32GB+ or NVMe | OS + SQLite database + model weights |
| **Power** | 5V/3A USB-C | Stable supply required — avoid power drops during inference |
| **Cooling** | Heatsink (required) | Prevents thermal throttling under EasyOCR load |

**Camera placement:** Mount at counter height, angled slightly downward toward where customers hold their phone. Ensure consistent lighting — avoid direct sunlight behind the customer (backlight kills OCR quality). A small physical guide frame on the counter helps customers position their phone correctly.

---

## Supported Banks

| Bank | App | Notes |
|---|---|---|
| Maybank | Maybank2u / MAE | Common layout, clear ref number and date |
| BSN | BSN Mobile | Different field arrangement from Maybank |
| Touch 'n Go | TNG eWallet | Transaction ID format differs, green branding |
| DuitNow (generic) | Any DuitNow-enabled bank | Used when specific bank cannot be determined |
| **Unknown** | — | Catch-all class — triggers retry prompt, never a hard accept |

> Adding new banks requires a new bank profile JSON and retraining or extending the classifier. See [Contributing](#contributing--adding-a-new-bank).

---

## System Architecture

The pipeline runs across **three concurrent threads** on the Rock Pi:

```
┌─────────────────────────────────────────────────────────────────┐
│                          Rock Pi 4C+                            │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Thread 1 — Camera Loop (continuous, ~30fps)             │   │
│  │  OpenCV capture → stillness detection → shared buffer   │   │
│  └──────────────────────────┬──────────────────────────────┘   │
│                             │ triggers on stable frame         │
│  ┌──────────────────────────▼──────────────────────────────┐   │
│  │ Thread 2 — Detection & Validation (triggered)           │   │
│  │  TFLite bank classify → OCR → field parse → validate    │   │
│  │  → update shared result state → sleep until next frame  │   │
│  └──────────────────────────┬──────────────────────────────┘   │
│                             │ writes result state              │
│  ┌──────────────────────────▼──────────────────────────────┐   │
│  │ Thread 3 — Stream Server (continuous)                   │   │
│  │  Read shared buffer → annotate frame → MJPEG via Flask  │   │
│  │  http://<rockpi-ip>:5000  — viewable in any browser     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌──────────────┐  ┌─────────────────┐  ┌──────────────────┐  │
│  │  SQLite DB   │  │  bank_profiles/ │  │   config.json    │  │
│  │ receipts.db  │  │  (JSON + temps) │  │ merchant config  │  │
│  └──────────────┘  └─────────────────┘  └──────────────────┘  │
└────────────────────┬──────────────────┬────────────────────────┘
                     │                  │
          ┌──────────▼───┐    ┌─────────▼──────┐
          │  USB Speaker │    │   RGB LED GPIO │
          └──────────────┘    └────────────────┘
```

### Thread responsibilities

**Thread 1 — Camera loop**
- Captures frames at ~30fps via OpenCV
- Detects frame stillness using inter-frame pixel difference
- Writes the sharpest stable frame to the shared buffer
- Triggers Thread 2 when a stable phone screen is detected in frame

**Thread 2 — Detection and validation**
- Runs TFLite bank classifier on the captured frame
- If confidence exceeds threshold (~70%), runs OCR on the same frame
- Extracts fields and runs all validation checks
- Updates shared state: bank name, confidence, verdict, extracted fields
- Returns to sleep until the next stable frame trigger

**Thread 3 — Stream server**
- Continuously reads from the shared frame buffer
- Annotates frames with bank name, confidence %, OCR status, and validation badge
- Serves annotated MJPEG stream via Flask on port 5000
- Accessible from any browser on the same network

---

## Software Stack

| Layer | Tool | Reason |
|---|---|---|
| Camera capture | `opencv-python` | Mature, ARM-compatible, excellent preprocessing |
| Bank classification | TFLite + MobileNetV2 INT8 | Lightweight CNN, fast edge inference, ~80–150ms |
| OCR (primary) | `easyocr` | Handles angled/screen text, mixed Malay+English |
| OCR (fallback) | `tesseract` | Faster on ARM, used when EasyOCR confidence is low |
| Field parsing | Bank-specific regex | Each bank has distinct field formats |
| Fuzzy name match | `rapidfuzz` | Handles OCR errors in receiver name comparison |
| Receipt database | `sqlite3` (stdlib) | Lightweight local storage for used reference numbers |
| Live stream | Flask MJPEG | Zero-config, browser-viewable, easy to annotate |
| Audio — fixed phrases | `pygame` (pre-recorded clips) | Better audio quality for known phrases |
| Audio — dynamic values | `pyttsx3` TTS | Handles variable amounts and reference numbers |
| LED control | `RPi.GPIO` | GPIO control for green/red/amber indicator |
| Optional webhook | `flask` endpoint | Receives MacroDroid HTTP POST from merchant's phone |

---

## Pipeline — Stage by Stage

### Stage 1 — Camera Capture & Stillness Detection

Thread 1 continuously captures frames. Rather than triggering OCR on every frame (expensive), inter-frame difference is used to detect when a phone screen is held still in front of the camera.

```python
def is_still(prev_frame, curr_frame, threshold=0.02):
    diff = cv2.absdiff(prev_frame, curr_frame)
    score = diff.mean() / 255.0
    return score < threshold

# Only trigger Thread 2 when the frame is stable for N consecutive checks
```

**Tips:**
- Target 30fps capture, trigger processing at ~2fps to save CPU
- Detect phone screen presence by looking for a bright, roughly rectangular region in frame
- A small printed guide frame on the counter helps customers position correctly

---

### Stage 2 — Image Preprocessing

Raw camera images need cleanup before OCR can work reliably. Applied in order:

1. **Grayscale conversion** — simplifies OCR input
2. **Adaptive thresholding** — handles uneven lighting across the phone screen (not global thresholding)
3. **Deskew** — straighten the image using Hough line detection if the phone is slightly angled
4. **Unsharp mask** — enhance text edges
5. **CLAHE** — Contrast Limited Adaptive Histogram Equalization for low-contrast screens
6. **Upscale** — 2× if captured resolution is below 1200px wide
7. **Glare suppression** — adaptive thresholding handles most glare; a matte diffuser film on the camera area helps physically

```python
def preprocess(image):
    gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
    clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8))
    enhanced = clahe.apply(gray)
    denoised = cv2.fastNlMeansDenoising(enhanced, h=10)
    _, thresholded = cv2.threshold(
        denoised, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU
    )
    return thresholded
```

---

### Stage 3 — Bank Identification

**Primary method: TFLite MobileNetV2 INT8 classifier**

Template/logo matching was considered and rejected — too sensitive to screen glare, phone brightness variation, angle distortion, and bank app UI updates. A trained model is significantly more robust.

**Input:** Top 30–40% of the receipt image (header region where bank branding is concentrated)
**Output:** Bank label + confidence score (Maybank / BSN / TNG / DuitNow / Unknown)

**Training data plan:**
- 100–200 images per class captured from a real phone screen (not screenshots)
- Vary: distance, angle, ambient lighting, screen brightness, glare level
- Include the `Unknown` class with non-receipt content to prevent overconfident misclassification

**Inference:**
- Input resolution: 224 × 224
- Estimated latency on Rock Pi 4C+: 80–150ms
- Only runs on still frames — not every captured frame

**Secondary signals (used alongside the model):**

| Bank | Primary Brand Color (HSV approx.) |
|---|---|
| Maybank | Yellow — HSV ~(30, 200, 200) |
| Touch 'n Go | Teal/Green — HSV ~(85, 180, 160) |
| BSN | Blue — HSV ~(210, 180, 150) |
| CIMB | Red — HSV ~(0, 200, 180) |
| DuitNow | Purple — HSV ~(270, 150, 160) |

Color profiling acts as a low-cost sanity check to support or override borderline model confidence.

> If model confidence is below 70%, the system prompts the customer to hold steady and retries — it does not hard-reject on low confidence alone.

---

### Stage 4 — OCR Field Extraction

OCR is triggered only after a bank is identified and a still frame is confirmed. Using the bank label, a **bank-specific profile** defines crop zones for each field — dramatically improving accuracy over full-image OCR.

**Fields extracted:**

| Field | Purpose |
|---|---|
| `amount` | How much was paid (e.g., RM 50.00) |
| `datetime` | When the payment was made |
| `receiver_name` | Who received the payment |
| `reference_number` | Unique transaction ID |
| `status` | "Successful", "Berjaya", "Success", etc. |

**OCR pipeline:**

```python
import easyocr
reader = easyocr.Reader(['en', 'ms'])  # preloaded at startup

def extract_fields(image, bank_profile):
    results = {}
    for field, crop_box in bank_profile['ocr_zones'].items():
        cropped = crop(image, crop_box)          # crop to zone
        raw = reader.readtext(cropped, detail=0) # EasyOCR
        text = ' '.join(raw)
        # apply field-specific regex
        match = re.search(bank_profile['patterns'][field], text)
        results[field] = match.group(1) if match else None
    return results
```

**Fallback:** If EasyOCR confidence on a zone is below threshold, Tesseract is used as a secondary pass on that zone. Tesseract is faster and lighter on ARM but less accurate on glare-affected or curved screens.

**Field confidence score:** Calculated as the ratio of successfully extracted fields to expected fields for that bank. If below threshold, the system prompts a retry rather than issuing an immediate rejection.

---

### Stage 5 — Validation & Confidence Scoring

Checks run **in order** — a hard-fail check short-circuits the rest.

#### Check 1 — Duplicate Reference (Hard Fail) ⛔

```
Has this reference number been used before?
```

Queries SQLite before all other checks. The database key is `(bank_id, reference_number)` as a composite — this prevents false positives where two banks happen to use the same reference number format.

```python
def is_duplicate(bank_id, ref_number, db_conn):
    cur = db_conn.execute(
        "SELECT 1 FROM receipts WHERE bank_id = ? AND reference_number = ?",
        (bank_id, ref_number)
    )
    return cur.fetchone() is not None
```

> The `reference_number` column also carries a UNIQUE constraint at the schema level as a database-level safety net.

#### Check 2 — Date and Time Freshness

```
Is the receipt timestamp within the allowed window of right now?
```

```python
from datetime import datetime, timedelta

def check_datetime(receipt_time, tolerance_minutes=10):
    delta = abs((datetime.now() - receipt_time).total_seconds() / 60)
    return delta <= tolerance_minutes
```

Default tolerance: **±10 minutes** (configurable per merchant in `config.json`).

#### Check 3 — Receiver Name Match

```
Does the name on the receipt match the merchant's registered name?
```

Uses fuzzy string matching to handle OCR errors, abbreviations, and character substitutions.

```python
from rapidfuzz import fuzz

def check_receiver(receipt_name, merchant_name, threshold=80):
    score = fuzz.partial_ratio(
        receipt_name.lower().strip(),
        merchant_name.lower().strip()
    )
    return score >= threshold
```

Default match threshold: **80%** (configurable). The merchant can register multiple name variants in `config.json` (e.g., full name, business name, shortened name).

#### Check 4 — Amount Validity

```
Is the payment amount a plausible, parseable number?
```

- Checks OCR output is a valid decimal (not garbage)
- Optionally compares against a fixed expected amount if the merchant configures one
- Weight: Medium

#### Check 5 — Status Field Confirmation

```
Does the receipt show a success status keyword?
```

- Keyword list per bank profile: `["Successful", "Berjaya", "Success", "Approved"]`
- Weight: Medium

#### Confidence Score Aggregation

| Check | Type | Weight |
|---|---|---|
| Duplicate reference | Hard fail | — (exits immediately if duplicate) |
| Date/time freshness | Weighted | 35% |
| Receiver name match | Weighted | 35% |
| Amount valid | Weighted | 15% |
| Status = Successful | Weighted | 15% |

**Verdict thresholds:**

| Score | Verdict | LED | Announcement |
|---|---|---|---|
| ≥ 85% | ✅ PASS | Green | "RM X received from [Bank] — payment valid" |
| 50–84% | ⚠️ WARN | Amber | "Caution — receipt could not be fully verified. Please check." |
| < 50% | ❌ FAIL | Red | "Warning — invalid receipt. Do not accept this payment." |
| Duplicate | ❌ DUPE | Red | "Warning — this receipt has already been used." |
| Low OCR confidence | 🔄 RETRY | Amber (blink) | "Please hold your phone steady." |

---

### Stage 6 — Output — LED + Audio

#### RGB LED (GPIO)

| State | Colour | Condition |
|---|---|---|
| Idle | Off | Waiting for phone to be presented |
| Processing | Amber | System is running OCR or validation |
| Valid | Green | All checks passed |
| Warning | Amber (steady) | Partial confidence — manual check advised |
| Invalid / Duplicate | Red | Hard fail on any critical check |

```python
import RPi.GPIO as GPIO

LED_RED, LED_GREEN, LED_BLUE = 17, 27, 22

def set_led(r, g, b):
    GPIO.output(LED_RED,   GPIO.HIGH if r else GPIO.LOW)
    GPIO.output(LED_GREEN, GPIO.HIGH if g else GPIO.LOW)
    GPIO.output(LED_BLUE,  GPIO.HIGH if b else GPIO.LOW)

set_led(0, 1, 0)  # Green
set_led(1, 0, 0)  # Red
set_led(1, 1, 0)  # Amber
```

#### Audio Announcement

A hybrid approach is used — pre-recorded clips for fixed phrases (better quality), TTS for dynamic values:

**Pre-recorded clips** (`pygame`):
- `"Payment received"`
- `"Payment invalid — please see the cashier"`
- `"Please hold your phone steady"`
- `"from Maybank"` / `"from Touch n Go"` / etc. (per bank)

**pyttsx3 TTS** for dynamic values:
- Amount (e.g., `"RM 12.50"`)
- Reference number tail (e.g., `"reference ending 4821"`)

**Example full announcement:**
> *"RM 12.50 received from Maybank — payment valid."*

Speech rate: ~140 wpm for clarity in a noisy retail environment.

---

### Stage 7 — SQLite Logging

Every scan is logged regardless of verdict — including failed OCR attempts.

**Schema:**

```sql
CREATE TABLE receipts (
    id               INTEGER PRIMARY KEY AUTOINCREMENT,
    scanned_at       DATETIME DEFAULT CURRENT_TIMESTAMP,
    bank_id          TEXT,
    reference_number TEXT,
    amount           REAL,
    receiver_name    TEXT,
    receipt_datetime TEXT,
    verdict          TEXT,         -- PASS / WARN / FAIL / DUPE / RETRY
    confidence_score REAL,
    raw_ocr_text     TEXT,         -- full OCR dump for debugging
    UNIQUE(bank_id, reference_number)
);
```

The composite `UNIQUE(bank_id, reference_number)` constraint enforces the duplicate rule at the database level — a safety net even if the application-level check is somehow bypassed.

---

## Bank Profiles

Each bank profile is a JSON file in `bank_profiles/`. It defines detection signals, OCR crop zones, and regex patterns for that bank's receipt layout.

Crop zones are defined as `[x1%, y1%, x2%, y2%]` relative to image size — so they scale with any resolution.

**Example — `bank_profiles/maybank.json`:**

```json
{
  "bank_id": "maybank",
  "display_name": "Maybank",
  "announce_as": "Maybank",
  "detection": {
    "primary_color_hsv": [30, 200, 200],
    "color_tolerance": 30,
    "logo_template": "templates/maybank_logo.png"
  },
  "ocr_zones": {
    "amount":           [0.30, 0.20, 0.70, 0.35],
    "status":           [0.20, 0.35, 0.80, 0.45],
    "receiver_name":    [0.10, 0.45, 0.90, 0.55],
    "reference_number": [0.10, 0.75, 0.90, 0.85],
    "datetime":         [0.10, 0.85, 0.90, 0.95]
  },
  "patterns": {
    "amount":           "RM\\s?([\\d,]+\\.\\d{2})",
    "reference":        "[A-Z0-9]{10,20}",
    "datetime":         "\\d{2}/\\d{2}/\\d{4}\\s+\\d{2}:\\d{2}",
    "receiver_name":    "(?:To|Kepada)[:\\s]+(.+)"
  },
  "status_keywords": ["Successful", "Berjaya", "Success", "Approved"]
}
```

> Crop zones need to be calibrated per bank using real receipt screenshots. Use `scripts/calibrate_zones.py` — it opens an interactive window where you drag crop boxes over the correct fields.

---

## Fraud Detection Logic

```
Incoming receipt image
         │
         ▼
┌─────────────────────────┐
│  Bank identified?       │── NO (low conf) ──▶  RETRY: "Hold phone steady"
└────────────┬────────────┘
            YES
         │
         ▼
┌─────────────────────────┐
│  OCR fields extracted?  │── NO (low conf) ──▶  RETRY: "Hold phone steady"
└────────────┬────────────┘
            YES
         │
         ▼
┌─────────────────────────┐
│  Reference in SQLite?   │── YES ────────────▶  DUPE FAIL: "Already used"
└────────────┬────────────┘
            NO
         │
         ▼
┌─────────────────────────┐
│  Date/time fresh?       │── NO ─────────────▶  FAIL / WARN
└────────────┬────────────┘
            YES
         │
         ▼
┌─────────────────────────┐
│  Receiver name matches? │── NO ─────────────▶  FAIL
└────────────┬────────────┘
            YES
         │
         ▼
┌─────────────────────────┐
│  Amount valid?          │── NO ─────────────▶  WARN
└────────────┬────────────┘
            YES
         │
         ▼
┌─────────────────────────┐
│  Status = Successful?   │── NO ─────────────▶  WARN
└────────────┬────────────┘
            YES
         │
         ▼
    PASS ✅  →  log to SQLite  →  announce  →  LED green
```

---

## Live Demo Stream

For demonstration, the Rock Pi streams an annotated MJPEG feed accessible from any browser on the same network.

**URL:** `http://<rockpi-ip>:5000`

**Overlay shows:**
- Live camera view of the customer's phone
- Detected bank name and confidence percentage
- OCR field extraction status (which fields were found)
- Validation result badge: Valid / Invalid / Retrying
- Frame timestamp

**Implementation:**

```python
from flask import Flask, Response
import cv2

app = Flask(__name__)

@app.route('/')
def stream():
    return Response(
        generate_frames(),
        mimetype='multipart/x-mixed-replace; boundary=frame'
    )

def generate_frames():
    while True:
        frame = shared_buffer.get_latest()
        annotated = annotate(frame, shared_state)
        _, jpeg = cv2.imencode('.jpg', annotated, [cv2.IMWRITE_JPEG_QUALITY, 72])
        yield (b'--frame\r\nContent-Type: image/jpeg\r\n\r\n'
               + jpeg.tobytes() + b'\r\n')
```

**Hackathon network tip:** Use ethernet rather than WiFi. Hackathon venues have heavily congested WiFi from many simultaneous users. A direct ethernet cable or small switch ensures a stable, lag-free stream for judges.

JPEG quality at 70–75% reduces bandwidth without visible quality loss at demo distances.

---

## Performance Budget

The Rock Pi 4C+ has a quad-core ARM Cortex-A72 at 1.8GHz and 4GB RAM. The pipeline is designed to stay well within its capabilities.

| Component | Est. CPU (1 core) | Est. RAM |
|---|---|---|
| OpenCV frame capture + preprocessing | 15–25% | ~180 MB |
| TFLite bank classification (per inference) | 25–40% spike | ~14 MB |
| EasyOCR (triggered only, not continuous) | 60–80% spike | ~800 MB |
| Flask MJPEG stream | 10–15% | ~50 MB |
| pyttsx3 TTS | < 5% spike | ~30 MB |
| SQLite reads/writes | < 2% | ~5 MB |
| **Total estimated** | **< 100% across 4 cores** | **~1.1 GB** |

**Key optimisations:**
- EasyOCR and TFLite models are both loaded **once at startup** to eliminate cold-start delay during demos
- OCR and TFLite inference never run simultaneously — pipeline is sequential within Thread 2
- Camera runs in a separate thread so the MJPEG stream stays smooth during inference
- Run **headless** (no desktop environment) to free ~300MB RAM
- Set CPU governor to `performance` mode to prevent thermal throttling
- Heatsink is required — EasyOCR sustains high CPU and will throttle without one

```bash
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

---

## Optional — MacroDroid Phone Integration

As a secondary validation layer, the merchant's Android phone can run a **MacroDroid** automation that monitors incoming bank notifications and cross-references them with the receipt being validated on camera.

This provides a two-factor verification: the customer must show a valid receipt **and** a matching bank notification must have arrived on the merchant's device.

### How it works

```
Bank app sends payment notification to merchant's phone
         │
         ▼
MacroDroid detects notification (trigger: app + keyword "received")
         │
         ▼
MacroDroid fires HTTP POST → Rock Pi Flask endpoint (:5050)
         │
         ▼
Rock Pi stores notification (bank, amount, timestamp) temporarily
         │
         ▼
During receipt validation, OCR result is cross-checked against notification
```

### MacroDroid setup

```
Trigger:    Notification Received
App:        Maybank2u (repeat for each bank app)
Contains:   "received" OR "diterima"

Action:     HTTP Request POST
URL:        http://192.168.1.100:5050/notify
Body:       {"raw": "%notification_text%", "timestamp": "%date_time%"}
```

### Flask endpoint on Rock Pi

```python
from flask import Flask, request
from collections import deque
from datetime import datetime

notify_app = Flask(__name__)
recent_notifications = deque(maxlen=20)  # keep last 20 notifications

@notify_app.route('/notify', methods=['POST'])
def receive_notification():
    data = request.json
    data['received_at'] = datetime.now().isoformat()
    recent_notifications.append(data)
    return {'status': 'ok'}
```

> **Requirement:** Merchant's phone and the Rock Pi must be on the same local network (shared hotspot or router). No internet needed.

---

## Configuration

**`config.json`** — main merchant and system configuration:

```json
{
  "merchant": {
    "name": "Ali's Nasi Lemak",
    "registered_name_variants": [
      "Ali Bin Ahmad",
      "Ali Ahmad",
      "ALI'S NASI LEMAK"
    ],
    "bank": "Maybank",
    "account_number_last4": "4821"
  },
  "verification": {
    "time_tolerance_minutes": 10,
    "receiver_match_threshold": 80,
    "bank_confidence_threshold": 70,
    "ocr_field_confidence_threshold": 0.6,
    "pass_threshold": 85,
    "warn_threshold": 50
  },
  "camera": {
    "device_index": 0,
    "resolution": [1920, 1080],
    "fps": 30,
    "stillness_threshold": 0.02,
    "stillness_frames_required": 5
  },
  "audio": {
    "tts_rate_wpm": 140,
    "clips_dir": "audio/clips/",
    "language": "en"
  },
  "gpio": {
    "led_red": 17,
    "led_green": 27,
    "led_blue": 22
  },
  "stream": {
    "port": 5000,
    "jpeg_quality": 72
  },
  "optional_phone_webhook": {
    "enabled": false,
    "port": 5050
  }
}
```

---

## Project Structure

```
receiptguard/
├── main.py                      # Entry point — starts all three threads
├── config.json                  # Merchant and system configuration
├── requirements.txt
│
├── pipeline/
│   ├── __init__.py
│   ├── capture.py               # Thread 1 — camera loop + stillness detection
│   ├── preprocess.py            # Image cleanup before OCR
│   ├── bank_detect.py           # TFLite classifier + color profile fallback
│   ├── ocr.py                   # EasyOCR + Tesseract fallback + field extraction
│   ├── verify.py                # All validation checks + confidence scoring
│   ├── announcer.py             # LED GPIO + audio output (clips + TTS)
│   └── stream.py                # Thread 3 — Flask MJPEG server
│
├── bank_profiles/
│   ├── maybank.json
│   ├── bsn.json
│   ├── tng.json
│   └── duitnow.json
│
├── models/
│   └── bank_classifier.tflite   # Quantised INT8 MobileNetV2
│
├── templates/                   # Logo crops for color-profile fallback
│   ├── maybank_logo.png
│   ├── tng_logo.png
│   └── bsn_logo.png
│
├── audio/
│   └── clips/                   # Pre-recorded announcement clips
│       ├── payment_received.wav
│       ├── payment_invalid.wav
│       ├── hold_steady.wav
│       ├── from_maybank.wav
│       └── from_tng.wav
│
├── db/
│   └── receipts.db              # SQLite database (auto-created on first run)
│
├── scripts/
│   ├── calibrate_zones.py       # Interactive tool to tune OCR crop zones
│   ├── collect_training_data.py # Helper to capture and label training images
│   └── test_receipt.py          # Test a single image offline (no camera needed)
│
└── logs/
    └── app.log
```

---

## Setup & Installation

### 1. OS Setup (Rock Pi 4C+)

```bash
# Flash Ubuntu 22.04 / Armbian to SD card, boot, SSH in
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip python3-venv espeak-ng \
     bluetooth pulseaudio pulseaudio-module-bluetooth \
     tesseract-ocr tesseract-ocr-msa -y

# Set CPU to performance mode
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

### 2. Clone and Install

```bash
git clone https://github.com/yourname/receiptguard.git
cd receiptguard
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**`requirements.txt`:**
```
opencv-python==4.9.0.80
easyocr==1.7.1
numpy==1.26.4
rapidfuzz==3.6.1
flask==3.0.0
pyttsx3==2.90
pygame==2.5.2
RPi.GPIO==0.7.1
tflite-runtime==2.14.0
```

### 3. Configure

Edit `config.json` with your merchant name, bank, and camera index.

### 4. Calibrate Bank OCR Zones

Run the calibration script with a sample receipt photo to set crop zones for each bank:

```bash
python scripts/calibrate_zones.py --image sample_maybank.jpg --bank maybank
```

This opens an interactive OpenCV window where you drag crop boxes over each field. Zones are saved back to the bank profile JSON.

### 5. Connect Bluetooth Speaker (if using)

```bash
bluetoothctl
> scan on
> pair AA:BB:CC:DD:EE:FF
> connect AA:BB:CC:DD:EE:FF
> trust AA:BB:CC:DD:EE:FF
```

### 6. Run

```bash
python main.py
```

**Run as a background service on boot:**

```bash
sudo cp receiptguard.service /etc/systemd/system/
sudo systemctl enable receiptguard
sudo systemctl start receiptguard
```

---

## Development Priorities

Given hackathon time constraints, the recommended build order:

| Priority | Task | Notes |
|---|---|---|
| 1 | Camera capture + stillness detection | OpenCV baseline, establishes Thread 1 |
| 2 | Flask MJPEG stream | Establishes demo capability early — judges can see progress |
| 3 | Image preprocessing pipeline | Required before OCR is useful |
| 4 | TFLite bank classifier | Train model, deploy, test on device |
| 5 | OCR integration + regex field extraction | Start with one bank (Maybank) |
| 6 | SQLite duplicate check | Core anti-fraud feature |
| 7 | Confidence scoring + verdict logic | Ties all checks together |
| 8 | LED GPIO control | Fast to add, high visual impact for demo |
| 9 | Audio announcement | TTS first, add pre-recorded clips after |
| 10 | MacroDroid webhook | Only if time permits |

---

## Risk Register

| Risk | Likelihood | Mitigation |
|---|---|---|
| Screen glare causing poor OCR | High | Adaptive thresholding, retry prompt, physical guide frame, matte diffuser |
| EasyOCR too slow on device | Medium | Pre-load at startup; fall back to Tesseract per field; process only still frames |
| WiFi congestion killing demo stream | Medium | Use ethernet; bring your own cable and small switch |
| Thermal throttling under EasyOCR load | Medium | Attach heatsink; set `performance` CPU governor |
| TFLite model underfitting on real screens | Medium | Collect diverse training images; include glare/angle/brightness variation |
| Bank app UI update breaking OCR zones | Low | Use flexible regex; don't require all fields to pass; recalibrate zones |
| Duplicate ref numbers across different banks | Low | Key SQLite on `(bank_id, reference_number)` composite — not ref alone |
| False rejection from OCR name misread | Low | Fuzzy matching with 80% threshold tolerates OCR character errors |

---

## Roadmap

| Version | Features |
|---|---|
| **v0.1** | Camera capture · stillness detection · Flask stream |
| **v0.2** | Image preprocessing · Maybank OCR profile · field extraction |
| **v0.3** | SQLite duplicate check · confidence scoring · LED + audio output |
| **v0.4** | BSN + TNG bank profiles · TFLite bank classifier |
| **v0.5** | Fuzzy receiver name match · MacroDroid webhook |
| **v1.0** | All supported banks · full risk register mitigations · calibration tooling |
| **v1.1** | Optional web dashboard for merchant transaction history |

---

## Contributing — Adding a New Bank

1. Collect at least 50 real receipt screenshots from that bank (captured from a phone screen, not digital screenshots — use the camera)
2. Run `python scripts/collect_training_data.py --bank yourbank` to label and store images
3. Run `python scripts/calibrate_zones.py --bank yourbank --image sample.jpg` to define OCR crop zones
4. Add the resulting JSON to `bank_profiles/yourbank.json`
5. Add a logo crop to `templates/yourbank_logo.png`
6. Retrain or fine-tune the TFLite classifier with the new class
7. Test end-to-end: `python scripts/test_receipt.py --bank yourbank --image test.jpg`
8. Submit a PR with the profile JSON, logo template, and sample images (blur any personal info)

---

*Built for street merchants. Runs offline. No cloud. No subscription. Speaks aloud.*
