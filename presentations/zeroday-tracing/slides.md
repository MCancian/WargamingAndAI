# ZeroDay: tracing small assumptions to campaign outcomes

Source: `/var/home/qyfs/GoogleDrive/Presentations/ZeroDay_tracing_assumptions_to_campaign_outcomes.html` (22 slides). 31-day ZeroDay invasion scenario, 15-step daily simulation loop, and 8 single-assumption counterfactual traces.

---

## Slide 1 — Tracing small assumptions to campaign outcomes
*ID: `title`*

ZeroDay

### Tracing small assumptions to campaign outcomes

A day-by-day simulation of a PLA invasion of Taiwan, and eight examples from one 31-day campaign

---

## Slide 2 — Every campaign result rests on small planning factors
*ID: `hook`*

### Every campaign result rests on small planning factors

Interceptor kill chance

Missile approach angle

Escorts per convoy

Landing-craft payload

A wargame briefs a result. The commander asks: which assumption drove it, and what if it is wrong?

ZeroDay changes one factor, replays the campaign, and shows where the outcome bends.

---

## Slide 3 — The scenario: 31 days of a PLA invasion of Taiwan
*ID: `scenario`*

Background 1 of 3

### The scenario: 31 days of a PLA invasion of Taiwan

Days 1–3Bombardment

Day 4First wave crosses

Days 5–31Follow-on convoys, landings, ground combat

### PLA

920battalions, shipped as ships become ready

72escort warships: 12 cruisers, 12 destroyers, 24 frigates, 24 corvettes

Decoyssail with every convoy to draw fire

### Taiwan's defences

688anti-ship missiles fired at convoys

34ships sunk by sea mines, 19 of them decoys

Holdground forces defend where they stand

Starting run, before the eight changes: 174 PLA battalions ashore on day 31. Forces, kill chances and loadouts are model assumptions, not intelligence estimates.

---

## Slide 4 — Each day: fifteen steps, in order, each one recorded
*ID: `day`*

Background 2 of 3

### Each day: fifteen steps, in order, each one recorded

Air and fires

*1*Reconnaissance

*2*Air combat

*3*Bombardment

At sea

*4*Convoys sail

*5*Taiwan fires at convoys

*6*Crossing losses: intercepts, hits, mines

*7*Beach and port capacity

*8*Unloading

By air

*9*Airborne landings

On land

*10*Ground movement

*11*Ground combat

*12*Supply

*13*Reinforcements arrive

End of day

*14*Ships return

*15*End-of-day count

Each step writes a report naming the ships, battalions and dice rolls it used.

---

## Slide 5 — Change one assumption. Replay. Compare.
*ID: `method`*

Background 3 of 3

### Change one assumption. Replay. Compare.

Same scenarioeverything else held fixed, same dice

›

Two runsbefore and after one change

›

Compare every reportday by day, step by step

›

Find where they parte.g. day 4, crossing losses

- The measure: PLA battalions ashore on day 31. Losses at sea and late arrivals both lower it.

- Scripted commanders: neither side adapts, so each difference comes from the assumption, not a decision.

- 56 battalions arrive by air in every run: the difference is in what crosses by sea.

---

## Slide 6 — Eight assumptions, layered: 174 → 146 battalions ashore
*ID: `chain`*

### Eight assumptions, layered: 174 → 146 battalions ashore

Each change is added on top of the ones before it.

*[Chart/Diagram: Change in PLA battalions ashore on day 31 for each layered assumption — Change in battalions ashore on day 31 | Running total | Escort kill chance 70% → 60%: 174 → 168 (−6) | 1. Escort kill chance 70% → 60% | Missile headings ±5°: 168 → 142 (−26) | 2. Missile headings ±5° | 11 escorts held for supply: 142 → 137 (−5) | 3. 11 escorts held for supply | 59 escorts, not 72: 137 → 129 (−8) | 4. 59 escorts, not 72 | Hits count when the salvo ends: 129 → 145 (+16) | 5. Hits count when the salvo ends …]*

