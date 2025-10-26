**Running Buddy Matching App** — help runners quickly find a compatible running partner nearby and actually stick to their runs.

***
Our team has 5 memebers: Peilin Li, JingYing GU,Zhuoyang Pei, Zhuoding Liu and Hongbiao Ye

We through surveys, observation, our personal experience and experience to discover the problem that people cannot consist working out because they lack of a buddy to work out with. In order to resolve this issue, we design this app call "Running buddy" which is easily to remember.
[Survey 1](https://docs.google.com/forms/d/e/1FAIpQLSdkv3I6Mkx42tUR74EQAJNtOem5tylKSvO2LjmjiF7Bk0UrHA/viewform)
[Survey 2](https://docs.google.com/forms/d/e/1FAIpQLSckEEyK6J2TjCyUAZEo58n3b8iEA69hy7Y1mA3ktKIkEDcJew/viewform)

**In the early Proposal Phase**, we defined our project scope, team charter, and respective strengths:

(Hongbiao Ye): Introduced the overall vision, objectives and collecting each members' ambitions and weekness, drafted the team charter, and emphasizing the aim of improving exercise motivation through social support.

(Zhuoyang Pei): Focused on the technical aspects, considering the use of microcontrollers and sensor technology to achieve our feature with mobile and social technologies.

(Zhuoding Liu): Outlined the opportunities for scheduling design, focusing on how to coordinate time and location between users in a simple, low-friction way.

(Jingying Gu): Targeting our target users and analysis their habbit, need and even value, and considering our project in various scenarios. 

(Peilin Li): Taking over to research method based on the couse slide, and clearly define our discovery object and expected delivery.
At last, in charge of summarying our project proceed at the end of persentation.
***
**WEEK 9 PRESENTATION**

***
**Peilin Li**:Focusing on login page and homepage, combining the surveys to design a map which can display the location of nearby runners.
***

**JingYing Gu**: In charge of Runner list page. According to our survey, we discover that individuals' running level are different 
dramatically, Therefore we plan to tag a label base on personal running rate which is convenient for users to match various level runners they want.
***

**Zhuoyang pei**: Focus on running detail page. Designing personal detail for each users which demostrate users' running speed rate and running frequency for other users to provide a clear personal profile for other users. Further more, peiyang also concentrated to physical technologies and planning to use integrating microcontroller and various sensors to achieve the feature like real-time location and nearby users matching.
***

**Zhuoding Liu**: In charge of running schedual page, desgining time picker, location selector for users to set up their running schedual with their running buddys.
***

**Hongbiao Ye**: led and collect ideas from teammates to make our survey (totally received 74 completed surveys), after collaborating with all team members to collect feedback, providing data for team members to analysis is there any issue? and how can we deal with these issues. Moreover, designing final confirmation page and link all the page smoothly and coordinating team's presentation.
***

## Research

Our research aimed to understand why many people struggle to stick with their exercise routines. We conducted an online survey to understand people's running habits, preferred running distances, and factors influencing exercise consistency. A total of **74 valid responses** were collected across two rounds of surveys. The results showed that **55%** of participants typically run **3–5 kilometers**, while **72%** reported difficulty maintaining a regular exercise routine.

Of these, **49%** admitted to reducing their running mileage due to a lack of a running partner, while **61%** stated that having a running partner would help them maintain a more consistent running routine. Furthermore, the majority of respondents preferred **one-on-one matching (82%)** and supported **automatic matching based on pace and distance (89%)**, which directly influenced the design of our prototype.

These results suggest that **social support plays a key role** in maintaining exercise motivation and behavior persistence. Previous studies have also shown that **group activities or social incentives** can significantly enhance exercise participation and positive experiences. For example, **Davis, MacCarron, and Cohen (2021)** found that people who exercised with others reported higher motivation and longer activity duration than those who exercised alone. Similarly, recent research on adolescent fitness behavior suggests that **peer support and resilience** can enhance persistence, especially among younger users.

Based on these insights, our design direction focused on **social connection and shared goals**. Thus, *Running Buddy* was developed as a social running platform where users can find nearby buddies, join community runs, and stay motivated through interaction and accountability.

---

# 1) Page Logic / Module Structure (Detailed)

This section maps the **end-to-end prototype** to concrete modules and pages across the **Web PWA**, **Android Bluetooth gateway**, and the **STM32 simulator**.

---

## A. Web PWA (folder: `Running Buddy HTML/`)

### A1. Routes / Pages

1. **`login.html` — Auth & First-Run Setup**

   * **Permissions:** prompts for *Location* after login (deferred ask).
   * **Inputs:** email/anonymous login; optional basic profile (pace band, weekly frequency).
   * **Transitions:** → `index.html` on success.

2. **`index.html` — Home (Map + Discovery)**

   * **Modules:**

     * **Map Panel** (nearby avatars; radius slider).
     * **Context Chips** (time window, pace band).
     * **Header Actions:** *Connect Wearable* (Web UI only), *Notifications*, *Profile*.
   * **Data:** Firestore subscription to nearby users + recommended list.
   * **Transitions:**

     * Tap avatar → `profile.html?uid=...`
     * Tap “Recommended” → `match.html?seed=reco`

3. **`profile.html` — Runner Profile**

   * **Sections:** overview (pace band, weekly frequency), recent runs, shared goals.
   * **CTA:** **Start Match** (→ `match.html?targetUid=...`) or **Message/Back**.
   * **Edge:** shows “last online / location approx.”

4. **`match.html` — Matching & Invitation**

   * **Inputs:** target user, preferred pace band, distance (km), free time window.
   * **Logic:** recommend score = *pace proximity* + *geo distance* + *time overlap*.
   * **Actions:** **Invite** → writes a `pending` invite; the target gets a push entry in `notifications.html`.
   * **Transitions:** on **Accept**, both users → `schedule.html?sid=...`.

5. **`schedule.html` — Session Setup**

   * **Inputs (both sides):** exact **time**, **start location**, **planned distance**.
   * **State:** shows “waiting list / lobby” until time; both clients confirm to **lock** the plan.
   * **Transitions:** at start time, state machine flips to `READY` → redirects to `shared-goal.html?sid=...`.

6. **`shared-goal.html` — Synchronized Session**

   * **Session Script:** `READY → COUNTDOWN → ACTIVE → COMPLETE`.
   * **Panels:**

     * **Live Stats** (HR, cadence, steps; Chart.js/Recharts).
     * **Shared Goal** (calorie target & progress).
     * **Peer Mirror** (partner’s progress summary).
   * **Events:** device completion → mark `complete=true`; when both complete → show **Shared Completion Card**.

7. **`notifications.html` — Invites & Status**

   * **List:** pending invites, accepted sessions, schedule reminders.
   * **Actions:** Accept/Decline → updates invite; *View Details* → `schedule.html` or `match.html`.

8. **`demo.html` — Wearable Simulator (Web demo)**

   * **Toggles:** start sensors, pick mock HR/steps curves, send frames.
   * **Purpose:** lets us run the web client without real hardware.

> **Shared assets**: `assets/`, `css/`, `js/`, `pwa_files/` (manifest/service worker).
> **Startup helpers**: `start_pwa.sh` or any static server.

---

### A2. Core JS Modules (typical responsibilities)

* **Auth Module**: anonymous/email login; stores `uid`; manages token refresh.
* **Geo/Context Module**: asks location, caches coordinates + time window, computes distance to peers.
* **Match Engine**: computes recommendation score; filters by pace band & window.
* **Session Store**: subscribes to `/sessions/{sid}` (state, start time, goal); emits UI events.
* **Charts Module**: HR/cadence smoothing, segmentation, simple effort score.
* **Notifications Client**: reads `/invites` & `/notifications` collections; updates badges.

---

## B. Android Bluetooth App (folder: `Running Buddy bluetooth app/`)

> Bridges **HC-05 (Classic BT SPP)** to the cloud; keeps the session resilient on mobile.

### B1. App Modules (under `app/`)

1. **BT Permission & Discovery**

   * Requests Bluetooth + location (as required by Android).
   * Cancels discovery before connecting (reduces RFCOMM failures).

2. **Connection Manager**

   * Opens `BluetoothSocket` with RFCOMM UUID `00001101-0000-1000-8000-00805F9B34FB`.
   * Auto-reconnect on drop; exposes `Connected/Disconnected` state.

3. **Stream Reader & Parser**

   * Reads bytes, buffers, **splits by `\r\n`**, handles sticky/partial frames.
   * Parses key–value pairs (`TS=...,BPM=...,STEPS=...`).
   * **Throttle** to ~1 Hz for efficiency.

4. **Auth & Identity**

   * **Firebase Auth** (anonymous by default).
   * `deviceId` set from HC-05 MAC suffix or app setting.

5. **Uploader (Firestore)**

   * Writes to `/users/{uid}/devices/{deviceId}/samples/{autoId}`
   * Payload: `{ ts, bpm, steps, temp_c, lat, lon, raw }`
   * **Offline cache** & retry via Firestore SDK.

6. **Foreground Service** *(optional for demo)*

   * Keeps stream active when app backgrounded; posts status notification.

7. **Build & Tools**

   * `build.gradle`, `gradle.properties`, wrappers; `build_and_install.bat` for Windows install.

---

## C. STM32 Wearable Simulator (folder: `Running Buddy simulator/`)

> Emulates an embedded node that packages sensor readings and streams **newline-terminated frames** to HC-05.

### C1. Code Layers

* **`CMSIS/`**: MCU core support.
* **`Driver/`**: sensor drivers (MAX30102, ADXL345, DS18B20, GPS UART, DS1302 RTC).
* **`Libraries/`**: shared HAL/utility.
* **`System/`**: clock, IRQ, board init, serial config (9600–38400 bps).
* **`User/`**: main loop, **frame builder**, TX over UART → HC-05.
* **`Output/`**: build artifacts.

### C2. Frame Format (v1)

```
TS=1737571200123,BPM=78,STEPS=2531,TEMP_C=36.6,LAT=-27.497,LON=153.013\r\n
```

* Flat, explicit, **1 line = 1 sample**, stream at **1–5 Hz**.

---

## D. Cross-Module Data & States

### D1. Collections / Documents (Firestore)

* **Users**: `/users/{uid}` basic profile (pace band, frequency).
* **Samples**: `/users/{uid}/devices/{deviceId}/samples/{autoId}` (Android writes).
* **Invites**: `/invites/{inviteId}` `{ fromUid, toUid, status }`.
* **Sessions**: `/sessions/{sid}` `{ members[], startAt, place, distance, state }`.

  * **State machine**: `PENDING → READY → COUNTDOWN → ACTIVE → COMPLETE`.
* **Notifications**: `/notifications/{uid}/{autoId}` lightweight events.

### D2. Permission & First-Run Flow

1. Login → request **Location** on `index.html`.
2. (Optional) Connect wearable in web UI for demo; real data primarily via Android gateway.
3. If invite received: `notifications.html` → accept → `schedule.html`.

---

## E. Primary User Flows (end to end)

1. **Discovery → Match**
   `login` → `index` (allow location) → pick avatar / use **Recommended** → `profile` → **Start Match** → `match` → **Invite**.

2. **Invite → Schedule → Run**
   Target opens `notifications` → **Accept** → both to `schedule` (confirm time/place/distance) → **lobby** → `shared-goal` (countdown → active).

3. **Run → Completion**
   Android uploads live samples → Web charts update in real time → both **Complete** → shared completion card appears in `profile`/history.

---

## F. Error / Edge States

* **BT connect fail (Android):** retry with backoff, ensure discovery stopped, show reconnect toast.
* **No GPS / Location denied (Web):** fall back to manual distance filter; recommendations degrade gracefully.
* **Invite expired:** auto-close with reason; suggest sending a new invite.
* **Asymmetric completion:** one side timed out → session marks “completed (peer pending)” and allows manual close.

---

## G. “Where to look in the repo?”

* **Web pages & UI logic:** `Running Buddy HTML/{*.html, js/, css/, assets/, pwa_files/}`
* **Android gateway (HC-05 → Firebase):** `Running Buddy bluetooth app/app/`
* **Embedded simulator (sensors → HC-05 frames):** `Running Buddy simulator/{Driver/, User/, System/}`
* **Docs & artifacts:** root `README.md`, `Poster.pdf`, `Information sheet.pdf`, `Research paper/`, `Interview/`

---

**Result:** The system ties **STM32 sensor frames** → **Android SPP gateway** → **Firebase realtime** → **Web PWA** that delivers **social matching** and **mobile, location-aware** shared runs, with clear page-level responsibilities and recoverable states.

## 2) Technical Architecture

### 2.1 System Overview (hardware → web)

```
Sensors
(MAX30102 HR/SpO2, DS18B20 Temp, ADXL345 Accel, GPS, DS1302 RTC)
        ↓  MCU packages newline-delimited readings
HC-05 (Classic BT SPP @ 9600–38400 bps)
        ↓  RFCOMM byte stream
Android Gateway App
   parse → validate → throttle → upload
        ↓  Auth + HTTPS
Firebase (Auth, Firestore, Hosting)
        ↓  realtime subscription
Web Client (HTML/JS/React)
   cadence/score → Chart.js/Recharts
```

**Why this route**

* **HC-05 is Classic BT (SPP), not BLE** → browsers can’t talk to it directly.
* **Android** already supports stable SPP via `BluetoothSocket` → we add a thin **gateway** that uploads to cloud.
* **Web** (React) does **lightweight processing** (smoothing/segmentation/scoring) for fast iteration and easier A/B changes.

---

### 2.2 Hardware Data (what we send)

**Sensors & roles**
<img width="1269" height="597" alt="492351273-da35c7e7-7f0e-4f33-926b-10a349cb9e9d" src="https://github.com/user-attachments/assets/fcd6cbbe-1f36-4698-b99f-1cf421fc904e" />

* **MAX30102**: heart rate (BPM); SpO₂ reserved for future builds.
* **ADXL345**: acceleration; in v1 we derive **step cadence** from step counter deltas.
* **DS18B20**: temperature (°C).
* **GPS**: latitude/longitude (context for matching + map).
* **DS1302**: on-device time base (primary timestamp is the phone on upload).
* **HC-05**: transports **newline-terminated** text frames to the phone.

**Frame design (v1; newline `\r\n`)**

```
TS=1737571200123,BPM=78,STEPS=2531,TEMP_C=36.6,LAT=-27.497,LON=153.013\r\n
```

Guidelines: **flat & explicit**, one line = one sample, MCU can stream at **1–5 Hz**.

---

### 2.3 Android Gateway (what the app does)

**Responsibilities**

* Connect to HC-05 using `BluetoothSocket` (RFCOMM, UUID `00001101-0000-1000-8000-00805F9B34FB`).
* Read byte stream → buffer → **split by `\r\n`** (handles sticky/partial packets).
* **Parse → validate → throttle** (e.g., 1 point/sec) to reduce writes and cost.
* Upload to **Firebase Firestore** with `userId` / `deviceId`.
* Resilience: cancel discovery before connect, auto-reconnect, and rely on **Firestore SDK local cache & retry**.

**Auth & identity**

* Start with **Anonymous Auth** (zero friction).
* `deviceId` = HC-05 MAC suffix or configured label.

**Firestore document (Android writes)**

```
/users/{uid}/devices/{deviceId}/samples/{autoId}
{
  ts: 1737571200123,        // phone timestamp (ms)
  bpm: 78,
  steps: 2531,
  temp_c: 36.6,
  lat: -27.497,             // optional in early tests
  lon: 153.013,             // optional in early tests
  raw: "TS=...,BPM=...,STEPS=..."  // debug-friendly
}
```

---

### 2.4 Web Client (processing & UI)

* **Stack**: HTML/JS/React (hosted on Firebase Hosting).
* **Realtime**: subscribe to Firestore documents for the current session.
* **Derived metrics**:

  * **Cadence** from step deltas and timestamps.
  * **Effort score** combining HR zones + cadence stability (simple weighted model in v1).
* **Charts**: **Chart.js/Recharts** for HR/cadence overlays and goal progress.
* **Session script**: countdown → target calories → live ticker → completion event.

---

### 2.5 Matching, Invites, and Sync

* **Matching inputs**: pace band, distance willing to travel (map radius), and overlapping **free time window**.
* **Recommendation** ranks candidates by **pace proximity + geographic distance + time overlap**.
* **Invite flow**: creator sends invite → target receives **notification** → accept/decline → both move to `schedule.html`.
* **Synchronization**: at session start, both clients subscribe to the same **session doc**; state machine broadcasts:

  * `READY → COUNTDOWN → ACTIVE → COMPLETE`.
* **Completion**: each side posts `complete=true` with final stats; serverless rule aggregates and emits the **shared completion card**.

---

## 3) How We Express **Social** & **Mobile**

### Social

* **Partner discovery** on a **map** (avatars) encourages **serendipity** and local community.
* **Mutual consent** via invitations (respectful social contract).
* **Shared goals** (e.g., calorie target) and a **shared completion card** create **reciprocity** and lightweight celebration.
* **Real-time co-presence** through mirrored charts and progress bars maintains **accountability** during the run.
* **Profile transparency** (pace band, weekly frequency, goals) reduces mismatch and supports trust.

### Mobile

* **Location permission** drives nearby discovery and context-aware matching.
* **Edge link** via **Android + HC-05** bridges low-cost wearables and the web.
* **Installable PWA**: quick access, works across devices, and supports offline caching for UI shells.
* **Push-style notifications** (invite/accept/status) keep users in the loop.
* **Responsive UI** for phones; sessions continue with screen locked or minimized thanks to Android gateway’s background retry and Firestore buffering.

---

## Notes & Limitations (for transparency)

* HC-05 (Classic BT) requires the **Android gateway**; direct in-browser access is not possible.
* Initial Firestore rules keep data scoped to each user/session; future work adds stronger sharing controls and GDPR-style data export.
* SpO₂ and running-dynamics features are **scaffolded** in the data model but simplified in v1 visuals.

---

### TL;DR

A lightweight, **sensor → Android gateway → Firebase → React web** pipeline lets us iterate quickly on social matching and real-time shared goals, while still demonstrating a credible end-to-end system that merges **wearables**, **mobile context**, and **social motivation**.

## References  

Davis, O., MacCarron, P., & Cohen, S. (2021). *Social support and shared experiences in physical activity: Enhancing motivation and participation.* PLOS ONE, 16(4), e0250412. https://doi.org/10.1371/journal.pone.0250412  

Burke, S. M., Carron, A. V., Eys, M. A., Ntoumanis, N., & Estabrooks, P. A. (2006). *Group versus individual approaches to promoting physical activity: A meta-analysis.* Health Psychology, 25(2), 120–127. https://doi.org/10.1037/0278-6133.25.2.120  

Li, J., Wang, X., & Zhang, Y. (2023). *Exploring the structural links between peer support, psychological resilience, and exercise adherence in adolescents: A multigroup model across gender and educational stages.* Frontiers in Psychology, 14, 1109347. https://doi.org/10.3389/fpsyg.2023.1109347
