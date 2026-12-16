# ZeroDay sweeps

Source: `/var/home/qyfs/GoogleDrive/Presentations/ZeroDay sweeps/ZeroDay sweeps.html` (31 slides). ZeroDay sensitivity sweeps across 14 campaign phases (28 slides) plus 3 M17b scripted-commander slides (29–31).

---

## Slide 1 — Decoys matter far more than how full the ferries are
*ID: `s1`*

Decoys matter far more than how full the ferries are

SEALIFT · Main 1 of 6

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

No decoys

Decoy ships per convoy: up to 6 → 0

−50

Big ferries carry one battalion

Load of 12 larger-rated ferries: 2 battalions → 1

−8

All large ferries carry two

Load of the other 12 ferries: 1 battalion → 2

+4

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 1
> Each day it decides which waiting PLA brigades and supplies sail, on which ships, and with how many escorts and decoys.
> No decoys: -50.4 battalions (95% interval -55.1 to -45.7). In the game decoys draw anti-ship missiles away from troop ships and are the first ships to hit mines. Without them those hits can fall on loaded ships, drowning battalions and sinking lift needed for later trips.
> Big ferries carry one battalion: -8.4 battalions (95% interval -14.0 to -2.9). Halving the load of 12 ferries removes 12 of about 67 battalion-loads of main-fleet lift, so later brigades wait for ships to come back. Inferred from the rules, not traced in the runs.
> All large ferries carry two: +4.3 battalions (95% interval -0.1 to +8.7). Twelve more battalion-loads of lift let brigades sail sooner. The measured gain is small and its range (-0.1 to +8.7 battalions) just includes zero; a likely reason is that lift for amphibious troops, losses and unloading still limit the flow. That reason is inferred.

---

## Slide 2 — Sealift sources: the decoy count has none, either way
*ID: `s2`*

Sealift sources: the decoy count has none, either way

SEALIFT · Main 1 of 6