---

## Slide 7 — A 10-point drop in kill chance: 6 fewer battalions ashore
*ID: `ex1`*

Change 1 of 8

### A 10-point drop in kill chance: 6 fewer battalions ashore

AssumptionEscorts' close-in chance to kill an incoming missile: 70% → 60% (50% → 40% against Hsiung Feng III)

Missiles stopped close in

403→355

›

Missile hits

59→81

›

Ships sunk by missiles

35→41

›

Battalions drowned

12→15

›

PLA battalions ashore, day 31

174→168

−6

+3 drowned, +4 not across by day 31, −1 destroyed

Hits rise by more than a third, yet only 2 more real ships sink: 4 of the 6 extra sinkings are decoys.

---

## Slide 8 — Each missile flies its own heading: 26 fewer battalions ashore
*ID: `ex2`*

Change 2 of 8

### Each missile flies its own heading: 26 fewer battalions ashore

AssumptionMissiles in a salvo fly parallel, or each turns up to 5° off the salvo's axis

Before

*[Chart/Diagram: Before — Cruiser | Decoy | Troop or cargo ship | Destroyer | Frigate | Corvette]*

Missile 24 targets a frigate; shot down

After

*[Chart/Diagram: After — Cruiser | Decoy | Troop or cargo ship | Destroyer | Frigate | Corvette]*

Missile 24 targets a cruiser; shot down

EscortTroop or cargo shipDecoyShip missile 24 locks onto

Missiles fired

690→690

hits 81 → 83

Troop and cargo ships sunk by missiles

12→17

Battalions landed by sea

119→93

PLA battalions ashore, day 31

168→142

+3 drowned, +23 not across by day 31

The largest loss of the eight came from a few degrees of geometry.

---

## Slide 9 — When salvo damage counts: 16 more battalions ashore
*ID: `ex3`*

Change 5 of 8

### When salvo damage counts: 16 more battalions ashore

Assumption

Before: each hit counts at once; later missiles in the salvo retarget ships still afloat.

After: damage counts when the salvo ends; later missiles can hit ships already lost.

Salvo: all missiles one battery fires at one convoy that day.

Hits on ships already sunk

0→84

›

Troop and cargo ships sunk by missiles

18→6

›

Battalions drowned

23→14

›

Battalions landed by sea

82→98

›

PLA battalions ashore, day 31

129→145

+16

−9 drowned, −7 not across by day 31

No weapon changed, only when the model counts damage.

---

## Slide 10 — A bigger first wave: 28 more battalions ashore
*ID: `ex4`*

Change 7 of 8

### A bigger first wave: 28 more battalions ashore

Assumption, one packageLogistics brigade sails day 4, not day 9; 67 escorts, not 59; four temporary piers with the assault convoys; 16 hovercraft assumed at 1,100 tons each (corrected in change 8)

Before: six first-wave convoysAfter: seven

*[Chart/Diagram: PLA battalions ashore each day, before and after — Day 1 | Before | After | Day 1: before 0, after 0 | Day 2: before 0, after 0 | Day 3: before 0, after 0 | Day 4: before 36, after 33 | Day 5: before 53, after 50 | Day 6: before 64, after 66 | Day 7: before 76, after 81 | Day 8: before 79, after 84 | Day 9: before 80, after 84 …]*

Ashore on day 4

36→33

Supply delivered (tons)

80,537→91,408

Supply sunk (tons)

220→4,102

PLA battalions ashore, day 31

137→165

+1 drowned, −27 not across by day 31, −2 destroyed

Behind on day 4, ahead from day 6, 28 more by day 31.

---

## Slide 11 — Four more assumptions, four more swings
*ID: `quad`*

### Four more assumptions, four more swings

PLA battalions ashore on day 31

3Hold 11 escorts back for supply convoys

142→137−5

