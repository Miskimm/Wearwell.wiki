**Running Buddy Matching App** — help runners quickly find a compatible running partner nearby and actually stick to their runs.
Below is a **numbered, bilingual outline** for the GitHub Wiki **Design Process Overview (≤1000 words + image captions)**. Use these headings directly in your page.

---

# 1. Conference Poster & Promotional Material｜海报与宣传材料

**1.1 Poster (PDF)**｜海报（PDF）
**1.2 One-pager**｜单页介绍
**1.3 30s Demo Video**｜30秒演示视频
**1.4 GitHub Repo Link**｜仓库链接

> *Single-line links; clickable.*｜*单行可点击链接*

# 2. Prototype & How to Use｜原型入口与使用

**2.1 Quick Start (≤120 words)**｜快速开始（≤120词）
**2.2 Core Flow Diagram**｜核心流程示意图
**2.3 Login / Credentials (if any)**｜登录信息（如需）
**2.4 Android Bluetooth Optional**｜Android蓝牙网关可选项说明

# 3. Summary: Problem & Opportunity → Our Response｜摘要：问题/机会与解决思路

**3.1 Problem & Key Gaps (100–150 words)**｜问题与关键漏洞（100–150词）
**3.2 Solution Rationale & Expected Effects**｜方案依据与预期效果
**3.3 Evidence Snippets (1–2 survey %)**｜证据片段（1–2个问卷百分比）

# 4. Process: Research & Requirements｜过程：调研与需求

**4.1 Methods & Sample Size**｜方法与样本量
**4.2 Key Findings – Figure A/B (≤40-word captions)**｜关键发现（配两图，图注≤40词）
**4.3 Requirements (MSCW ≤8 items)**｜需求表（Must/Should/Could/Won’t ≤8条）

# 5. Process: Concept & Wireframes｜过程：概念与线框

**5.1 Map Discovery (Lo-fi → Hi-fi triptych)**｜地图发现（低保真→高保真三连图）
**5.2 Matching & Labels**｜匹配与标签
**5.3 Shared Goal & Sync Session**｜共享目标与会话同步

> *Each with 30–40 word rationale.*｜*每图附30–40词“为何这样做”。*

# 6. Process: Social & Mobile Reflection｜过程：社会与移动特征映射

**6.1 Awareness / Presence**｜觉察与在场
**6.2 Coordination**｜协调
**6.3 Collaboration**｜协作
**6.4 Activity Traces**｜行为痕迹
**6.5 Sync vs Async**｜同步 vs 异步
**6.6 Location-aware**｜位置感知

> *1–2 lines each; total ≤120 words.*｜*每点1–2句，总计≤120词。*

# 7. Limitations & Trade-offs｜限制与权衡

**7.1 Android SPP Dependence**｜依赖Android SPP
**7.2 Simulator vs Real Sensors**｜模拟器与真设备
**7.3 Power & Accuracy**｜能耗与定位/测量精度
**7.4 Privacy Minimization**｜隐私最小化
**7.5 Map Visibility Scope**｜地图可见性范围

> *3–5 bullets; ≤20 words each; echo decisions above.*｜*3–5条；每条≤20词；与前文决策呼应。*

# 8. Testing & Improvements｜测试与改进

**8.1 Tasks (Find → Invite → Setup)**｜任务（寻找→邀请→设置）
**8.2 Participants (3–5 peers)**｜参与者（3–5名同学）
**8.3 Top-5 Issues → 3 Fixes**｜前五问题→三项已改
**8.4 Method Citation (APA)**｜方法引用（APA）

# 9. Who Did What｜分工

**9.1 Role – Deliverable – Evidence Link**｜角色–产出–证据链接

> *Each member 1–2 bullets.*｜*每人1–2条。*

# 10. References (APA)｜参考文献（APA）

**10.1 Background / Theory**｜背景/理论
**10.2 Support / Implementation**｜支撑/实现
**10.3 Usability Method**｜可用性方法
**10.4 Reflection / Methodology**｜反思/方法学

> *≥5 items; not in word count; add DOI/URL.*｜*至少5条；不计入字数；附DOI/链接。*

# 11. Ethics Link｜伦理页面互链

**11.1 Ethical Considerations page**｜伦理说明页
**11.2 Two Risks & Mitigations (50–60 words)**｜两条风险与缓解（50–60词）

> *e.g., location minimization; session sharing/self-archiving.*｜*如：定位最小化；会话共享/自归档。*

---

**Word budget:** ≤1000 words + images (captions excluded). **Tone:** consistent, concise, visual-first.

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
## Prototype & How to Use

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

### Limitations & Trade-offs

* **Android SPP gateway required;** browsers can’t access HC-05; extra app to maintain.
* **Sensor simulator speeds demos,** but fidelity differs from real wearables; limits performance insights.
* **Continuous Bluetooth + GPS drain battery;** cadence/HR smoothing trades accuracy for responsiveness.
* **Privacy minimization:** store coarse stats, not raw traces; reduces recommendation precision and analytics.
* **Map visibility limited** to approximate location and session members; safer, but lowers discovery serendipity.



## References

- Li, M., Huang, Y., & Sun, M. (2025). *Exploring the structural links between peer support, psychological resilience, and exercise adherence in adolescents: A multigroup model across gender and educational stages.* *BMC Public Health, 25*, 2300.  

- Burke, S. M., Carron, A. V., Eys, M. A., Ntoumanis, N., & Estabrooks, P. A. (2006). *Group versus individual approach: A meta-analysis of the effectiveness of interventions to promote physical activity.* *Health Psychology, 25*(2), 120–127.  

