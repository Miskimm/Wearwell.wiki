# Survey (ongoing; current n = ___)

Most respondents report dropping out when running alone, especially after work or on bad-weather days.

Strong interest in having a buddy but want flexible scheduling (short notice, short windows) rather than fixed weekly slots.

Runners want basic capability signals before matching: pace band, preferred distance/time, and availability window.

Comfort & safety matter: prefer nearby start points and light-touch contact (no phone numbers up front).

Preference split: many favor 1:1 or micro-group (2–3) over large groups; leaderboards are less appealing than low-pressure mutual accountability.

# Interviews / observations / probes

We ran/are planning short context interviews at campus tracks and gyms (15–30 min) focusing on when people are most willing to start, what stops them, and what info they need to say “yes.”

We are preparing a cultural probe kit (route stickers + “who would you run with?” prompt) to capture spontaneous moments and preferred locations.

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

<html><body>
<!--StartFragment--><html><head></head><body>
Research claim | Our UI / flow decision
-- | --
Social support → ↑ enjoyment/energy → ↗ performance without more effort. (PLOS) | Lightweight social cues (presence, synchronized countdown, post-run “both done” card), no pressure metrics.
Cohesive groups outperform standard classes; contact > no contact for adherence. | Default to 1:1 or micro-squads at a specific place/time; if no match, Ghost-Buddy provides contact-like support.
Belonging & support > evaluation/competition for sustained engagement. (PLOS) | Suppress public leaderboards; show pace bands / availability windows only for fit & safety; keep sharing opt-in.

</body></html><!--EndFragment-->
</body>
</html>| Research claim                                                                            | Our UI / flow decision                                                                                                       |
| ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Social support → ↑ enjoyment/energy → ↗ performance **without more effort**. ([[PLOS](https://journals.plos.org/plosone/article/file?id=10.1371%2Fjournal.pone.0256546&type=printable)][1])  | **Lightweight social cues** (presence, synchronized countdown, post-run “both done” card), no pressure metrics.              |
| **Cohesive groups** outperform standard classes; **contact** > no contact for adherence.  | Default to **1:1 or micro-squads** at a **specific place/time**; if no match, **Ghost-Buddy** provides contact-like support. |
| Belonging & support > evaluation/competition for sustained engagement. ([[PLOS](https://journals.plos.org/plosone/article/file?id=10.1371%2Fjournal.pone.0256546&type=printable)][1])        | Suppress public leaderboards; show **pace bands / availability windows** only for fit & safety; keep sharing **opt-in**.     |

[1]: https://journals.plos.org/plosone/article/file?id=10.1371%2Fjournal.pone.0256546&type=printable "Social reward and support effects on exercise experiences and performance: Evidence from parkrun"

# User pain points (summary)

Hard to initiate a run alone; motivation decays fast without social cues.

Scheduling friction (finding a time/place that fits) kills intent.

Uncertainty about fit (pace, distance, vibe) leads to no-show or mismatch.

Safety/comfort concerns with meeting strangers or traveling far to meet.