The guarded supply convoy loses 220 tons, not 1,320, but troop convoys get thinner screens.

4Commit 59 escorts, not 72

137→129−8

The cut falls mostly on cruisers (12 → 4): long-range interceptors 240 → 150.

6Each escort engages at most 4 missiles per salvo

145→137−8

202 fewer short-range interceptors fired; troop and cargo ships sunk by missiles 6 → 12.

8Hovercraft: 5 at their published 143 tons, not 16 at 1,100

165→146−19

Civilian landing craft take up most of the load.

---

## Slide 12 — One run is one roll of the dice
*ID: `replicate`*

### One run is one roll of the dice

Change 5, when hits count, replayed with three different rolls: PLA battalions ashore on day 31

*[Chart/Diagram: Change 5 under three rolls of the dice — Roll 1: 129 → 145 (+16) | Roll 1 (this deck) | 129 → 145 | Roll 2: 150 → 149 (−1) | Roll 2 | 150 → 149 | Roll 3: 142 → 178 (+36) | Roll 3 | 142 → 178]*

Same change: −1 to +36. Replicate across many rolls before acting on a finding.

---

## Slide 13 — What tracing gives a planner
*ID: `takeaways`*

### What tracing gives a planner

Small factors move campaigns±5° of missile heading moved 26 battalions.

Effects stack and reverseA bigger first wave added 28; published hovercraft figures then took 19.

Every number traces backEach difference shows the day and step where the two runs part.

One run, one scenario, scripted commanders: a traced mechanism, not a forecast.

---

## Slide 14 — Questions
*ID: `questions`*

### Questions

### The deck

2Why trace assumptions3Background: the scenario4Background: a day in fifteen steps5Background: how a trace works6Eight assumptions, layered7Change 1: escort kill chance8Change 2: missile headings9Change 5: when hits count10Change 7: a bigger first wave11Four more assumptions12One run is one roll of the dice13What tracing gives a planner

### Appendix

A1Ledger: troops and supplyA2Ledger: ships and missilesA3Changes 1–2, before and afterA4Changes 3–4, before and afterA5Changes 5–6, before and afterA6Changes 7–8, before and afterA7Where two runs differA8Definitions

---

## Slide 15 — Ledger: troops and supply
*ID: `ledger-troops`*

Appendix

### Ledger: troops and supply

|  | Start | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | Net |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PLA battalions ashore, day 31 | 174 | 168 | 142 | 137 | 129 | 145 | 137 | 165 | 146 | −28 |
| Battalions landed by sea | 126 | 119 | 93 | 90 | 82 | 98 | 90 | 116 | 97 | −29 |
| Battalions drowned at sea | 12 | 15 | 18 | 20 | 23 | 14 | 19 | 20 | 20 | +8 |
| Battalions still on the mainland, day 31 | 720 | 727 | 743 | 752 | 759 | 752 | 752 | 727 | 743 | +23 |
| Battalions destroyed, day 31 (not drowned) | 8 | 7 | 7 | 9 | 9 | 9 | 9 | 7 | 7 | −1 |
| Troop convoys sent | 18 | 17 | 15 | 14 | 13 | 14 | 14 | 17 | 15 | −3 |
| Supply convoys sent | 25 | 26 | 26 | 26 | 25 | 26 | 25 | 24 | 27 | +2 |
| Troop cargo sunk (tons) | 32,120 | 39,490 | 52,690 | 53,240 | 62,920 | 38,720 | 53,020 | 53,790 | 56,430 | +24,310 |
| Supply shipped (tons) | 96,186 | 93,767 | 85,277 | 79,918 | 79,912 | 86,903 | 80,757 | 95,510 | 91,775 | −4,411 |
| Supply delivered (tons) | 94,866 | 92,447 | 83,957 | 79,698 | 77,347 | 86,683 | 80,537 | 91,408 | 87,381 | −7,485 |
| Supply sunk (tons) | 1,320 | 1,320 | 1,320 | 220 | 2,565 | 220 | 220 | 4,102 | 4,394 | +3,074 |

