# Functional Prototype Development Direction
> **Goal:** Ship a working, end-to-end **functional prototype** that streams real-world data from our wearable hardware to a **web dashboard** with **real-time charts**.
> **Route:** **Android as gateway → Firebase cloud → Browser (web) with in-browser processing & charts.**

---
## 0) Full Project Flow (End-to-End Summary)

From hardware sensors → to cloud → to live charts on the web:

* Hardware Sensors & MCU

Heart rate & SpO₂ (MAX30102), steps & acceleration (ADXL345), temperature (DS18B20), GPS, RTC, buttons.

The microcontroller collects and formats these signals into simple text lines (ending with \r\n).

* Bluetooth Transmission (HC-05)

Data is sent wirelessly using Classic Bluetooth SPP.

Each line contains a timestamp and sensor readings (e.g., BPM, steps, temperature).

* Android Gateway App

Connects to HC-05 with BluetoothSocket.

Reads the byte stream, splits messages, validates data.

Uploads parsed results (1 Hz) to Firebase Firestore.

Handles reconnects and offline caching automatically.

* Firebase Cloud

Firestore stores raw samples in a structured collection.

Authentication (start with anonymous login) ensures each user only sees their own data.

Optional Cloud Functions can later calculate sessions or aggregated results.

* Web Dashboard (Browser)

A web page subscribes to Firestore in real time.

In the browser we do lightweight data processing:

Resampling, smoothing, cadence calculation.

Heart rate zone classification & a simple effort score.

Charts (Chart.js/Recharts) display heart rate & cadence trends live.

* Future Extensions

Add session management (start/stop workout).

Cloud Functions for unified scoring logic.

Historical charts and weekly reports.

## 1) System Overview (hardware → web)

```
Sensors (MAX30102 HR & SpO2, DS18B20 Temp, ADXL345 Accel, GPS, DS1302 RTC)
        ↓  (MCU packages readings; newline-delimited records)
HC-05 (Classic Bluetooth SPP, 9600–38400 bps)
        ↓  (RFCOMM byte stream)
Android Gateway App (parse → throttle → upload)
        ↓  (Auth + HTTPS)
Firebase (Auth, Firestore, Hosting)
        ↓  (Realtime subscription)
Web Client (HTML/JS/React) → calculate cadence/score → Chart.js/Recharts
```

**Why this route?**

* HC-05 is **Classic Bluetooth (SPP)**, not BLE; browsers can’t talk to it directly.
* Android already reads stable SPP frames; we only add **cloud upload**.
* Web does **lightweight processing (smoothing/segmentation/scoring)** for fast iteration.

---

## 2) Hardware Data (what we send)

<img width="1269" height="597" alt="图片" src="https://github.com/user-attachments/assets/da35c7e7-7f0e-4f33-926b-10a349cb9e9d" />

* **MAX30102**: heart rate (BPM), SpO₂ (optional for later).
* **ADXL345**: acceleration (for future running dynamics); in v1 we derive **step cadence** from step counter deltas.
* **DS18B20**: temperature (°C).
* **GPS**: latitude/longitude.
* **DS1302**: time base on device (we’ll primarily trust the **phone timestamp** on upload).
* **HC-05**: transports newline-terminated text frames to the phone.

**Frame design (v1, newline `\r\n`)**

```
TS=1737571200123,BPM=78,STEPS=2531,TEMP_C=36.6,LAT=-27.497,LON=153.013
```

> Keep it **flat and explicit**. One line = one point. MCU can keep sending at 1–5 Hz.

---

## 3) Android Gateway (what the app does)

**Responsibilities**

1. Connect to **HC-05** via `BluetoothSocket` (RFCOMM, UUID `00001101-0000-1000-8000-00805F9B34FB`).
2. Read the **byte stream**, **buffer**, and **split by `\r\n`** (handles sticky/partial packets).
3. **Parse → validate → throttle** (e.g., 1 point/sec) to reduce writes & cost.
4. **Upload to Firebase Firestore** with user/device IDs.
5. **Resilience**: cancel discovery before connect, auto-reconnect, offline cache (Firestore SDK has local cache & retry).

**Firestore document (Android writes)**

```
/users/{uid}/devices/{deviceId}/samples/{autoId}
{
  ts: 1737571200123,      // phone timestamp (ms)
  bpm: 78,
  steps: 2531,
  temp_c: 36.6,
  lat: -27.497,           // optional early on
  lon: 153.013,           // optional early on
  raw: "TS=...,BPM=...,STEPS=..." // for debugging
}
```

**Auth**: start with **Anonymous** login (zero friction).
**Device ID**: MAC suffix or a static label you configure in the app.

---

## 4) Firebase Cloud (what we configure)

* **Authentication**: enable **Anonymous** (can switch to email later).
* **Cloud Firestore**: default mode; region close to target users.
* **Security Rules** (v1)

  * Only authenticated users can read/write.
  * A user can only access their `/users/{uid}/...` subtree.
* **(Optional later)**: Hosting for the web dashboard.

> We’ll keep everything in Firestore first. When algorithms stabilize, we can add **Cloud Functions** to compute and persist derived series & session summaries.

---

## 5) Web Client (browser-side processing & charts)

**Tech options**

* Minimal: **HTML + vanilla JS** + Firebase Web SDK + **Chart.js**.
* Team-scale: **React** + Vite + **Recharts** (or Chart.js) + simple component structure.

**Live data flow**

1. Web subscribes to `/samples` with `orderBy("ts","desc").limit(N)` for a rolling window.
2. In the browser we run a small **pipeline**:

   * **Sort by time** (defensive).
   * **Resample** to 1 Hz (fill gaps, drop bursts).
   * **Smooth** with moving average (e.g., 5-point).
   * **Derive cadence**: `cadence = (Δsteps / Δtime_sec) × 60` (spm).
   * **Score** (v1 heuristic):
     `score = w1 * zHR + w2 * normCadence`, where `zHR` is HR zone index (1–5).
3. Render **line charts** (BPM & cadence) and **summary cards** (current BPM, cadence, score).

**Why in the browser?**

* **Fast iteration** on formulas with zero backend changes.
* When stable, migrate to Cloud Functions to get a single source of truth.

---

## 6) Data Model & Naming (keep it boring)

* **Collections**

  * Raw points: `/users/{uid}/devices/{deviceId}/samples/{autoId}`
  * (Later) Sessions: `/users/{uid}/devices/{deviceId}/sessions/{sid}`
  * (Later) Derived series: `/.../sessions/{sid}/timeseries/{autoId}`

* **Required fields (v1)**

  * `ts` (number, ms since epoch)
  * `bpm` (int)
  * `steps` (int, monotonically non-decreasing)
  * Optional: `temp_c`, `lat`, `lon`, `raw`

* **Indexes**

  * Composite index on `(deviceId, ts desc)` if we query across devices (later).
  * For per-device feeds, single-field `ts` is enough.

---

## 7) Privacy & Safety

* Store **only what we need** (GPS optional early).
* Show a consent note in the app; add a “clear my data” button (later).
* Secure rules: user can only read/write their own subtree.

---


