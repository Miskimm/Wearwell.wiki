**Running Buddy Matching App** — help runners quickly find a compatible running partner nearby and actually stick to their runs.

## 1.Conference Poster & Promotional Material
Poster：
[Poster](https://github.com/Miskimm/Wearwell/blob/9ad6a8e79c91b53e997fa8ac7430b37a5c3ec04f/Poster.pdf)
<img width="650" height="800" alt="12301760962384_ pic_hd" src="https://github.com/user-attachments/assets/620f7116-2f4a-455f-83b4-5a560b247290" />

Information sheet：
[Information sheet](https://github.com/Miskimm/Wearwell/blob/9ad6a8e79c91b53e997fa8ac7430b37a5c3ec04f/Information%20sheet.pdf)
<img width="650" height="800" alt="12301760962384_ pic_hd" src="https://github.com/user-attachments/assets/dcedf5e0-a91c-4e7f-8596-28529a3fcfcc" />


***
Our team has 5 memebers: Peilin Li, JingYing GU,Zhuoyang Pei, Zhuoding Liu and Hongbiao Ye

We through surveys, observation, our personal experience and experience to discover the problem that people cannot consist working out because they lack of a buddy to work out with. In order to resolve this issue, we design this app call "Running buddy" which is easily to remember.
[Survey 1](https://docs.google.com/forms/d/e/1FAIpQLSdkv3I6Mkx42tUR74EQAJNtOem5tylKSvO2LjmjiF7Bk0UrHA/viewform)
[Survey 2](https://docs.google.com/forms/d/e/1FAIpQLSckEEyK6J2TjCyUAZEo58n3b8iEA69hy7Y1mA3ktKIkEDcJew/viewform)

---
## 2. Prototype & How to Use

### Quick Start

1. Open **`Running Buddy HTML`** with Live Server, or run `python -m http.server 8080`.
2. Option A: open **`demo.html`** to simulate sensors.
   Option B: pair the **Android Bluetooth app** with the wearable (turn on **Bluetooth** & **Location**).
3. Visit **`login.html`** (anonymous OK) → allow **Location**.

### Core Pages & Flow

* **`index.html` — Home (Map):** shows nearby runners as avatars; header has **Connect Wearable / Notifications / Profile**. Tap an avatar or use **Recommended**.
* **`profile.html` — Runner Profile:** pace band, weekly frequency, goals → **Start Match**.
* **`match.html` — Invite:** pick from Map or Recommended; send invite (peer sees it in **`notifications.html`**).
* **`schedule.html` — Session Setup:** both confirm **time, place, distance** → enter lobby.
* **`shared-goal.html` — Synchronized Session:** `COUNTDOWN → ACTIVE → COMPLETE` with a shared **calorie goal**; live **HR & cadence** charts (Chart.js/Recharts).
* **`notifications.html` — Status:** accept/decline, reminders, updates.

### Under the Hood (brief)
<img width="1269" height="597" alt="505700790-fcd6cbbe-1f36-4698-b99f-1cf421fc904e" src="https://github.com/user-attachments/assets/7eee27a5-221e-4c48-a235-03fb00618ebf" />

**Sensors → Web:** MAX30102 (BPM/SpO₂*), ADXL345 (accel/steps), DS18B20 (°C), GPS, DS1302 (RTC) → MCU emits **newline frames (1–5 Hz)**, e.g.
`TS=...,BPM=78,STEPS=2531,TEMP_C=36.6,LAT=-27.497,LON=153.013`
Frames go over **HC-05 (Classic BT SPP)** → **Android Gateway** (parse, validate, throttle ≈1 Hz, upload) → **Firebase** (Auth, Firestore, Hosting) → **Web Client** (HTML/JS/React; realtime subscription; cadence/effort scoring).
*Why Android?* Browsers can’t speak Classic SPP; Android’s `BluetoothSocket` is stable and keeps the pipeline simple.


## 3. Summary: Problem & Opportunity

Many people are enthusiastic about exercising at first, but struggle to stick with it long-term. Research has found that the primary reason for motivation loss isn't a lack of interest, but a lack of social support. Existing fitness apps focus too much on self-tracking and goals, overlooking the importance of connection and encouragement. This led us to identify a new design opportunity: promoting exercise continuity through social interaction and shared goals. *Running Buddy* is dedicated to helping users connect with nearby runners, maintaining motivation and maintaining their habit through companionship.

## 4. Process: Research & Requirements

Our research identified key social factors that influence exercise persistence. Among the respondents, 49% admitted to running less due to a lack of running partners, while 61% said having a partner helped them maintain regular exercise. Most preferred one-on-one matching (82%), reflecting a need for personalized social interaction. Previous research has also confirmed this: Davis, MacCarron, and Cohen (2021) found that people who exercise with others have higher motivation and longer activity time; research on adolescents also indicates that peer support and psychological resilience can enhance exercise persistence.  

Based on these findings, we summarized three main design requirements:  
1. **Help users easily find suitable running partners.**  
2. **Inspire persistence through shared goals and a sense of responsibility.**  
3. **Provide social feedback and incentives to maintain long-term participation.**

## 5. Process: Concept & Wireframes

### F1. Login / Guest Entry
<img width="440" height="1106" alt="home(2)" src="https://github.com/user-attachments/assets/5a7e5a7a-65ec-4f4d-81b3-ea0c14976938" />

*Minimal, high-contrast landing with **Login/Sign Up** and **Continue as Guest**. We reduce friction and privacy barriers, letting first-time users explore before committing. *

### F2. Map / Discovery
<img width="440" height="1106" alt="home(1)" src="https://github.com/user-attachments/assets/ca3c530a-0262-47b3-88bf-b99ff6416b20" />
*Map-first discovery reflects running’s place-based nature. Avatars expose proximity and presence at a glance; filter controls keep cognitive load low. *

### F3. Runner Profile
<img width="440" height="1105" alt="Stitch Design" src="https://github.com/user-attachments/assets/c0b11c2f-965b-43d9-9b59-0de4ed24f36b" />

*Profiles surface essential compatibility cues: pace band, weekly frequency, distance away, and recent activity. We keep details scannable to support quick decisions. *

### F4. Schedule Run
<img width="440" height="1105" alt="D_1" src="https://github.com/user-attachments/assets/126ed061-5917-4b31-a106-8bcb9286b558" />
*Scheduling uses a single-page, step-by-step layout: pick date, time, and meeting location, then send one invitation. Pre-populated slots reduce negotiation loops. Clear affordances lower coordination cost and make commitments visible, moving pairs smoothly toward a shared countdown.*

### F5. Run Scheduled (Confirmation)
<img width="440" height="1105" alt="E_1" src="https://github.com/user-attachments/assets/fef4d08e-65b1-4bad-9d5d-7e6da4d65132" />


*Confirmation centralizes the plan: partner, day, time, place, and distance.*

### F6. Your Shared Goal (Live Session)
<img width="440" height="1106" alt="home" src="https://github.com/user-attachments/assets/ef8ceb44-9aec-45f0-a8f4-2eac73683697" />

*Shared Goal makes collaboration tangible: twin avatars, one calorie target, and mirrored progress bars. Real-time charts show cadence and heart rate for presence and motivation. * 

## 6. Process: Social & Mobile Reflection
#### Social

* **Awareness & Presence:** map avatars + status (online, waiting, active), lobby *Ready* indicators.
* **Coordination:** invite → accept → schedule (time/place/distance) → countdown; clear hand-offs.
* **Collaboration:** shared calorie goal with mirrored progress bars and “Ready to run” handshake.
* **Articulation work:** notifications & history log each step (propose/confirm/complete).
* **Conversation/Interaction:** quick appointment inside notifications; accept/decline and fallback options.
* **Activity traces & Learning:** shared completion card + profile history enable reflection and comparison.
* **Sync/Async:** async planning, **sync** real-time run.

#### Mobile / Contextual

* **Context-aware ranking:** pace band × time window × location radius for recommendations.
* **Location-specific/aware:** GPS map discovery, meeting-point pickers; samples stamped with lat/lon.
* **Context-specific UI:** session view only during ACTIVE; lightweight shell outside runs.
* **Context-diverse/independent:** runs with real wearable **or** simulator; graceful degrade if location denied.
* **Transience:** ephemeral session docs auto-archive after completion.
* **Public/Private:** public profile stats; sensor streams and session data restricted to members.


## 7. Limitations & Trade-offs

* **Android SPP gateway required;** browsers can’t access HC-05; extra app to maintain.
* **Sensor simulator speeds demos,** but fidelity differs from real wearables; limits performance insights.
* **Continuous Bluetooth + GPS drain battery;** cadence/HR smoothing trades accuracy for responsiveness.
* **Privacy minimization:** store coarse stats, not raw traces; reduces recommendation precision and analytics.
* **Map visibility limited** to approximate location and session members; safer, but lowers discovery serendipity.

## 8. Testing & Improvements

### Method Citation

The testing process followed a task-based usability testing and semi-structured interview method, adapted from Preece, Rogers & Sharp (2019) Interaction Design: Beyond Human-Computer Interaction. This approach was chosen because it allows observation of both user behavior and subjective experience, providing comprehensive insights for iterative improvement.

### Testing Process
After the prototype was completed, we conducted user usability testing to validate Running Buddy's core functionality and interaction logic. The testing process consisted of three phases:

1. Participant Search: We screened 3–5 participants with diverse running habits through campus social groups to ensure a diverse sample.
2. Invitation and Preparation: We explained the app's goals, testing process, and ethical considerations to participants and obtained their informed consent.
3. Test Task Setup: We prepared three core tasks for each participant:

   Setting their running level and frequency;

   Matching and selecting a suitable running partner;

   Initiating a running request and confirming the time.

The entire testing process lasted approximately 5–10 minutes, with researchers observing and recording any operational difficulties and feedback.

### Key Findings

Through observation and interviews, we identified five key issues:

1. Users had a unclear understanding of the difference between "level" and "pace";

2. Lack of content for sending quick chats;

3. The chat screen had many steps;

4. There are certain problems with privacy settings, as users do not want their real-time location to be accessed by strangers around them.

5. The visual hierarchy on the run log screen was somewhat confusing.

### Improvements

In subsequent iterations, we optimized three core issues:

Level Description Cards: Added example level descriptions to the settings interface to help users quickly determine their own level or find users of similar skill levels.

Location Privacy Settings: Users can set their location to the vicinity of their running location. Users can also disable real-time location tracking to protect their privacy.

Chat Quick Access: Allows users to insert "frequently used times and routes" with one click, significantly reducing the number of confirmation rounds.

These improvements have resulted in improved user understanding and efficiency, as reported in post-test feedback. We will continue to focus on resolving remaining issues and improving the long-term user experience.

## 9. Who Did What: Team contribution

(Hongbiao Ye): Drafted the Team Charter and Overall Vision. Focused on project&presentation coordination, survey making, and in charge of 'Fional confirmation'&'profile' page in our app.

(Zhuoyang Pei):  Focused on the Technical solutions(Bluetooth connector and real time tracking device) and Prototype Development. Explored the use of microcontrollers and sensors for real-time location. 

(Zhuoding Liu): Focused on Scheduling Design(Schedule page in our app) and Users’ Testing. Analysed Feedback from users‘ testing and try to explore opportunities to develop our app.

(Jingying Gu): Focused on design requirement and In charge of visual design（poster layout）and interface design for our app, worked on Runner list in our app.

(Peilin Li): Analysed the result of our surveys, explored the need of design and was in charge of on the 'homepage' and 'login' page，which are the foundation of our app.


## References

- Li, M., Huang, Y., & Sun, M. (2025). *Exploring the structural links between peer support, psychological resilience, and exercise adherence in adolescents: A multigroup model across gender and educational stages.* *BMC Public Health, 25*, 2300.  

- Burke, S. M., Carron, A. V., Eys, M. A., Ntoumanis, N., & Estabrooks, P. A. (2006). *Group versus individual approach: A meta-analysis of the effectiveness of interventions to promote physical activity.* *Health Psychology, 25*(2), 120–127.  

- Preece, J., Rogers, Y., & Sharp, H. (2019). Interaction design: Beyond human–computer interaction (5th ed.). Hoboken, NJ: John Wiley & Sons.

