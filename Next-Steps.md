# Functional Prototype Development Direction

> **Goal:** Ship a working, end-to-end **functional prototype** that streams real-world data from our wearable hardware to a **web dashboard** with **real-time charts**.
> **Route:** **Android as gateway → Firebase cloud → Browser (web) with in-browser processing & charts.**

---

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

From the schematic & block diagram:

* **MAX30102**: heart rate (BPM), SpO₂ (optional for later).
* **ADXL345**: acceleration (for future running dynamics); in v1 we derive **step cadence** from step counter deltas.
* **DS18B20**: temperature (°C).
* **GPS**: latitude/longitude (optional in early web view).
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

## 7) Algorithms (browser-side v1)

* **Smoothing**: moving average window = **5 pts** (≈5 s at 1 Hz).
* **Resampling**: 1 Hz grid, linear interpolation when gaps < 3 s; ignore larger gaps.
* **Cadence (spm)**: `((steps[i] - steps[i-1]) / Δt_sec) * 60`, clamp to `[0, 220]`.
* **HR zones** (example; replace with team’s table):

  * Z1: <60% HRmax, Z2: 60–70%, Z3: 70–80%, Z4: 80–90%, Z5: >90%.
* **Score (0–100)** (simple baseline):

  ```
  score = 20*Z + 0.3*min(cadence,180)    // tune later
  ```
* **Outliers**: drop BPM < 30 or > 220; negative step deltas.

> These defaults are only to get charts moving. We will tune with real runs.

---

## 8) Milestones & Deliverables

**M1 — Cloud & Upload (Day 1–2)**

* Firebase project, Auth(Anonymous), Firestore set up.
* Android: write `samples` on each parsed frame (1 Hz throttle).
* **Deliverable**: see live documents in Firestore console.

**M2 — Live Web Feed (Day 2–3)**

* Minimal web page subscribes to latest `N` seconds.
* Show current BPM/steps; render **BPM line chart**.
* **Deliverable**: a single HTML file works locally.

**M3 — Processing & Dual Charts (Day 3–4)**

* Implement browser pipeline: resample, smooth, cadence, score.
* Add **Cadence chart** + **Score card** (updates in realtime).
* **Deliverable**: demo with recorded or live device.

**M4 — Sessions & History (Day 5+)**

* Add “Start/Stop” session in the Android app (or auto-segment).
* Web: date/time picker, fetch historical window, overlay laps/zones.
* **Deliverable**: basic history view with pagination.

**M5 — Hardening (ongoing)**

* Error states, reconnect, offline cache, input sanitization.
* Firestore rules tightened; optional Hosting deploy.

---

## 9) Testing & QA

* **Sim mode**: Android can replay a CSV to Firestore to test charts without hardware.
* **HIL** (hardware-in-the-loop): 10–20 min run, verify:

  * No app crashes; reconnect works; upload gap < 3 s on stable network.
  * Web latency (device → chart) typically **< 1–2 s**.
* **Acceptance**:

  * Charts update live; score monotonic under steady effort; no wild spikes after smoothing.

---

## 10) Privacy & Safety

* Store **only what we need** (GPS optional early).
* Show a consent note in the app; add a “clear my data” button (later).
* Secure rules: user can only read/write their own subtree.

---

## 11) Risks & Mitigations

* **iOS cannot connect to HC-05 SPP** → keep Android as the gateway; consider BLE in future hardware revisions.
* **Network loss** → Firestore SDK offline cache + retry; Android side keeps a ring buffer.
* **Write cost** → throttle to 1 Hz; batch writes if needed; consider derived-only writes later.
* **Formula churn** → keep computation in the **browser** until stable; then migrate to **Cloud Functions**.

---

## 12) What we need from the team (to start)

* **One sample line** from the MCU (real payload), and the **intended frame rate**.
* Decision on **deviceId** format.
* HR zone table & initial **scoring heuristic** (or accept v1 defaults).

---

## 13) Definition of Done (for the functional prototype)

* Wearing the device and opening the Android app produces **live points** in Firestore.
* Opening the web page shows **BPM & cadence charts** updating in real time (<2 s).
* A **score** number updates each second and roughly matches perceived effort.
* Firestore security rules prevent cross-user access.

---

## 14) Appendix — Code touch points (high level)

**Android (where to upload)**
Hook **after** you parse a full line, e.g. in your `handleMessage(...)`:

```java
// pseudo:
Parsed p = parseLine(line);
if (shouldUploadNow(p.ts)) {
  firestore.collection("users").document(uid)
    .collection("devices").document(deviceId)
    .collection("samples").add(p.toMap());
}
```

**Web (subscribe & compute)**

```js
// pseudo:
const q = query(samplesRef, orderBy("ts","desc"), limit(300)); // last 5 min @1Hz
onSnapshot(q, snap => {
  const raw = snap.docs.map(d => d.data()).sort((a,b) => a.ts - b.ts);
  const series = process(raw);           // resample, smooth, cadence, score
  drawCharts(series);                    // Chart.js / Recharts
  updateCards(series.at(-1));
});
```


