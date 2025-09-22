# Survey (ongoing; current n = 74, the first survey got 25 responses, the second survey got 49 responses)

We distributed an online survey to understand how often people run, what distances they prefer, and what social/matching features would best support them. Below are the **key findings** emerging from the current responses:

* **Running frequency & distance**:
  Most respondents fall into the **2–3 runs per week** range, with a typical distance of **0–5 km**. This shows that many runners are recreational rather than endurance-focused, which is the population our app is most relevant to.
<img width="604" height="308" alt="截屏2025-09-23 上午12 59 44" src="https://github.com/user-attachments/assets/dd7bf50d-4f2b-4dc5-8345-30776afe84fc" />

* **Distance suitability for matching**:
  According to the first image belows, most respondents(55.1%) would like to run 3-5 kilometer, moreover 8.2% respondents declear that they would run over 5 km and under 10km. This outcomes shows that over 60% respondents usually run around 5km. Moreover, the second image also shows that nearly 49% responses agree with that 5km could be suitable for the most people.
<img width="593" height="288" alt="截屏2025-09-23 上午1 00 36" src="https://github.com/user-attachments/assets/6ec9501b-f2f1-4346-879f-ddfc2fee92ad" />
<img width="602" height="343" alt="截屏2025-09-23 上午1 17 03" src="https://github.com/user-attachments/assets/4029a49e-b463-4784-a489-fdbfcca117f3" />

* **Preferred pace levels**:
  Respondents most often chose **“intermediate” pace**, though some indicated a preference for beginners or advanced partners. Importantly, several selected **“no preference”**, showing there is value in offering **both flexible and filtered matching modes**.
<img width="756" height="307" alt="截屏2025-09-23 上午1 17 24" src="https://github.com/user-attachments/assets/4944dfa5-1408-4b1b-bc07-0373cce2f8f2" />

* **Automatic matching by pace**:
  Most respondents believe that **automatic pace-based matching would be helpful**, confirming that this should be a **core feature** of our prototype.
<img width="616" height="321" alt="截屏2025-09-23 上午1 17 44" src="https://github.com/user-attachments/assets/2ee435e3-d66f-4c11-a4db-c52297e172c2" />

* **Impact of lacking a buddy**:
  A majority report having **sometimes or often reduced running due to not having a partner**. This strongly validates our central problem statement: **running alone often leads to drop-off**.
<img width="602" height="293" alt="截屏2025-09-23 上午1 18 19" src="https://github.com/user-attachments/assets/cf98a1a0-fec3-49b2-9ef1-f02b6c5962a3" />


* **Preference for buddy vs. group**:
  While some like the idea of small groups, most indicate they prefer to be matched with **just one buddy**. This supports our design decision to emphasize **1:1 matching first**, with group options as an extension.
<img width="744" height="290" alt="截屏2025-09-23 上午1 18 34" src="https://github.com/user-attachments/assets/8f08ebde-b246-49ca-a248-45937dc8b73f" />


# Interviews (Toowong River Path & UQ Sports Hall)

**Locations & participants**

* **Toowong riverside running path** and the **university sports hall/gym**.
* Approach runners or people visibly exercising (pre-run, post-run, or on a short break).
* Target mix: solo runners and pairs/small groups; different pace levels and genders.

**Recruitment & ethics**

* Intercept, introduce study (1–2 sentences), obtain **verbal consent**; no full names collected.
* Offer opt-out at any time; no audio if they prefer notes only.
* Avoid recording exact home/work locations.

**Format & duration**

* **Semi-structured, 5–10 minutes** each, done **in situ** (standing chat or on a bench near the path/hall).

**Guiding prompts **

1. *When do you usually run/work out here? Alone or with someone? Why?*
2. *Tell me about a time you kept the habit for a few weeks—what helped?*
3. *Tell me about a time you dropped off—what got in the way? (weather, timing, safety, boredom?)*
4. *If you could find a buddy quickly, what info would you need to say “yes”? (pace band, start point, time window)*
5. *How would you feel about seeing who’s “ready now” within 300–500 m?*
6. *1:1 vs micro-group (2–3): which suits you here? Why?*

# Observation (Social Media Mining)

To complement our surveys and interviews, we also ran a small-scale observation study by collecting publicly available posts from social media platforms. Using a simple Python script, we searched for keywords related to the difficulty of maintaining running habits. Examples of keywords included:

* *“hard to keep running”*
* *“quit running after a few weeks”*
* *“running alone is boring”*
* *“lost motivation to run”*

From the collected data, a recurring theme emerged: **most people who reported failing to maintain a running routine described themselves as running alone**. Posts frequently highlighted the lack of accountability and companionship as a key factor in giving up.

In contrast, those who shared positive stories often emphasized the role of friends or running partners. Many mentioned that **exercising together provided encouragement and motivation**, making it easier to sustain the habit. In some cases, people described how friends acted as strong accountability partners—for example, **calling them when they skipped a run, asking if they were unwell, and urging them not to give up**. While this added a sense of pressure, it was generally perceived as a **constructive and motivating force** that helped them persist.

These observational insights reinforce our survey and literature findings: **social connection is a powerful driver of adherence**, and designing mechanisms for buddy support and gentle accountability should be central to our prototype.


# Literature support : What exactly informed our design?
## 1) Davis, MacCarron & Cohen (2021) — PLOS ONE: Social reward/support ↗ positive exercise experience; energy ↗ performance

