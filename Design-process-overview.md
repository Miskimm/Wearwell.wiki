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

## 1) Page Logic / Module Structure

**Site map & primary user journey**

1. **`login.html` – Auth**

   * Anonymous or email login → create minimal profile (pace band, rough level).
2. **`index.html` – Home (Map)**

   * Ask for **Location** permission → show nearby runners as avatars.
   * Header actions: *Connect Wearable*, *Notifications*, *Profile*.
3. **`profile.html` – Runner Profile**

   * Public stats: pace band, weekly frequency, recent runs, goals.
   * CTA: **Start Match**.
4. **`match.html` – Matching & Invite**

   * Two entry modes: **Pick from Map** or **Recommended** (pace + distance + free time).
   * Send invite → other side receives **push** in `notifications.html`.
5. **`schedule.html` – Session Setup**

   * Both sides confirm **time**, **place**, **planned distance**.
   * Enter **waiting list** (lobby) until start.
6. **`shared-goal.html` – Synchronized Session**

   * Countdown → running view with **calorie target** and tickers.
   * Live charts via Chart.js/Recharts (cadence/HR).
7. **Completion**

   * Each device posts **completion event** → app renders a **shared completion card** on both profiles.

```
---

## 2) Technical Architecture

### 2.1 System Overview (hardware → web)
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

- Li, M., Huang, Y., & Sun, M. (2025). *Exploring the structural links between peer support, psychological resilience, and exercise adherence in adolescents: A multigroup model across gender and educational stages.* *BMC Public Health, 25*, 2300.  

- Burke, S. M., Carron, A. V., Eys, M. A., Ntoumanis, N., & Estabrooks, P. A. (2006). *Group versus individual approach: A meta-analysis of the effectiveness of interventions to promote physical activity.* *Health Psychology, 25*(2), 120–127.  