1. Escort kill chance 70% → 60% · 2. Missile headings ±5° · 3. 11 escorts held for supply · 4. 59 escorts, not 72 · 5. Hits count when the salvo ends · 6. Escort engages ≤4 missiles per salvo · 7. Bigger first wave · 8. Published hovercraft figures

---

## Slide 16 — Ledger: ships and missiles
*ID: `ledger-ships`*

Appendix

### Ledger: ships and missiles

|  | Start | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | Net |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Escort warships committed | 72 | 72 | 72 | 72 | 59 | 59 | 59 | 67 | 67 | −5 |
| Long-range interceptors carried | 240 | 240 | 240 | 240 | 150 | 150 | 150 | 189 | 189 | −51 |
| Short-range interceptors carried | 1,476 | 1,476 | 1,476 | 1,476 | 1,011 | 1,011 | 1,011 | 1,211 | 1,211 | −265 |
| Anti-ship missiles fired at convoys | 688 | 690 | 690 | 692 | 692 | 692 | 692 | 688 | 690 | +2 |
| Long-range intercept attempts | 111 | 93 | 87 | 84 | 60 | 60 | 54 | 54 | 54 | −57 |
| Close-in intercept attempts | 608 | 611 | 596 | 611 | 416 | 438 | 337 | 351 | 354 | −254 |
| Long-range interceptors fired | 222 | 186 | 174 | 168 | 120 | 120 | 108 | 108 | 108 | −114 |
| Short-range interceptors fired | 1,216 | 1,222 | 1,192 | 1,222 | 832 | 876 | 674 | 702 | 708 | −508 |
| Missiles stopped at long range | 83 | 73 | 68 | 66 | 41 | 40 | 38 | 37 | 37 | −46 |
| Missiles stopped close in | 403 | 355 | 359 | 361 | 248 | 266 | 201 | 214 | 218 | −185 |
| Missiles stopped by the target's own defence | 34 | 51 | 45 | 54 | 85 | 95 | 118 | 139 | 130 | +96 |
| Missiles that found no ship | 109 | 130 | 135 | 127 | 202 | 126 | 143 | 90 | 97 | −12 |
| Missile hits, incl. on ships already sunk | 59 | 81 | 83 | 84 | 116 | 165 | 192 | 208 | 208 | +149 |
| Hits on ships already sunk | 0 | 0 | 0 | 0 | 0 | 84 | 94 | 113 | 108 | +108 |
| Ships sunk by missiles, incl. decoys | 35 | 41 | 49 | 43 | 63 | 46 | 56 | 50 | 58 | +23 |
| … of which escorts | 10 | 11 | 12 | 11 | 21 | 18 | 21 | 16 | 20 | +10 |
| … of which troop and cargo ships | 11 | 12 | 17 | 11 | 18 | 6 | 12 | 12 | 16 | +5 |
| … of which decoys | 14 | 18 | 20 | 21 | 24 | 22 | 23 | 22 | 22 | +8 |
| Ships sunk by mines, incl. decoys | 34 | 34 | 35 | 38 | 33 | 31 | 32 | 35 | 33 | −1 |
| Decoys sunk, missiles and mines | 33 | 34 | 36 | 36 | 36 | 36 | 36 | 32 | 32 | −1 |

1. Escort kill chance 70% → 60% · 2. Missile headings ±5° · 3. 11 escorts held for supply · 4. 59 escorts, not 72 · 5. Hits count when the salvo ends · 6. Escort engages ≤4 missiles per salvo · 7. Bigger first wave · 8. Published hovercraft figures

---

## Slide 17 — Each change, before and after
*ID: `steps-949`*

Appendix

### Each change, before and after

#### 1. Escort kill chance 70% → 60%