*[Image: Dahm's map of civilian ship tracks in the 24-26 September 2023 PLA amphibious landing exercise. It names ferries and cargo ships; none is labelled a decoy.]*

Ships in a 2023 PLA landing exercise; no decoys listed (Dahm 2024, Fig. 26)

*[Image: four RO-RO ferries, five deck cargo ships ... one general cargo ship]*

*[Image: an equal number of decoys and escorts]*

No decoys

up to 6 → 0

Dahm, CMSI Report 35, 2024, p. 31

For contrast: CSIS, First Battle of the Next War, 2023, p. 135

*[Image: The Chinese civilian passenger and vehicle ferry Sheng Sheng 2 (Weihai Haida) alongside in a city harbour. It is not on Kennedy's list of modified ferries. Cropped and resized from the original.]*

Sheng Sheng 2, a Chinese civilian ferry, 2020 (Ffggss, CC BY-SA 4.0)

*[Image: conservative estimate ... This places one battalion on each vessel]*

Big ferries carry one battalion

2 battalions → 1

Kennedy, "RO-RO Ferries," CIMSEC, 2023

*[Image: Ferry Bo Hai Bao Zhu docked to a semi-submersible barge, with military trucks on a floating causeway, Dacheng Bay. Dahm's Figure 21, a frame from a PLA recruiting video with his labels. He dates the scene to probably May or June 2022.]*

Ferry Bo Hai Bao Zhu at a floating causeway (PLA video, in Dahm 2024, Fig. 21)

*[Image: some of the larger vessels could likely carry up to two battalions if the PLA accepts the risk]*

*[Image: ferries (capacity ~150 vehicles each)]*

All large ferries carry two

1 battalion → 2

Kennedy, "RO-RO Ferries," CIMSEC, 2023

Dahm, CMSI Report 35, 2024, p. 14

**Speaker Notes:**

> #### Notes, slide 2
> No decoys. How we got the number: No figure: no decoy vessel is recorded in the 2021-2023 PLA exercises Dahm describes, so 6 becomes 0. Caveat: This is the largest effect in these two phases (-50 battalions), yet neither the 6 nor the 0 rests on a count. Absence from the open record does not prove the PLA has no decoys.
> Big ferries carry one battalion. How we got the number: Kennedy's conservative one battalion per ferry x 2,200 short tons = 2,200, against 4,400 in the base. Caveat: Kennedy's estimate is for ferries with ramps modified to launch amphibious vehicles; it is applied to unmodified ferries by analogy. He also allows two battalions on larger ships, which supports the base.
> All large ferries carry two. How we got the number: Dahm's 150 vehicles per ferry / about 59 vehicles per battalion = about 2.5; the case takes Kennedy's upper figure of 2 x 2,200 = 4,400 short tons. Caveat: The 59 vehicles per battalion comes from splitting Dahm's two brigades into the project's 11-battalion brigades. Dahm's own battalion is larger: by his count 1,300 vehicles are eight battalions, so a 150-vehicle ferry would carry about one.
> Where the base values come from: Ferry loads: the project's own calibration, not a sourced figure. 12 of the 24 unmodified ferries carry one battalion-equivalent (2,200 short tons) and 12 carry two (4,400), chosen so six brigades fit (data/evidence/audit.md line 59; data/evidence/six-brigade-amphibious-lift.md; data/equipment/ship_types.json). Decoys: up to 6 per convoy, unsourced; data/rules/phases/sealift.json labels it a model assumption.

---

## Slide 3 — More minesweepers or fewer Harpoons each add 25+ battalions
*ID: `s3`*

More minesweepers or fewer Harpoons each add 25+ battalions

ANTI-SHIP FIRE · Main 2 of 6

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

PLA commits 30 minesweepers

Minesweepers, each clearing 1 mine a day: 6 → 30

+28

Only the 2027 Harpoon delivery arrives

Mobile Harpoon missiles: 384 → 128

+25

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 3
> Which surviving Taiwanese coastal batteries, ships and F-16s fire how many missiles at each crossing convoy, and how many mines each convoy meets off its beach.
> PLA commits 30 minesweepers: +27.5 battalions (95% interval +23.5 to +31.5). Convoys meet fewer mines. In three paired runs, mines met fell from 49-53 to 25 a campaign, and mine hits that sank a ship from 36-43 to 19-23.
> Only the 2027 Harpoon delivery arrives: +25.3 battalions (95% interval +19.8 to +30.8). Taiwan has 256 fewer missiles to fire at the crossing convoys. In three paired runs, missile hits on the convoys fell by about half.

---

## Slide 4 — Anti-ship fire sources: two counts from 2026
*ID: `s4`*

Anti-ship fire sources: two counts from 2026

ANTI-SHIP FIRE · Main 2 of 6

*[Image: Chinese Navy mine countermeasures ship, hull number 832, moored and dressed with flags at Shanghai on 2 May 2009. The Commons page does not state its class.]*

Chinese mine countermeasures ship 832, Shanghai, 2009; class not confirmed (Hugh Llewelyn, CC BY-SA 2.0)

*[Image: x 4 + 10; x 12; x 4]*

*[Image: x 4 + 10; x 12; x 4]*

PLA commits 30 minesweepers

6 → 30

H. I. Sutton, Covert Shores, 26 January 2026

*[Image: A Royal Danish Navy Scania truck with four raised Harpoon launch tubes, about 2002. It is the same idea as Taiwan's system (truck, four Harpoons), but not Taiwan's vehicle.]*

Danish, not Taiwanese, truck-mounted Harpoon, about 2002 (Marinens Biblioteks Arkiv; heb)

*[Image: 32 Harpoon Coastal Defense Systems with 128 missiles next year]*

Only the 2027 Harpoon delivery arrives

384 → 128

Lo and Chin, Taipei Times, 11 March 2026, p. 1

**Speaker Notes:**

> #### Notes, slide 4
> PLA commits 30 minesweepers. How we got the number: 4 Type 081 + 10 Type 081A + 16 Type 082/082I = 30 sweepers, each still clearing 1 mine a day. Caveat: The 1 mine per sweeper per day is unsourced and the result scales with it. The case leaves out Sutton's 10+ minehunters and 15+ inshore sweeping drones. No sweeper can be sunk in the game.
> Only the 2027 Harpoon delivery arrives. How we got the number: 128 missiles at 4 per launcher = 32 launchers; over 16 batteries that is 2 launchers and 8 missiles each, against 6 and 24. Caveat: The 2027 delivery is a plan reported in March 2026, not a completed delivery, and the case only fits a war in 2027. Spreading 2 launchers to each of 16 batteries is a modelling choice.
> Where the base values come from: Harpoon: 16 mobile batteries of 6 launchers and 24 missiles (96 launchers, 384 missiles) in data/counters/roc/coastal_batteries.json. data/evidence/audit.md says the missile assignments and stocks are USER-authored; the starting point is the 100 launchers (10/40/40/10 by theatre) in data/sources/hexcombat/coastal_defence/grouping_spec.json. Minesweepers: 6 sweepers clearing 1 mine each a day, in data/scenarios/golden_inputs.json and design/05-anti-ship-fire.md; both unsourced.

---

## Slide 5 — One day faster or slower moves about 12 battalions
*ID: `s5`*

One day faster or slower moves about 12 battalions

FLEET RETURN · Main 3 of 6

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

Normandy pace, unadjusted

Days from leaving Taiwan's coast to ready again: 3 → 5

−22

Normandy pace, beach day removed

Days from leaving Taiwan's coast to ready again: 3 → 4

−13

PLA 2023 exercise pace

Days from leaving Taiwan's coast to ready again: 3 → 2

+12

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 5
> It decides how many days after unloading and leaving Taiwan's coast a surviving, undamaged ship is ready to sail again.
> Normandy pace, unadjusted: -21.9 battalions (95% interval -23.9 to -20.0). Two extra days per cycle cut the number of crossings further, so fewer brigades sail. Inferred from the rules.
> Normandy pace, beach day removed: -12.6 battalions (95% interval -14.4 to -10.9). Ships are ready a day later after unloading, so they make fewer crossings. The beach day comes off because the game plays unloading separately. Inferred from the rules.
> PLA 2023 exercise pace: +12.3 battalions (95% interval +8.7 to +15.9). Ships are ready a day sooner after unloading, so they make more crossings in 31 days. Inferred from the rules.

---

## Slide 6 — Fleet return sources: a PLA exercise and Normandy
*ID: `s6`*

Fleet return sources: a PLA exercise and Normandy

FLEET RETURN · Main 3 of 6

*[Image: USS LST-55 and LST-61 with other vessels unloading at low tide at Normandy, barrage balloons overhead and trucks ashore, June 1944. Cropped and resized from the original.]*

US landing ships unloading at Normandy, June 1944 (Steck, US Army SC 190631, public domain)

*[Image: 3.8 trips]*

Normandy pace, unadjusted

3 → 5

US Navy Medical Department at War, 1946, p. 739

*[Image: USS LST-388 aground at low tide on a Normandy beach with bow doors open, 12 June 1944. Cropped and resized from the original.]*

USS LST-388 unloading at Normandy, 12 June 1944 (US Navy, public domain)

*[Image: seven cross-channel trips]*

*[Image: LSTs in area 23 hours]*

Normandy pace, beach day removed

3 → 4

"USS LST-288," Wikipedia (from the US Navy's DANFS), accessed 2026

US Fleet (COMINCH), Invasion of Northern France, 1944, p. 5-7

*[Image: Dahm's map of the 18-21 August 2023 lift: two ferries made two round trips Xiamen-Guang'ao on 19-21 August, four deck cargo ships made two round trips Xiamen-Gulei on 18-20 August, and two more ferries came one way from Dandong.]*

Two round trips along the Chinese coast, August 2023 (Dahm 2024, Fig. 13)

*[Image: conducting two rapid round-trip lifts over three days.]*

PLA 2023 exercise pace

3 → 2

Dahm, CMSI Report 35, 2024, p. 2

**Speaker Notes:**

> #### Notes, slide 6
> Normandy pace, unadjusted. How we got the number: About 20 days (5 to 25 June) / 3.8 trips = 5.3 days, taken as 5. Caveat: Low confidence: the figure is a whole round trip including time off the beach, which the game already plays separately, and the 20-day window is inferred. Other windows give up to 6.8 days.
> Normandy pace, beach day removed. How we got the number: 32 days / 7 trips = 4.6 days, less about 1 day (23 hours) off the beach = 3.6, rounded to 4. Caveat: The trip count is one ship's record, read through Wikipedia. Normandy had Allied air superiority and a 60-100 mile crossing.
> PLA 2023 exercise pace. How we got the number: 3 days / 2 round trips = 1.5 days, rounded up to 2 whole days. Caveat: The exercise figure is a whole round trip including time in port, unopposed and port to port; the game's wait starts only after unloading.
> Where the base values come from: Inherited from the predecessor game HexCombat, whose scenario file sets 3 turns; no published source.

---

## Slide 7 — Dropping fewer airborne brigades costs 15 to 22 battalions
*ID: `s7`*

Dropping fewer airborne brigades costs 15 to 22 battalions

AIR INSERTION · Main 4 of 6

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

Parachute drops stop after two lifts

Brigades arriving by air: 8 → 5

−22

Only light parachute brigades drop

Brigades arriving by air: 8 → 6

−15

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 7
> Decides which parachute and helicopter brigades land on Taiwan each day, and how many aircraft and battalions are lost on the way in.
> Parachute drops stop after two lifts: -21.5 battalions (95% interval -22.9 to -20.1). Three parachute brigades of eight battalions each, 24 in all, never fly, and the result falls almost one for one: -21.5 battalions ashore on day 31 (range -22.9 to -20.1). That sea landings do not make up the gap is inferred from the totals.
> Only light parachute brigades drop: -14.5 battalions (95% interval -16.0 to -13.0). The two mechanized parachute brigades, 16 battalions, never fly, and the result falls almost one for one: -14.5 battalions ashore on day 31 (range -16.0 to -13.0). That sea landings do not make up the gap is inferred from the totals.

---

## Slide 8 — Air insertion sources: two readings of one airlift estimate
*ID: `s8`*

Air insertion sources: two readings of one airlift estimate

AIR INSERTION · Main 4 of 6

*[Image: A Y-20A heavy transport parked on static display at the Changchun air show, 21 September 2025, seen from the front.]*

Y-20A heavy transport, Changchun air show, 2025 (颐园居, CC BY-SA 4.0)

*[Image: These numbers indicate the PLA would need to double the size of its current airlift fleet to transport the majority of the PLAAF Airborne Corps in two trips. The PLA would likely also require even more aircraft to sustain]*

*[Image: airborne forces beyond the initial 24 to 48 hours of combat operations]*

Parachute drops stop after two lifts

8 → 5

Lee, in Crossing the Strait, NDU Press, 2022, p. 209

Lee, in Crossing the Strait, NDU Press, 2022, p. 210

*[Image: A ZBD-03 airborne infantry fighting vehicle on outdoor display with its parachute packs and airdrop rigging fitted, 21 September 2025.]*

ZBD-03 airborne fighting vehicle rigged for parachute drop, 2025 (颐园居, CC BY-SA 4.0)

*[Image: the PLA could deliver either 1 mechanized brigade combat element consisting of 2,300 combat personnel and 120 ZBD-03 armored fighting vehicles or 2 light brigade combat elements consisting of 5,240 combat personnel]*

Only light parachute brigades drop

8 → 6

Lee, in Crossing the Strait, NDU Press, 2022, p. 209

**Speaker Notes:**

> #### Notes, slide 8
> Parachute drops stop after two lifts. How we got the number: Lee frames the lift in 'two trips' and 24 to 48 hours; the case keeps what the game lands in its first two lifts (127th, 128th, 131st) and drops the 133rd, 134th and 130th. Chosen, not computed. Caveat: Lee does not say drops stop after two trips; he says the fleet would have to double to move most of the corps in two. This is our reading of him, and his fleet count is from 2020, smaller than the game's.
> Only light parachute brigades drop. How we got the number: Lee: one lift carries 2 light brigade elements or 1 mechanized; two lifts x 2 light = 4 light brigades (127th, 128th, 130th, 131st), so the mechanized 133rd and 134th stay home. Chosen, not computed. Caveat: Lee does not say drops stop after two trips, or that the PLA would leave its mechanized brigades behind; both are our reading of his lift figures.
> Where the base values come from: The list and order of brigades to drop is a model assumption, so unsourced: data/scenarios/drop_plan.json says 'Model assumption: northern drop destinations in fixed brigade priority order'. The brigades and their types are sourced from Lee 2022, the DoD China report 2023 and Chinese Wikipedia; the transport fleet of 141 aircraft is from IISS Military Balance 2026. Aircraft loads, battalion weights and 80% availability are the project's assumptions built on those sources. Files: data/evidence/airborne-lift.md, data/evidence/audit.md and design/09-air-insertion.md in the same tree.

---

## Slide 9 — Getting past the escorts matters more than how easily ships sink
*ID: `s9`*

Getting past the escorts matters more than how easily ships sink

CROSSING LOSSES · Main 5 of 6

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

Escorts do only as well as in past wars

Locked missiles that hit, in play: about 35% → 62%

−17

One hit in four sinks a merchant ship

Chance a Harpoon hit sinks it: 65% → 25%

+9

Merchant ships sink at Tanker War rate

Chance a Harpoon hit sinks it: 65% → 34%

+5

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 9
> Decides which ships in each crossing convoy are sunk or damaged by Taiwan's anti-ship missiles and mines, and how many battalions drown with them.
> Escorts do only as well as in past wars: -16.9 battalions (95% interval -21.9 to -12.0). More missiles get past the escorts, so more ships sink. The rule gives any missile an escort engages a 32% chance, against about 5% if every escort layer engages it (18% for the HF-3). In the base game big volleys swamp the escorts, so about 35% of locked missiles already hit; here about 62% do. Those two shares come from three paired runs, so treat them as approximate.
> One hit in four sinks a merchant ship: +9.2 battalions (95% interval +5.5 to +12.8). A hit ship that stays afloat still delivers its cargo in the game, so fewer sinkings mean fewer drowned battalions: +9.2 battalions ashore on day 31 (range 5.5 to 12.8). The causal link is read from the rules, not traced in the runs.
> Merchant ships sink at Tanker War rate: +5.3 battalions (95% interval +2.0 to +8.6). A hit ship that stays afloat still delivers its cargo in the game, so fewer sinkings mean fewer drowned battalions: +5.3 battalions ashore on day 31 (range 2.0 to 8.6). The causal link is read from the rules, not traced in the runs.

---

## Slide 10 — Crossing losses sources: the record of ships hit by missiles
*ID: `s10`*

Crossing losses sources: the record of ships hit by missiles

CROSSING LOSSES · Main 5 of 6

*[Image: The destroyer HMS Glamorgan at Portsmouth in August 1982, with the wrecked hangar area where a shore-launched Argentine Exocet hit. Schulte counts this as a defended target: she fired a Sea Cat missile at the Exocet and missed (incident 17).]*

HMS Glamorgan, 1982: fired at the incoming Exocet, still hit (Hugh Llewelyn, CC BY-SA 2.0)

*[Image: A probability of hit from defended targets is calculated as 32 hits divided by 121 total firings for a probability of hit equal to 0.264]*

*[Image: = 0.320]*

Escorts do only as well as in past wars

about 35% → 62%

Schulte, NPS thesis, 1994, p. 17

Schulte, NPS thesis, 1994, p. 20

*[Image: The bulk carrier True Confidence burning at the stern but afloat in the Gulf of Aden after a Houthi anti-ship ballistic missile hit, 6 March 2024. Later press reports describe her being towed away.]*

Bulk carrier True Confidence, 2024: hit by a missile, still afloat (US Central Command, public domain)

*[Image: 57.5 42 12]*

One hit in four sinks a merchant ship

65% → 25%

Schulte, NPS thesis, 1994, Table 1, p. 16

*[Image: The US-flagged Kuwaiti tanker Sea Isle City under way and undamaged, 8 August 1987. Cropped from the original.]*

Tanker Sea Isle City, August 1987, hit that October (a tanker, not a freighter) (US Navy, public domain)

*[Image: 34 percent of freighters.]*

Merchant ships sink at Tanker War rate

65% → 34%

Strauss Center, citing Navias and Hooton, Tanker Wars, 1996, p. 183

**Speaker Notes:**

> #### Notes, slide 10
> Escorts do only as well as in past wars. How we got the number: 32 hits from 121 missiles fired at defended ships = 26.4%; divided by the 82.7% chance a missile finds its target = 32%. Caveat: History's defended ships were mostly warships of 1967-1991 defending themselves, not cargo ships behind modern escorts. The record also already includes decoys, which the game counts separately, so deception counts twice.
> One hit in four sinks a merchant ship. How we got the number: 12 ships sunk from 57.5 hits = 21%; the game cannot go that low with a Harpoon, so hull vulnerability goes from 0.8 to its floor of 0, which gives 25%. Caveat: These are mostly Exocet hits on undefended merchant ships, and 25% still sinks ships slightly more often than the 21% in the record. The change also makes these ships harder to sink with mines (45% per mine hit, was 85%).
> Merchant ships sink at Tanker War rate. How we got the number: 34% of freighters attacked were lost; sink chance = (hull vulnerability + warhead lethality 0.5) / 2, so vulnerability falls from 0.8 to 0.18. Caveat: The 34% is per ship attacked, not per missile hit, mixes weapons, and counts ships written off as total losses as sunk. The change also makes these ships harder to sink with mines (54% per mine hit, was 85%).
> Where the base values come from: Merchant hull vulnerability of 0.8: a 'High' vulnerability label in the earlier TaiwanDefenseRefactor model, converted to a number (Low/Medium/High = 0.2/0.5/0.8) and extended to some civilian types as the author's own placeholder. No combat record behind it. Interception chances (70% long-range, 60% per close-range attempt; 50% and 40% against the HF-3): the author's placeholders. Ship self-defence ratings also come mostly from that model. Files: data/evidence/audit.md (section 'Crossing losses ratings'), data/equipment/ship_types.json, data/equipment/munitions.json, data/rules/phases/crossing_losses.json and design/06-crossing-losses.md in the same tree.

---

## Slide 11 — Locating units before the war matters more than searching later
*ID: `s11`*

Locating units before the war matters more than searching later

ISR · Main 6 of 6

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

PLA locates units as Israel did in 2006

Mobile units located on day 1: 10% → 50%

+17

PLA search as poor as the Scud hunt

Daily chance to find an exposed battery: 37% → 19%

−2

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 11
> Which Taiwanese units the PLA locates each day, and so can strike.
> PLA locates units as Israel did in 2006: +16.6 battalions (95% interval +12.0 to +21.3). The PLA starts the war knowing where far more of Taiwan's mobile units are and can strike them in the first three days, so fewer should survive to contest the crossing. The last step is inferred from the rules, not traced in the campaign records.
> PLA search as poor as the Scud hunt: -2.5 battalions (95% interval -4.7 to -0.2). PLA search finds fewer of Taiwan's hidden brigades, air squadrons and ship groups, so fewer are struck and slightly fewer PLA battalions get ashore. The case file attributes the move to those units, not coastal batteries; the link from survival to battalions ashore is inferred.

---

## Slide 12 — ISR sources: Lebanon in 2006 and the Scud hunt
*ID: `s12`*

ISR sources: Lebanon in 2006 and the Scud hunt

ISR · Main 6 of 6

*[Image: A Fajr-5 rocket launcher truck at a parade in Shahreza, Iran, September 2018. The source describes the 2006 strike as one on Hezbollah's Fajr missiles, but on stationary launchers in houses, not trucks like this.]*

Fajr-5 rocket launcher on parade in Iran, 2018 (Mehdi Maleki, Mehr News, CC BY 4.0)

*[Image: estimates vary from one-half to two-thirds]*

PLA locates units as Israel did in 2006

10% → 50%

Harel and Issacharoff, 34 Days, 2008, p. 91

*[Image: A Scud missile raised on its launcher truck among bushes, set up by the opposing force in Exercise Roving Sands, Roswell, New Mexico, 26 April 1997. It is not Iraq in 1991.]*

Scud launcher hidden in brush, US exercise, New Mexico, 1997 (US Navy, public domain)

*[Image: forty-two occasions; In only eight of these cases]*

PLA search as poor as the Scud hunt

37% → 19%

Keaney and Cohen, Gulf War Air Power Survey: Summary Report, 1993, p. 87

**Speaker Notes:**

> #### Notes, slide 12
> PLA locates units as Israel did in 2006. How we got the number: Two-thirds found in the first two days; with 50% on day 1 and 33% on day 2, 1 - (0.50 x 0.67) = two-thirds. Caveat: The same page of the source says the launchers hit were "stationary", hidden in homes after a six-year intelligence effort; the game applies the rate to all of Taiwan's mobile units (90 on day 1). It is also the top of a one-half to two-thirds range, and the two-day reading is a convention.
> PLA search as poor as the Scud hunt. How we got the number: 8 of 42 observed launches = 19%; the search weight that gives 19% for an exposed battery under full reconnaissance is 0.09, against 0.20. Caveat: The 37% and 19% are for an exposed battery. The result comes mostly from hidden units, which the rules put at about 29% a day in the base and 14% here.
> Where the base values come from: Opening compromise, 10% on day 1: data/scenarios/golden_inputs.json, sourced in data/evidence/audit.md to Zabrodskyi et al., Preliminary Lessons in Conventional Warfighting (RUSI, 2022), p. 24. I checked that page in lore (@zabrodskyi2022preliminary): "the estimated percentage for mobile air-defence sites was only about 10%" engaged in the first 48 hours. Search weight for medium-signature units, 0.20: data/rules/phases/isr.json and design/01-isr.md; unsourced.

---

## Slide 13 — Ports wrecked like Cherbourg cost the PLA 12 battalions
*ID: `s13`*

Ports wrecked like Cherbourg cost the PLA 12 battalions

LANDING POINTS · Backup 1 of 8

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

Ports wrecked like Cherbourg

Days to reopen a port, 4 battalions working: 10 → 75

−12

Ports opened like Antwerp

Days to reopen a port, 4 battalions working: 10 → 17

−4

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 13
> Decides how much cargo each beach, captured port and captured airfield can accept today, as PLA logistics battalions ashore repair the ports.
> Ports wrecked like Cherbourg: -12.1 battalions (95% interval -14.4 to -9.9). No port is fully repaired inside the 31 days, so captured ports add little capacity. Inferred from the rules.
> Ports opened like Antwerp: -4.2 battalions (95% interval -5.9 to -2.4). Captured ports take about a week longer to reach full capacity, so some troops and supplies land later. The size of the effect is measured; this explanation is inferred from the rules.

---

## Slide 14 — Landing points sources: two captured ports, 1944
*ID: `s14`*

Landing points sources: two captured ports, 1944

LANDING POINTS · Backup 1 of 8

*[Image: The wrecked Gare Maritime (ocean liner terminal) at Cherbourg, with rubble, scattered timber and a line of open rail wagons in front. 1280 x 964 px.]*

Cherbourg's wrecked liner terminal, 1944 (CRBN / US National Archives, public domain)

*[Image: charging approximately 6,000 tons per day. By mid-September it was handling double this volume.]*

Ports wrecked like Cherbourg

10 → 75

Ruppenthal, Logistical Support of the Armies, Vol. II, 1959, p. 78

*[Image: Cargo ships alongside a quay at Antwerp, with a dockside crane, rail tracks and loaded wagons. Landscape crop of a portrait photograph in the cited book. 1403 x 1040 px.]*

Ships discharging cargo for rail, Antwerp, 22 December 1944 (Ruppenthal 1959, p. 112)

*[Image: and in the second week of December the port was already averaging 19,000 tons per day]*

*[Image: This was now changed to 22,500 and 17,500 tons respectively, exclusive of]*

Ports opened like Antwerp

10 → 17

Ruppenthal, Logistical Support of the Armies, Vol. II, 1959, p. 110

Ruppenthal, Logistical Support of the Armies, Vol. II, 1959, p. 109

**Speaker Notes:**

> #### Notes, slide 14
> Ports wrecked like Cherbourg. How we got the number: 6,000 tons a day 38 days after engineers arrived is half the 12,000-ton plateau; the game's repair curve then gives 76 days to full, times 4 battalions = 304, rounded to 300. Caveat: Cherbourg had more than four battalions at work, so matching its time with four is generous to the PLA. The 38 days also include mine clearance.
> Ports opened like Antwerp. How we got the number: 19,000 tons a day about 13 days after opening is 84% of the 22,500-ton US allocation; the game's repair curve then gives 17.3 days to full, times 4 battalions = 69. Caveat: Counts only the days after the port opened on 28 November 1944 and leaves out the 85 days between its capture and that opening. It measures how fast a port organization builds up in a lightly damaged port more than it measures repair. The 19,000 tons a day did not last: it fell to 13,700 for the rest of December (p. 113).
> Where the base values come from: Unsourced. Each port needs 40 battalion-days of repair, which is 10 days at the limit of four logistics battalions, to reach 11,000 short tons a day. data/counters/roc/landing_points.json labels it 'model assumption: port restoration'; design/07-landing-points.md states it without a published source.

---

## Slide 15 — Beaches at their July 1944 pace add 15 battalions
*ID: `s15`*

Beaches at their July 1944 pace add 15 battalions

LANDING · Backup 2 of 8

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

Normandy, July 1944

Tons a day at a main beach: 8,800 → 12,250

+15

Normandy, first fortnight

Tons a day at a main beach: 8,800 → 7,005

−5

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 15
> Unloads ships and transport aircraft at beaches, ports and airfields, up to each site's daily tonnage limit, which sets how many battalions get ashore.
> Normandy, July 1944: +14.6 battalions (95% interval +11.6 to +17.5). Every beach unloads roughly 40 to 50% more each day, so battalions waiting offshore get ashore sooner and more arrive by day 31. The size of the effect is measured; this explanation is inferred from the rules.
> Normandy, first fortnight: -5.2 battalions (95% interval -7.2 to -3.3). The four main beaches unload about 20% less and the five smaller ones about 9% more, and the loss at the main beaches outweighs the gain. The size of the effect is measured; this explanation is inferred from the rules.

---

## Slide 16 — Landing sources: Omaha and Utah unloading records
*ID: `s16`*

Landing sources: Omaha and Utah unloading records

LANDING · Backup 2 of 8

*[Image: A large pool of US Army trucks on the sand with cranes behind them and many ships offshore. 1398 x 738 px. The book gives no date and does not name the beach.]*

Trucks waiting to be loaded at a beach transfer point (Ruppenthal 1953, p. 412)

*[Image: 1–7: 133,506 / 79,652 / 53,854; 8–14: 112,953 / 74,674 / 38,279; 15–21: 116,548 / 84,095 / 32,453; 22–28: 108,625 / 67,773 / 40,852 (July; Total / Omaha / Utah)]*

Normandy, July 1944

8,800 → 12,250

Ruppenthal, Logistical Support of the Armies, Vol. II, 1959, Table 1, p. 57

*[Image: A truck driving off a Rhino ferry (a motorized pontoon barge) onto a beach, with a bulldozer and groups of soldiers on the shore. About 1377 x 916 px. The book gives no date and does not name the beach.]*

Rhino ferry unloading trucks onto a Normandy invasion beach (Ruppenthal 1953, p. 395)

*[Image: D+12 18 159,350 116,065 72.8 94,300 68,799 65,050 47,266]*

Normandy, first fortnight

8,800 → 7,005

Ruppenthal, Logistical Support of the Armies, Vol. I, 1953, Table 7, p. 417

**Speaker Notes:**

> #### Notes, slide 16
> Normandy, July 1944. How we got the number: Four weeks of July discharge, divided by 28 days and converted to short tons: Omaha 306,194 long tons = 12,250 a day; Utah 165,438 = 6,620 a day. Caveat: This is the rate of an organized beach from about four weeks after the landing, applied here from the first day. The figures also leave out vehicles and bulk fuel, and Omaha had a wider front than Taiwan's beaches. The game counts handling work, not plain cargo weight.
> Normandy, first fortnight. How we got the number: Cumulative discharge by 18 June 1944, divided by the 11 recorded days and converted to short tons: Omaha 68,799 long tons = 7,005 a day; Utah 47,266 = 4,813 a day. Caveat: It holds the slow opening rate for the whole campaign, so it is a pessimistic bound. The figures cover supplies only, since vehicles are counted separately. The game counts handling work, not plain cargo weight.
> Where the base values come from: No published source found. The four main landing beaches handle 8,800 short tons a day and the five smaller 'exercise site' beaches 4,400. The values in data/counters/roc/landing_points.json come from data/sources/hexcombat/geography/beaches.json, a file carried over from an earlier game (HexCombat), which gives the rates without citing anything.

---

## Slide 17 — Stockpiling more supply ashore leaves less room for troops
*ID: `s17`*

Stockpiling more supply ashore leaves less room for troops

SUPPLY · Backup 3 of 8

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

Seven days, the Overlord plan

Days of supply kept ashore: 3 → 7

−11

Five days, First Army's fuel

Days of supply kept ashore: 3 → 5

−8

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 17
> Feeds the PLA brigades ashore from one island-wide stockpile and sets how large a stockpile the PLA tries to keep, which decides how much shipping carries supplies instead of troops.
> Seven days, the Overlord plan: -11.2 battalions (95% interval -13.8 to -8.6). Supply cargo gets ships before troops do, so a bigger stockpile target takes ships and unloading capacity away from battalions. The priority is a game rule; that it explains the whole effect is inferred.
> Five days, First Army's fuel: -7.6 battalions (95% interval -9.8 to -5.4). Same as the 7-day case but smaller: supply cargo gets ships before troops do, so the larger target displaces battalions. The priority is a game rule; that it explains the whole effect is inferred.

---

## Slide 18 — Supply sources: the Overlord plan and First Army
*ID: `s18`*

Supply sources: the Overlord plan and First Army

SUPPLY · Backup 3 of 8

*[Image: US soldiers working from a truck on a large stack of packaged ammunition in an open field. 1378 x 854 px. The book gives no date or place.]*

US troops stacking ammunition in an open field (Ruppenthal 1953, p. 526)

*[Image: Army levels were to be maintained throughout at 7 days of supply and 7 units of fire.]*

Seven days, the Overlord plan

3 → 7

Ruppenthal, Logistical Support of the Armies, Vol. I, 1953, p. 307

*[Image: Rows of hundreds of jerricans in a field being filled from tanker trucks by a US quartermaster gasoline supply company. 1280 x 1023 px.]*

US quartermaster troops filling jerricans from tankers, July 1944 (US Army Signal Corps, via PhotosNormandie, CC BY-SA 2.0)

*[Image: 5 days of POL,]*

Five days, First Army's fuel

3 → 5

Ruppenthal, Logistical Support of the Armies, Vol. I, 1953, p. 404

**Speaker Notes:**

> #### Notes, slide 18
> Seven days, the Overlord plan. How we got the number: Read directly from the plan: army stocks held at 7 days of supply = a 7-day target. Caveat: In the game a bigger stockpile is nearly all cost, because short supply does not weaken a brigade in combat. The 7 days was also a planned level, and the planners said it needed landings 50% above daily needs.
> Five days, First Army's fuel. How we got the number: Read directly from First Army's estimate on 18 June 1944: 5 days of fuel ashore = a 5-day target. Caveat: This is what First Army happened to hold during an unloading shortfall, not a target. Choosing fuel is a judgement: the same sentence gives about 3 units of fire of ammunition, which would support the base value of 3.
> Where the base values come from: Unsourced. The PLA aims for 3 days of combat supply ashore. data/rules/phases/supply.json cites only design/12-supply.md, which states the value without a published source.

---

## Slide 19 — The largest bombardment effect rests on a disputed claim
*ID: `s19`*

The largest bombardment effect rests on a disputed claim

BOMBARDMENT · Backup 4 of 8

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

Israel's disputed 90% claim

Mobile battery loss chance per package: 30% → 90%

+11

Kosovo ground checks

Mobile battery loss chance per package: 30% → 5%

−6

Schulte's defended-ship record

Ship removal chance per package: 50% / 70% → 71%

+4

GAO F-117 lower hit estimate

Fixed-site loss chance per package: 30% → 41%

+3

Lancet video tally analogy

Mobile battery loss chance per package: 30% → 20%

−2

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 19
> Each day this phase decides which found Taiwanese units, ships and aircraft survive PLA strikes, and how much ammunition and aircraft effort is spent. These five cases change the assumed removal chance for found targets. Effects below are changes in PLA battalions ashore on day 31 relative to the base. The supplied 95% intervals describe the sweep results; they do not validate the historical analogies.
> Israel's disputed 90% claim: +10.62 battalions (95% interval +7.03 to +14.22). Inferred from the rules, not traced in campaign records: more found coastal batteries are removed, leaving fewer to threaten shipping; more PLA battalions can survive to day 31.
> Kosovo ground checks: -5.50 battalions (95% interval -8.57 to -2.43). Inferred from the rules, not traced in campaign records: fewer found mobile coastal batteries are removed, so more remain able to threaten shipping and fewer PLA battalions survive ashore.
> Schulte's defended-ship record: +4.12 battalions (95% interval +1.33 to +6.92). Inferred from the rules, not traced in campaign records: the main change is to small surface ships, whose removal chance rises from 50% to 71%; large ships change only from 70% to 71%. Fewer surviving defenders can threaten shipping.
> GAO F-117 lower hit estimate: +2.92 battalions (95% interval +0.44 to +5.41). Inferred from the rules, not traced in campaign records: a higher destruction chance removes more found fixed coastal sites. Fewer surviving coastal missile sites can threaten shipping, so more PLA battalions survive ashore.
> Lancet video tally analogy: -2.45 battalions (95% interval -4.30 to -0.60). Inferred from the rules, not traced in campaign records: fewer found mobile coastal batteries are removed than under the 30% base, leaving more to threaten shipping. The measured reduction in PLA strength ashore is smaller than under the Kosovo setting.

---

## Slide 20 — Bombardment sources: disputed claims and distant analogies
*ID: `s20`*

Bombardment sources: disputed claims and distant analogies

BOMBARDMENT · Backup 4 of 8

*[Image: IDF-released aerial still identified by its public caption as an attack on Katyusha rocket launchers, 23 July 2006.]*

*[Image: Such claims now seem to be exaggerated]*

Israel's disputed 90% claim

30% → 90%

Cordesman et al., Lessons of the 2006 War, 2007, p. 124

Photo: Israel Defense Forces, CC BY 2.0

*[Image: US Department of Defense aerial damage-assessment image labelled Destroyed Tank near Kamena Glava, Serbia, presented at a Pentagon briefing on 6 May 1999.]*

*[Image: Out of the 744 "confirmed" strikes ... found evidence of just 58.]*

Kosovo ground checks

30% → 5%

Barry & Thomas, The Kosovo Cover-Up, Newsweek, 15 May 2000

Photo: US Department of Defense, public domain

*[Image: External damage to USS Stark (FFG-31) after two Iraqi-launched Exocet hits in the Persian Gulf in May 1987.]*

*[Image: 32 hits divided by 121 total firings for a probability of hit equal to 0.264]*

Schulte's defended-ship record

50% / 70% → 71%

Schulte, Anti-Ship Cruise Missiles, 1994, p. 17

Photo: US Navy, public domain

*[Image: Ground crews service 37th Tactical Fighter Wing F-117A aircraft before deployment to Saudi Arabia for Operation Desert Shield, as described by the US Air Force public caption.]*

*[Image: Desert Storm ranged between 41 and 60 percent.]*

GAO F-117 lower hit estimate

30% → 41%

GAO, Desert Storm Air Campaign, 1997, p. 24

Photo: US Air Force, public domain

*[Image: ZALA Aero Lancet display photographed by Nickel nitride at Army-2020 on 27 August 2020.]*

*[Image: 2806 ... 738 were destroyed]*

Lancet video tally analogy

30% → 20%

Borisov, www1.ru, 12 Jan 2025, AI-translated article

Photo: Nickel nitride, CC0 1.0

**Speaker Notes:**

> #### Notes, slide 20
> Israel's disputed 90% claim. How the case author derived the number: The existing case adopts an IAF official's claimed 90% directly as a package-level battery loss probability. Cordesman p. 10 says 90%; p. 124 repeats more than 90% and questions it. No independent estimate is established by this passage. Main caveat: Cordesman calls the claim exaggerated. Its denominator is medium-range launchers actually used in combat, after firing; the game applies it to found coastal batteries. A single truck and a whole battery are different units.
> Kosovo ground checks. How the case author derived the number: The existing case divides 58 ground-evidenced strikes by 744 pilot-confirmed strikes (7.8%), then multiplies by its assumed four aircraft / six launchers and rounds to 5%. This is the case author's conversion, not a rate supplied by Newsweek. Main caveat: Evidence found on the ground per confirmed claim is not destruction per attempted strike. Removed wrecks, decoys and disputed assessments affect the ratio. The historical targets were armour and artillery; the four-to-six conversion adds another unvalidated assumption.
> Schulte's defended-ship record. How the case author derived the number: The existing case takes Schulte's 32 hits / 121 firings and uses 1 - (1 - 32/121)^4, rounded to 71%. This assumes four independent missiles and treats one hit as permanent removal for the campaign. Schulte reports averages of 1.2 hits to put a ship out of action and 1.8 to sink it (pp. x, 35). Main caveat: A missile hit is not assured permanent removal. Independence and the one-hit rule are model assumptions, and an average of 1.2 hits is not a one-hit probability. Schulte warns against extending his damage fit above 7,000 tons; the case note identifies Keelung as exceeding that limit.
> GAO F-117 lower hit estimate. How the case author derived the number: The existing case directly adopts 41%, the lower endpoint of GAO's 41-60% estimated probability of a target being hit from a planned F-117 strike. GAO defines a planned strike as tasking one or more bombs against a specific aimpoint (p. 24, footnote 18). Main caveat: GAO estimates hits per planned strike, not complete destruction per site or per bomb. Its comparison on p. 26 reports only 2 complete kills among 11 strategic air-defence targets assessed. The source also incorporates aborted missions; applying it to the game's packages changes the denominator.
> Lancet video tally analogy. How the case author derived the number: The existing case uses 738 destroyed / 2,806 reported launches (26.3%) and 738 / (2,806 - 417 unobserved) (30.9%). It averages these, applies its four-aircraft / six-launcher conversion, and rounds to the nearest five percentage points: 20%. The 77.7% headline includes damaged targets and is not the destruction fraction. Main caveat: A pro-Russian tally of published videos is a selected sample, not a census of launches. The denominator and outcome classifications are not independently audited here. Most targets are artillery, and a loitering munition is being used as an analogy for a strike package against a whole coastal battery.
> Where the base values come from: 30% for fixed and mobile coastal batteries; 70% for frigates and Keelung; 50% for smaller surface ships. These values are present in the read-only data/rules/phases/bombardment.json and repeated in design/03-bombardment.md. The rules point to sources/hexcombat/joint_fires_state/scenario.json#targeting_doctrine, but that source file is absent from this checkout. No empirical calibration for these probabilities was found in the available data/evidence/ or design chapter: unsourced. The historical references support the case inputs only to the limited extent described above.

---

## Slide 21 — No ground combat option moves the PLA by 10 battalions
*ID: `s21`*

No ground combat option moves the PLA by 10 battalions

GROUND COMBAT · Backup 5 of 8

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

Beach assaults as costly as Italy

PLA losses assaulting a beach: 1.0x → 4.6x

−9

Taiwan's army at 75% strength

Strength against similar PLA units: 100% → 75%

+5

Helicopters lost at Karbala's rate

Losses per flight: 0.15% → 3.3%

0

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 21
> Where both sides hold the same ground, it decides how many battalions each loses that day and how far the front line moves.
> Beach assaults as costly as Italy: -8.7 battalions (95% interval -12.8 to -4.6). The PLA loses battalions 4.6 times as fast while it is still fighting at the water's edge, so fewer survive ashore. Inferred from the rules, not traced in the campaign records.
> Taiwan's army at 75% strength: +5.5 battalions (95% interval +2.6 to +8.3). Weaker defenders inflict fewer PLA losses and give ground faster, so more PLA battalions survive ashore. Inferred from the rules, not traced in the campaign records.
> Helicopters lost at Karbala's rate: +0.0 battalions (95% interval -0.1 to +0.1). In three paired runs the PLA lost roughly 200 to 280 more aircraft, but the battles they support last only 6 to 9 days and firepower falls much more slowly than helicopter numbers. Rates double over enemy air defence units.

---

## Slide 22 — Ground combat sources: CSIS, Italy and Karbala
*ID: `s22`*

Ground combat sources: CSIS, Italy and Karbala

GROUND COMBAT · Backup 5 of 8

*[Image: British troops and vehicles of 128 Brigade, 46th Division coming ashore from LST 383 through smoke at Salerno, 9 September 1943]*

British troops land at Salerno, 9 September 1943 (Lt. Gade, IWM NA 6630, public domain)

*[Image: 417 ... 105 ... 3.45 ... 3.98-to-1]*

Beach assaults as costly as Italy

1.0x → 4.6x

Lawrence, Amphibious and River Crossing attacks in Italy 1943-44, Dupuy Institute blog, 2019

*[Image: Taiwan army soldiers with rifles and a machine gun climbing steps after a demonstration at a Taitung camp open day, 24 March 2012]*

Taiwan army soldiers after a demonstration, Taitung, 2012 (玄史生, CC BY-SA 3.0)

*[Image: 75 percent that of similar Chinese units]*

Taiwan's army at 75% strength

100% → 75%

CSIS, First Battle of the Next War, 2023, p. 75

*[Image: US Army AH-64 Apache on the ground with a soldier standing on the rotor hub, dated 19 March 2003; the archive title gives the unit as the 101st Aviation Battalion]*

US Army Apache, 19 March 2003; not from the Karbala raid (US DoD, public domain)

*[Image: 31 AH-64 Apaches; 1 Apache crashed after takeoff; 1 Apache shot down]*

*[Image: downed one Apache]*

Helicopters lost at Karbala's rate

0.15% → 3.3%

Wikipedia, 2003 attack on Karbala, revision of 25 November 2026

Newman, Ambush at Najaf, Air Force Magazine, October 2003

**Speaker Notes:**

> #### Notes, slide 22
> Beach assaults as costly as Italy. How we got the number: British attackers lost 3.98 men for every defender lost, at 3.45-to-1 force; the game gives 0.87 at those odds; 3.98 / 0.87 = 4.6. Caveat: Only three engagements, all British attacks in Italy. The source counts men over whole engagements; the game loses whole battalions and applies the factor only at the beach.
> Taiwan's army at 75% strength. How we got the number: Read straight off the CSIS excursion: 75%; reserves, already at half strength, fall to 37.5% (CSIS rounds to 38%). Caveat: CSIS assumed the 75%, arguing from readiness and manning, and shows no calculation. Taiwan's marines are left at full strength.
> Helicopters lost at Karbala's rate. How we got the number: 31 Apaches less 1 takeoff crash = 30 exposed; 1 shot down / 30 = 3.3%. Caveat: One night raid, with the aircraft count from Wikipedia. The game counts only helicopters lost, but nearly every Apache that returned was damaged, which could ground a real force.
> Where the base values come from: Taiwan army strength factor 1.0 (equal to a Chinese unit of the same type) and beach-assault loss factor 1.0 (no extra loss) are neutral settings in data/rules/phases/ground_combat.json, described in design/11-ground-combat.md; neither cites a source, so unsourced. Attack-helicopter loss rate 0.15% per flight: 1 Apache destroyed in 652 Desert Storm flights (GAO, 1992, pp. 4 and 18), in data/evidence/attack-helicopter-losses.md.

---

## Slide 23 — No air defence option moves the PLA by 10 battalions
*ID: `s23`*

No air defence option moves the PLA by 10 battalions

AIR COMBAT · Backup 6 of 8

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

SAM hunting as poor as NATO's, 1999

Chance a salvo kills a long-range battery: 50% → 1.6%

−5

SAMs as deadly as Vietnam, 1965

Kills per long-range engagement: 4% → 16%

−2

SAMs as harmless as Serbia's, 1999

Kills per long-range engagement: 4% → 0.75%

+0.4

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 23
> Each day, PLA anti-radar missiles and strike aircraft hunt Taiwan's surface-to-air missile (SAM) batteries, and the batteries shoot back: who survives?
> SAM hunting as poor as NATO's, 1999: -5.2 battalions (95% interval -7.9 to -2.5). More of Taiwan's SAM batteries survive, shoot down PLA aircraft and keep PLA reconnaissance out. Day-1 aircraft sweeps on a found battery also fall, from about 90% to 1.6%. Inferred from the rules.
> SAMs as deadly as Vietnam, 1965: -2.2 battalions (95% interval -4.2 to -0.3). Deadlier SAMs shoot down more PLA aircraft, including troop flights, and surviving batteries keep PLA reconnaissance out. Shorter-range batteries are also four times deadlier. Inferred from the rules.
> SAMs as harmless as Serbia's, 1999: +0.4 battalions (95% interval -0.2 to +1.0). No clear effect: the range of the estimate includes zero. Inferred: at 4% the SAMs already take few PLA aircraft and many batteries are killed early, so weaker SAMs change little.

---

## Slide 24 — Air combat sources: Vietnam and Kosovo
*ID: `s24`*

Air combat sources: Vietnam and Kosovo

AIR COMBAT · Backup 6 of 8

*[Image: German Tornado ECR in flight with a HARM anti-radar missile under the fuselage, 28 April 1999, during Allied Force]*

German Tornado carrying a HARM anti-radar missile, April 1999 (US Air Force, public domain)

*[Image: At least 743 HARMs]*

*[Image: only three of Serbia's approximately 25 known mobile SA-6 batteries]*

SAM hunting as poor as NATO's, 1999

50% → 1.6%

Lambeth, NATO's Air War for Kosovo, RAND, 2001, p. 109

Lambeth, NATO's Air War for Kosovo, RAND, 2001, p. 111

*[Image: North Vietnamese missile crew with raised fists in front of an SA-2 on its launcher]*

North Vietnamese crew and SA-2 launcher, 1960s (US Air Force, public domain)

*[Image: 194 / 11 (1965 column: missiles fired, aircraft lost)]*

SAMs as deadly as Vietnam, 1965

4% → 16%

Momyer, Air Power in Three Wars, 1978, p. 136

*[Image: Canopy of the F-117 shot down over Serbia in 1999, on display in a museum]*

Canopy of the F-117 shot down in 1999, Belgrade museum (Petar Milošević, CC BY-SA 4.0)

*[Image: more than 800 SAMs ... only two NATO aircraft]*

SAMs as harmless as Serbia's, 1999

4% → 0.75%

Lambeth, NATO's Air War for Kosovo, RAND, 2001, p. 108

**Speaker Notes:**

> #### Notes, slide 24
> SAM hunting as poor as NATO's, 1999. How we got the number: 3 batteries / 743 anti-radar missiles = 0.4% a missile; a four-missile salvo = 1.6%; the aircraft sweep is scaled to match one salvo. Caveat: A low-end estimate: the 743 missiles were fired at radars of every type, but the 3 kills count only confirmed SA-6 batteries. Serbia's batteries survived largely by keeping radars off; in this case Taiwan's keep emitting.
> SAMs as deadly as Vietnam, 1965. How we got the number: 11 aircraft lost / 194 missiles = 5.7% a missile; three missiles an engagement = 16%. Caveat: 1965 is the peak before countermeasures: the same chart falls to 1.75% a missile by 1967. Part of the effect comes from batteries also becoming harder to kill (a salvo's chance drops from 50% to 20%), which the source does not address.
> SAMs as harmless as Serbia's, 1999. How we got the number: 2 aircraft lost / 800 missiles = 0.25% a missile; three missiles an engagement = 0.75%. Caveat: The 800 missiles include shots at drones, while the 2 losses are manned aircraft only. The game also makes these weaker SAMs easier to kill (a salvo's chance rises from 50% to 84%), the opposite of Serbia. The 800 missiles also include 124 shoulder-fired ones.
> Where the base values come from: SAM lethality, 4% per engagement for long-range batteries: 10 Coalition aircraft lost to about 700 Iraqi radar-guided SAMs in 1991 (launches read off a chart), three missiles an engagement = 4.22%, rounded to 4 (Gulf War Air Power Survey; data/evidence/sam-encounter-risk.md). Shorter-range Sparrow (2%) and Antelope (1%) keep a 4:2:1 ratio from data/sources/hexcombat/joint_fires_state/sam_capabilities.json. PLA suppression strength (a 4-missile salvo kills a long-range battery half the time; ordinary strike aircraft count a quarter of a J-16D): a project design ruling recorded in data/sources/hexcombat/joint_fires_state/scenario.json and data/rules/phases/air_combat.json, with no published source, so unsourced.

---

## Slide 25 — The 586th Brigade's route makes no clear difference
*ID: `s25`*

The 586th Brigade's route makes no clear difference

MOVEMENT · Backup 7 of 8

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

586th Brigade takes the roads

Movement points a day: 4 → 8 until near the beach

−0.7

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 25
> It decides how far each brigade moves that day, by which route, and where it runs into the enemy.
> 586th Brigade takes the roads: -0.7 battalions (95% interval -1.5 to +0.1). No clear effect: the range of the estimate includes zero. Inferred: the road doubles the brigade's daily movement so it can counterattack sooner, but it is one brigade, starting about 150 km away in a straight line, and road columns are easier for the PLA to spot.

---

## Slide 26 — Movement source: none, this is our own what-if
*ID: `s26`*

Movement source: none, this is our own what-if

MOVEMENT · Backup 7 of 8

*[Image: Two CM-34 eight-wheeled armoured vehicles of the 586th Armored Brigade driving in column on a tree-lined public road, October 2020]*

586th Armored Brigade vehicles on the road, 2020 (Republic of China Army)

*[Image: The purpose of a road march is relocation, not to gain contact with the enemy.]*

586th Brigade takes the roads

4 → 8 until near the beach

Definition only, not a source for the case: US Marine Corps, Employment of Amphibious Assault Vehicles (MCTP 3-10C), 2020, p. 6-12

**Speaker Notes:**

> #### Notes, slide 26
> 586th Brigade takes the roads. How we got the number: No source figure: the case is the project's own what-if, and the game doubles movement on connected main roads. Caveat: Only one brigade's route changes; no other Taiwanese brigade marches in either version, so this does not test Taiwan's mobility as a whole.
> Where the base values come from: The 586th Armored Brigade's cross-country march to the first beach is a scripted order in core_engine/day_loop/seats.py. The movement allowances (4 points a day tactical, 8 by road for armour) are authored by the project in data/rules/phases/movement.json and design/10-movement.md. Neither cites a published source, so unsourced.

---

## Slide 27 — Later reserves change nothing: the base player never moves them
*ID: `s27`*

Later reserves change nothing: the base player never moves them

MOBILIZATION · Backup 8 of 8

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

Reserves ready on day 11

Day reserve brigades join: 4 to 9 → 11

0

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way.

**Speaker Notes:**

> #### Notes, slide 27
> On which day each of Taiwan's 12 reserve brigades appears on the map.
> Reserves ready on day 11: +0.0 battalions (95% interval +0.0 to +0.0). PLA battalions ashore are identical in all 40 paired runs. The standard Taiwanese player orders only the 586th Brigade to march on the beachhead; reserves are never ordered to move. So this shows how the standard player behaves, not that reserves do not matter.

---

## Slide 28 — Mobilization sources: Han Kuang 41 reporting
*ID: `s28`*

Mobilization sources: Han Kuang 41 reporting

MOBILIZATION · Backup 8 of 8

*[Image: Soldiers of a Taiwanese reserve unit working a 105 mm howitzer in simulated fire during Han Kuang 41, July 2025, as captioned in the cited article.]*

Taiwanese reserve unit with 105 mm howitzer, Han Kuang 41, 2025 (Taiwan MND, via Taisounds)

*[Image: 大約10天就恢復戰力，投入戰鬥。]*

*[Image: 依令必須在24小時到指定動員地區報到]*

Reserves ready on day 11

4 to 9 → 11

“recovered combat power in about 10 days and joined the fight” Guo, Taisounds (太報), 2 August 2025

“must report to the designated mobilization area within 24 hours” Central News Agency (中央社), 27 September 2021

**Speaker Notes:**

> #### Notes, slide 28
> Reserves ready on day 11. How we got the number: Order on day 0 + 1 day to report + 10 days to regain fighting strength = day 11. Caveat: The zero reflects how the standard Taiwanese player behaves. The 10 days come from a peacetime call-up ordered in advance, reported by journalists relaying the military's news agency.
> Where the base values come from: Arrivals on days 4 to 9, two brigades a day: data/scenarios/golden_inputs.json. data/evidence/audit.md cites Easton, The Chinese Invasion Threat, ch. 6 (24 to 72 hours to muster, 3 to 7 days of refresher training) and RAND RR-1757 for concurrent mobilization; the exact schedule is USER's model choice. The case file says the Easton chapter could not be reached to check.

---

## Slide 29 — Two scripted commanders move the outcome by about 35 battalions
*ID: `s29`*

Two scripted commanders move the outcome by about 35 battalions

COMMANDERS · M17b 1 of 3

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

PLA rushes armour to its first port

Waiting armoured brigades: plan order → front of the queue, pinned to that port

−36

ROC fires half its anti-ship weapons

Coastal batteries, ship groups and F-16 squadrons firing each day: all → half

+35

PLA lands in the south

Landing beaches: north plan → Tainan and Pingtung, then Kaohsiung

−2

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way. Each commander is a scripted illustration of one order, not a sourced estimate.

**Speaker Notes:**

> #### Notes, slide 29
> These cases come from the M17b closing sweep (commit 316b0248, 45 cases). Each replaces one side's base commander with a scripted commander that uses a single order; none is a published plan. The base PLA commander gives no orders and the base ROC commander only marches the 586th Brigade.
> PLA rushes armour to its first port: -36.1 battalions (95% interval -40.8 to -31.4). Once the PLA holds a port, the commander sends every waiting armoured brigade to the front of the sailing queue each morning, pinned to that port. A 37,400-ton armoured brigade then heads the queue and the day's ready shipping seldom carries it, so the lighter brigades behind it wait on the mainland: more armoured brigades sail on average, but fewer troops land by day 31. This reason is the case file's (sealift_port_first_armour).
> ROC fires half its anti-ship weapons: +35.1 battalions (95% interval +29.8 to +40.5). The ROC holds back half of every anti-ship kind in every theatre, every day, whether or not it has seen a convoy. With half the shooters silent, more PLA ships cross. That reason is inferred from the rules, not traced in the runs (anti_ship_half_fire).
> PLA lands in the south: -2.5 battalions (95% interval -9.5 to +4.6). The queue, drops and jackup barges aim at beach-6 and beach-7, and logistics brigades ashore march to Kaohsiung to repair it. The interval includes zero: on these 40 seeds the south plan is not clearly better or worse than the north plan. The plan is an illustration, drafted from the map (sealift_plan_south).

---

## Slide 30 — Marches by either side cost the PLA 9 to 10 battalions
*ID: `s30`*

Marches by either side cost the PLA 9 to 10 battalions

COMMANDERS · M17b 2 of 3

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

ROC reserves march at the lodgement

Ready reserve brigades: stay put → march to the hex with most PLA troops

−10

PLA marches on ports and airfields

Ready brigades ashore: stay put → march to the nearest one not held

−9

PLA masses its air drops

Unlanded drop brigades: a hex each → all on the plan's first hex

−4

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way. Each commander is a scripted illustration of one order, not a sourced estimate.

**Speaker Notes:**

> #### Notes, slide 30
> These cases come from the M17b closing sweep (commit 316b0248, 45 cases). Each replaces one side's base commander with a scripted commander that uses a single order; none is a published plan. The base PLA commander gives no orders and the base ROC commander only marches the 586th Brigade.
> ROC reserves march at the lodgement: -9.8 battalions (95% interval -11.7 to -7.9). Each morning every reserve brigade that is on the board, ready and out of contact marches at the hex holding the most PLA battalions ashore. The base ROC commander never moves its reserves, so this is the first case in which they fight. At -9.8 it falls just short of the 10-battalion mark (movement_reserves_to_lodgement).
> PLA marches on ports and airfields: -9.2 battalions (95% interval -11.9 to -6.5). Every ready PLA brigade marches each morning to the nearest port or airfield the PLA does not hold, chosen by route cost; none stays to hold what it took, and a march into a ROC-held hex fights there. Why this leaves fewer battalions ashore is not traced in the runs (movement_march_to_port).
> PLA masses its air drops: -3.8 battalions (95% interval -6.1 to -1.4). Every drop brigade that has not begun to land goes to the first hex of the drop plan. Brigades massed on one hex land into whatever the ROC holds there. The reason for the loss is inferred (airins_mass_one_hex).

---

## Slide 31 — No air or fire-support commander moves the PLA by 2 battalions
*ID: `s31`*

No air or fire-support commander moves the PLA by 2 battalions

COMMANDERS · M17b 3 of 3

−60

−40

−20

0

+20

+40

◀ Fewer PLA battalions ashore

More ▶

ROC radars stay off until the PLA lands

Radars in a theatre: off until the PLA is ashore there

+1

PLA fire follows yesterday's fight

Off-island fire: all to the hex that drew the most yesterday

−0.7

PLA aircraft shift to ground support

SEAD / strike / ground support: 40/60/0 → 20/30/50

−0.5

PLA keeps half its missiles back

Missiles held until troops are ashore: none → half

+0.2

PLA strike aircraft all in theatre 2

All strike squadrons in theatre 2, reconnaissance spread

−0.1

Change in PLA battalions ashore on day 31 (base average 148). Bar: mean of 40 paired campaigns. Line: 95% interval. Shaded: under 10 either way. Each commander is a scripted illustration of one order, not a sourced estimate.

**Speaker Notes:**

> #### Notes, slide 31
> These cases come from the M17b closing sweep (commit 316b0248, 45 cases). Each replaces one side's base commander with a scripted commander that uses a single order; none is a published plan. The base PLA commander gives no orders and the base ROC commander only marches the 586th Brigade.
> Every interval here includes zero: none of these five orders, used this way, makes a difference the sweep can measure.
> ROC radars stay off until the PLA lands: +1.4 battalions (95% interval -0.2 to +3.1). Each theatre's SAM radars stay silent until the ROC sees PLA battalions ashore in that theatre. The idea follows Lambeth's account of Serbia's air defence in 1999; the trigger is an illustration, not his (air_radars_when_ashore).
> PLA fire follows yesterday's fight: -0.7 battalions (95% interval -2.2 to +0.9). All off-island fire (aircraft, attack helicopters, mainland rockets) goes to the hex where that fire was greatest yesterday; fire named to a hex with no battle today falls back to the battle where PLA odds are worst (gc_fire_where_fought).
> PLA aircraft shift to ground support: -0.5 battalions (95% interval -1.6 to +0.7). Strike aircraft fly SEAD and strike at 40/60 until a PLA battalion is ashore, then 20/30 with half on ground support (air_missions_after_landing).
> PLA keeps half its missiles back: +0.2 battalions (95% interval -0.6 to +0.9). While no PLA battalion is ashore, half of each of the ten missile types is held in reserve; afterwards the whole stock may fire (bomb_reserve_half).
> PLA strike aircraft all in theatre 2: -0.1 battalions (95% interval -0.2 to +0.1). All strike squadrons are based in theatre 2, where the ROC has the fewest SAM batteries, and reconnaissance aircraft are spread evenly over the four theatres (air_strike_in_theatre_2).

---
