**Running Buddy Matching App** — help runners quickly find a compatible running partner nearby and actually stick to their runs.
Below is a **numbered, bilingual outline** for the GitHub Wiki **Design Process Overview (≤1000 words + image captions)**. Use these headings directly in your page.

**1.**
Poster：[Poster](https://github.com/Miskimm/Wearwell/blob/9ad6a8e79c91b53e997fa8ac7430b37a5c3ec04f/Poster.pdf)
<img width="800" height="1500" alt="12301760962384_ pic_hd" src="https://github.com/user-attachments/assets/620f7116-2f4a-455f-83b4-5a560b247290" />

Information sheet：
[Information sheet](https://github.com/Miskimm/Wearwell/blob/9ad6a8e79c91b53e997fa8ac7430b37a5c3ec04f/Information%20sheet.pdf)
![12581760975920_ pic](https://github.com/user-attachments/assets/7b1c1007-0a5e-4e59-9ce5-1b70dbb49138)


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

### Social & Mobile in Action

* **Awareness & Presence:** map avatars, online/waiting/active states, lobby **Ready**.
* **Coordination & Collaboration:** invite → accept → schedule → shared goal; mirrored progress builds accountability.
* **Activity Traces:** notifications, history, **shared completion card**.
* **Sync/Async:** plan asynchronously; run in real time.
* **Context-aware & Location-aware:** ranking by **pace × time window × radius**; GPS discovery & meeting-point pickers; samples carry lat/lon.
* **Transience & Privacy:** sessions auto-archive; public profile is minimal, while live sensor streams are limited to session members.


## 3. Summary: Problem & Opportunity

Many people are enthusiastic about exercising at first, but struggle to stick with it long-term. Research has found that the primary reason for motivation loss isn't a lack of interest, but a lack of social support. Existing fitness apps focus too much on self-tracking and goals, overlooking the importance of connection and encouragement. This led us to identify a new design opportunity: promoting exercise continuity through social interaction and shared goals. *Running Buddy* is dedicated to helping users connect with nearby runners, maintaining motivation and maintaining their habit through companionship.

## 4. Process: Research & Requirements

Our research identified key social factors that influence exercise persistence. Among the respondents, 49% admitted to running less due to a lack of running partners, while 61% said having a partner helped them maintain regular exercise. Most preferred one-on-one matching (82%), reflecting a need for personalized social interaction. Previous research has also confirmed this: Davis, MacCarron, and Cohen (2021) found that people who exercise with others have higher motivation and longer activity time; research on adolescents also indicates that peer support and psychological resilience can enhance exercise persistence.  

Based on these findings, we summarized three main design requirements:  
1. **Help users easily find suitable running partners.**  
2. **Inspire persistence through shared goals and a sense of responsibility.**  
3. **Provide social feedback and incentives to maintain long-term participation.**



## 7. Limitations & Trade-offs

* **Android SPP gateway required;** browsers can’t access HC-05; extra app to maintain.
* **Sensor simulator speeds demos,** but fidelity differs from real wearables; limits performance insights.
* **Continuous Bluetooth + GPS drain battery;** cadence/HR smoothing trades accuracy for responsiveness.
* **Privacy minimization:** store coarse stats, not raw traces; reduces recommendation precision and analytics.
* **Map visibility limited** to approximate location and session members; safer, but lowers discovery serendipity.



## References

- Li, M., Huang, Y., & Sun, M. (2025). *Exploring the structural links between peer support, psychological resilience, and exercise adherence in adolescents: A multigroup model across gender and educational stages.* *BMC Public Health, 25*, 2300.  

- Burke, S. M., Carron, A. V., Eys, M. A., Ntoumanis, N., & Estabrooks, P. A. (2006). *Group versus individual approach: A meta-analysis of the effectiveness of interventions to promote physical activity.* *Health Psychology, 25*(2), 120–127.  