Link: [Social reward and support effects on exercise experiences and performance: Evidence from parkrun](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0256546)

What they did (context & method)
Community 5K runs (parkrun) in the UK; repeated-measures study relating social factors (e.g., attending with friends/family; pre-event socialising; perceived community support/belonging) to subjective enjoyment, energy, fatigue, effort and objective performance (finish times). Key passages: social factors linked to higher enjoyment/energy; energy predicted faster times with no increase in perceived effort. 


Load-bearing findings we use

“Social factors were associated with greater subjective enjoyment and energy.” Higher energy was “associated with faster run times,” without higher perceived effort. (Abstract & Results) 

They argue for designing around positive social engagement, perceived support, and belonging, not just competition/leaderboards (Discussion). 


Evidence → Design decisions

Show “who’s ready here, now” + light mutual support, not public rankings.

In our UI, we broadcast Ready / Active / Done (presence) and “micro-window (e.g., next 30 min)” to enable low-pressure connection; we don’t surface public leaderboards.

Micro-groups / 1:1 should include encouraging cues that raise subjective energy (e.g., synchronized countdown, short “we got this” prompts), because the paper links energy to better performance without extra strain.

Belonging over evaluation: we emphasize co-presence at a place (track, park, campus gate) and opt-in small squads, aligning with the paper’s recommendation to leverage support & social reward (belonging) rather than evaluative comparisons.

## 2) Burke, Carron, Eys, Ntoumanis & Estabrooks (2006) — Meta-analysis: “True groups” > standard classes ≈ home+contact > home-alone

Link: [Group versus individual approach? A meta-analysis of the effectiveness of interventions to promote physical activity](https://research.birmingham.ac.uk/en/publications/group-versus-individual-approach-a-meta-analysis-of-the-effective)

What they did (scope)
Synthesised 44 studies / 214 effect sizes comparing four contexts:

Home without contact, 2) Home with some contact, 3) Standard exercise classes, 4) “True groups” using group-dynamics principles to build cohesion. 

Load-bearing findings we use

Consistent pattern across outcomes (adherence, social interaction, QoL, physiological/functional): “True groups” were superior to standard classes, which did not differ from home with contact; home with contact > home without contact. (Abstract) 

Practical takeaway: contact & social support are invaluable; a close-knit, cohesive group is the optimal context for adherence in the short term. (Discussion) 

Evidence → Design decisions

Design for cohesion, not just co-attendance: our Micro-Squad (2–3) / 1:1 mode uses shared start point + synchronized countdown + shared “we finished” token to create mini-cohesion, not merely listing people nearby.

Contact beats no contact: if matching fails, we still deliver “Ghost-Buddy” (supportive prompts / rhythm) so the runner experiences perceived contact, consistent with meta-analytic evidence that even home+contact outperforms home-alone. 

Make groupness cheap and fast: leverage location windows (geofence) to form ad-hoc true-group moments—brief, cohesive sessions are preferable to big, loose “classes.”

## How these two papers jointly anchor our product choices

Taken together, these two studies provide a strong foundation for why our project emphasizes buddying and micro-groups rather than solo or large-scale solutions. Davis et al. (2021) show that when runners experience social support and belonging, they feel more energized and enjoy their activity more, which in turn leads to better performance without the perception of extra effort. This finding encourages us to design for positive social cues such as shared start times, synchronized countdowns, and light mutual encouragement, while deliberately avoiding features that could feel evaluative or pressuring, like public leaderboards. The key is to create a sense of being supported, not judged.

Burke et al.’s meta-analysis (2006) strengthens this direction by demonstrating that “true groups” built around cohesion and contact consistently outperform both standard exercise classes and solo/home approaches. Even minimal forms of contact, such as a regular check-in, produce better adherence than exercising entirely alone. This evidence validates our decision to focus on 1:1 matches and small squads, where cohesion can naturally form around a shared location and time. It also justifies our inclusion of a fallback “Ghost-Buddy” mode: even if a user cannot find a real partner, providing a simulated sense of contact is still better than leaving them completely alone.

In combination, these papers tell us that the most effective way to help people stick with running is to engineer small, cohesive, and supportive moments of togetherness. Our design choices—geofenced micro-squads, readiness signals, shared completion tokens, and a privacy-first matching process—all derive directly from this literature. They ensure the app delivers the kind of social reinforcement and group cohesion that research shows makes the biggest difference to adherence.

# Further research
## 1)Leisure-Time Running Reduces All-Cause and Cardiovascular Mortality Risk
This research shows that compare to those person who does not run, the individual who even has only short run in their leisure time can dramatically reduce the risk of death. Therefore, we picked running as our focusing point, we believe that this app could make people enjoy running and help our users to stick with it.

## 2)EXERCISE ADHERENCE/ TRANSLATING THE EVIDENCE ON BARRIERS AND FACILITATORS INTO PRACTICE
Even though this article does not mention that people cannot consist to work out because they lack of working out buddy, it indeed talk about several barries, social support is one of the ostacles which may affect individuals‘ willingness to stick with exercise. This article provided us an angle that we can deeply research this issue. And via observation and conducting survey, we found out may be lacking of exercise buddy is one of the main problems.

# User pain points (summary)

Hard to initiate a run alone; motivation decays fast without social cues.

Scheduling friction (finding a time/place that fits) kills intent.

Uncertainty about fit (pace, distance, vibe) leads to no-show or mismatch.

Safety/comfort concerns with meeting strangers or traveling far to meet.