|  | Before | After | Change |
| --- | --- | --- | --- |
| PLA battalions ashore, day 31 | 174 | 168 | −6 |
| Close-in intercept attempts | 608 | 611 | +3 |
| Missiles stopped close in | 403 | 355 | −48 |
| Ships sunk by missiles, incl. decoys | 35 | 41 | +6 |
| Ships sunk by mines, incl. decoys | 34 | 34 | 0 |
| Battalions drowned at sea | 12 | 15 | +3 |
| Battalions landed by sea | 126 | 119 | −7 |
| Troop convoys sent | 18 | 17 | −1 |
| Supply delivered (tons) | 94,866 | 92,447 | −2,419 |

#### 2. Missile headings ±5°

|  | Before | After | Change |
| --- | --- | --- | --- |
| PLA battalions ashore, day 31 | 168 | 142 | −26 |
| Anti-ship missiles fired at convoys | 690 | 690 | 0 |
| Missiles that found no ship | 130 | 135 | +5 |
| Missile hits, incl. on ships already sunk | 81 | 83 | +2 |
| Close-in intercept attempts | 611 | 596 | −15 |
| Ships sunk by missiles, incl. decoys | 41 | 49 | +8 |
| Battalions drowned at sea | 15 | 18 | +3 |
| Battalions landed by sea | 119 | 93 | −26 |
| Supply delivered (tons) | 92,447 | 83,957 | −8,490 |

"Before" is the run with all earlier changes; "after" adds this one.

---

## Slide 18 — Each change, before and after
*ID: `steps-952`*

Appendix

### Each change, before and after

#### 3. 11 escorts held for supply

|  | Before | After | Change |
| --- | --- | --- | --- |
| PLA battalions ashore, day 31 | 142 | 137 | −5 |
| Supply shipped (tons) | 85,277 | 79,918 | −5,359 |
| Supply sunk (tons) | 1,320 | 220 | −1,100 |
| Supply delivered (tons) | 83,957 | 79,698 | −4,259 |
| Troop convoys sent | 15 | 14 | −1 |
| Battalions drowned at sea | 18 | 20 | +2 |
| Battalions landed by sea | 93 | 90 | −3 |
| Ships sunk by missiles, incl. decoys | 49 | 43 | −6 |

#### 4. 59 escorts, not 72

|  | Before | After | Change |
| --- | --- | --- | --- |
| PLA battalions ashore, day 31 | 137 | 129 | −8 |
| Escort warships committed | 72 | 59 | −13 |
| Long-range interceptors carried | 240 | 150 | −90 |
| Short-range interceptors carried | 1,476 | 1,011 | −465 |
| Ships sunk by missiles, incl. decoys | 43 | 63 | +20 |
| Battalions drowned at sea | 20 | 23 | +3 |
| Battalions landed by sea | 90 | 82 | −8 |
| Supply delivered (tons) | 79,698 | 77,347 | −2,351 |
| Troop convoys sent | 14 | 13 | −1 |

"Before" is the run with all earlier changes; "after" adds this one.

---

## Slide 19 — Each change, before and after
*ID: `steps-900`*

Appendix

### Each change, before and after

#### 5. Hits count when the salvo ends

|  | Before | After | Change |
| --- | --- | --- | --- |
| PLA battalions ashore, day 31 | 129 | 145 | +16 |
| Close-in intercept attempts | 416 | 438 | +22 |
| Short-range interceptors fired | 832 | 876 | +44 |
| Missile hits, incl. on ships already sunk | 116 | 165 | +49 |
| Hits on ships already sunk | 0 | 84 | +84 |
| Ships sunk by missiles, incl. decoys | 63 | 46 | −17 |
| Battalions drowned at sea | 23 | 14 | −9 |
| Battalions landed by sea | 82 | 98 | +16 |
| Supply delivered (tons) | 77,347 | 86,683 | +9,336 |

#### 6. Escort engages ≤4 missiles per salvo

|  | Before | After | Change |
| --- | --- | --- | --- |
| PLA battalions ashore, day 31 | 145 | 137 | −8 |
| Close-in intercept attempts | 438 | 337 | −101 |
| Short-range interceptors fired | 876 | 674 | −202 |
| Missiles stopped close in | 266 | 201 | −65 |
| Missile hits, incl. on ships already sunk | 165 | 192 | +27 |
| Hits on ships already sunk | 84 | 94 | +10 |
| Ships sunk by missiles, incl. decoys | 46 | 56 | +10 |
| Battalions drowned at sea | 14 | 19 | +5 |
| Battalions landed by sea | 98 | 90 | −8 |
| Supply delivered (tons) | 86,683 | 80,537 | −6,146 |

"Before" is the run with all earlier changes; "after" adds this one.

---

## Slide 20 — Each change, before and after
*ID: `steps-959`*

Appendix

### Each change, before and after

#### 7. Bigger first wave

|  | Before | After | Change |
| --- | --- | --- | --- |
| PLA battalions ashore, day 31 | 137 | 165 | +28 |
| Escort warships committed | 59 | 67 | +8 |
| Troop convoys sent | 14 | 17 | +3 |
| Battalions landed by sea | 90 | 116 | +26 |
| Battalions drowned at sea | 19 | 20 | +1 |
| Troop cargo sunk (tons) | 53,020 | 53,790 | +770 |
| Ships sunk by missiles, incl. decoys | 56 | 50 | −6 |
| Supply shipped (tons) | 80,757 | 95,510 | +14,753 |
| Supply delivered (tons) | 80,537 | 91,408 | +10,871 |
| Supply sunk (tons) | 220 | 4,102 | +3,882 |

#### 8. Published hovercraft figures

|  | Before | After | Change |
| --- | --- | --- | --- |
| PLA battalions ashore, day 31 | 165 | 146 | −19 |
| Escort warships committed | 67 | 67 | 0 |
| Troop convoys sent | 17 | 15 | −2 |
| Battalions landed by sea | 116 | 97 | −19 |
| Battalions drowned at sea | 20 | 20 | 0 |
| Troop cargo sunk (tons) | 53,790 | 56,430 | +2,640 |
| Ships sunk by missiles, incl. decoys | 50 | 58 | +8 |
| Ships sunk by mines, incl. decoys | 35 | 33 | −2 |
| Supply shipped (tons) | 95,510 | 91,775 | −3,735 |
| Supply delivered (tons) | 91,408 | 87,381 | −4,027 |
| Supply sunk (tons) | 4,102 | 4,394 | +292 |

"Before" is the run with all earlier changes; "after" adds this one.

---

## Slide 21 — Where two runs differ: every step of every day
*ID: `grid`*

Appendix

### Where two runs differ: every step of every day

Comparison All eight: start → final1. Escort kill chance 70% → 60%2. Missile headings ±5°3. 11 escorts held for supply4. 59 escorts, not 725. Hits count when the salvo ends6. Escort engages ≤4 missiles per salvo7. Bigger first wave8. Published hovercraft figures DiffersSame

Blue: that step's report differs between the two runs.

---

## Slide 22 — Definitions
*ID: `defs`*

Appendix

### Definitions

Battalions ashore

PLA battalions on Taiwan at the end of a day: landed by sea or by air, minus those destroyed.

Landed by sea / by air

Battalions completing a landing from ships, or arriving by airborne and air-assault lift (56 in every run).

Drowned

A whole battalion lost at sea when the ships carrying it are sunk.

Decoy

A ship with no troops or cargo, sailing with a convoy to draw missiles and mines.

Escorts

Cruisers, destroyers, frigates and corvettes sailing with a convoy; in this model the first three carry interceptor missiles.

Close-in / long range

Interceptions near the convoy, or farther out before missiles reach it.

Salvo

All missiles one Taiwanese battery fires at one convoy in a day.

Tons

US short tons (2,000 lb).

---
