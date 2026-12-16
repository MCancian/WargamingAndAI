# ZeroDay · Jarvis and scripted play

Source: `/var/home/qyfs/GoogleDrive/Presentations/ZeroDay sweeps/ZeroDay - Jarvis and scripted play.html` (13 slides). Empirical comparison of Jarvis (LLM commander) vs. scripted play in ZeroDay (M66).

---

## Slide 1 — The first Jarvis game had 483 orders. The scripted game had 4.
*ID: `s1`*

ZERODAY · JARVIS AND SCRIPTED PLAY · M66 1 of 13

### The first Jarvis game had 483 orders. The scripted game had 4.

Jarvis, a language model, replaced both scripts at once. The two games used the same scenario and seed 1.

Orders submitted in 31 days

0

80

160

240

320

PLA · Both scripted0 active days out of 31 · 0 orders on day 1

0

PLA · Both Jarvis26 active days out of 31 · 1 order on day 1

170

ROC · Both scripted4 active days out of 31 · 0 orders on day 1

4

ROC · Both Jarvis29 active days out of 31 · 3 orders on day 1

313

All 15 games ran for 31 days and passed independent offline replay. The 12 primary games and three seed 1 repeats are shown separately.

**Speaker Notes:**

> #### Notes, slide 1
> These are the original two ZeroDay games from M65. Jarvis is the language model that plays one side or both. Each side submits a list each morning. Only accepted entries count. The game continues on days with an empty list.
> With both scripts playing, the PLA submitted no orders and the ROC submitted four. With Jarvis playing both sides, the PLA submitted 170 and the ROC 313. Changing both players together leaves open what we would see if we changed just one.
> The rest of the study uses all four combinations of players at seeds 1, 2 and 3. All twelve primary games have equal weight. We count explicit submissions only and draw no conclusions about the quality of play.

---

## Slide 2 — Jarvis was active on 338 of 372 mornings, the scripts on 26
*ID: `s2`*

PRIMARY GAMES · ACTIVE DAYS · M66 2 of 13

### Jarvis was active on 338 of 372 mornings, the scripts on 26

A player is active when it submits at least one order. Each bar covers three 31-day games, one for each seed.

ScriptJarvis

Active days out of 93 per player

0

31

62

93

PLA · ROC scriptJarvis used 6 or 7 order types per game

0

84

PLA · ROC played by JarvisJarvis used 6 or 7 order types per game

0

78

ROC · PLA scriptJarvis used 3 order types per game

13

87

ROC · PLA played by JarvisJarvis used 3 order types per game

13

89

The PLA script always submits an empty list. The ROC script submits an order only when its condition is met. Default play continues on empty days.

**Speaker Notes:**

> #### Notes, slide 2
> Read the first row as a change in who plays the PLA. The ROC script plays in both sets of games. Each bar covers three games of 31 days each. The second row makes that comparison with Jarvis playing the ROC in both sets. The last two rows switch the ROC player instead.
> Across all six games on each side, Jarvis submitted orders on 162 PLA mornings and 176 ROC mornings. The scripts did so on zero and 26 respectively. Each player has 372 opportunities across both sides. A morning with two Jarvis players counts once for each side.
> Each comparison holds the game seed and the other player’s setting fixed. That player can still reply differently. The two games can also use different random draws as play unfolds.

---

## Slide 3 — Jarvis submitted 170 to 388 PLA orders per game
*ID: `s3`*

PRIMARY GAMES · PLA · ORDERS BY SEED · M66 3 of 13

### Jarvis submitted 170 to 388 PLA orders per game

With seed 1, Jarvis submitted 388 orders against the ROC script and 170 against another Jarvis player.

Orders submitted by Jarvis

0

100

200

300

400

Seed 1 · ROC scriptPLA script 0 · Jarvis active on 29 days

388

Seed 2 · ROC scriptPLA script 0 · Jarvis active on 27 days

291

Seed 3 · ROC scriptPLA script 0 · Jarvis active on 28 days

191

Seed 1 · ROC played by JarvisPLA script 0 · Jarvis active on 26 days

170

Seed 2 · ROC played by JarvisPLA script 0 · Jarvis active on 27 days

294

Seed 3 · ROC played by JarvisPLA script 0 · Jarvis active on 25 days

291

The PLA script submits zero orders by design. The size of the difference can vary across games, but the script can never submit more than Jarvis.

**Speaker Notes:**

> #### Notes, slide 3
> Read each row as one pair of games. The left side gives the PLA script’s total and the number of days on which Jarvis submitted orders. The bar is the Jarvis total for that seed and ROC setting.
> Jarvis used six or seven different order types in each PLA game. The 388 and 170 totals came from 29 and 26 active days respectively. A similar number of active days can cover very different totals.
> Each comparison holds the game seed and the other player’s setting fixed. That player can still reply differently. The two games can also use different random draws as play unfolds.

---

## Slide 4 — Jarvis submitted 129 to 309 more ROC orders than the script
*ID: `s4`*

PRIMARY GAMES · ROC · ORDERS BY SEED · M66 4 of 13

### Jarvis submitted 129 to 309 more ROC orders than the script

All six differences were positive. The ROC script submitted four or five orders per game, each on a different day.

Additional ROC orders with Jarvis

0

80

160

240

320

Seed 1 · PLA scriptROC script 4 · Jarvis 133

+129

Seed 2 · PLA scriptROC script 5 · Jarvis 140

+135

Seed 3 · PLA scriptROC script 4 · Jarvis 226

+222

Seed 1 · PLA played by JarvisROC script 4 · Jarvis 313

+309

Seed 2 · PLA played by JarvisROC script 4 · Jarvis 229

+225

Seed 3 · PLA played by JarvisROC script 5 · Jarvis 255

+250

Each bar subtracts the ROC script’s total from the Jarvis total for the same seed and PLA setting. The PLA player can still reply differently.

**Speaker Notes:**

> #### Notes, slide 4
> At seed 1 against the PLA script, Jarvis submitted 133 orders and the ROC script submitted four. Their difference of 129 is the smallest of the six. Against Jarvis at the same seed, those totals were 313 and four, a difference of 309.
> Jarvis used three different ROC order types in each game. The script used one. An order type is the category on an entry, so many different entries can share a type.
> Each comparison holds the game seed and the other player’s setting fixed. That player can still reply differently. The two games can also use different random draws as play unfolds.

---

## Slide 5 — Most repeated orders came back after a gap
*ID: `s5`*

PRIMARY GAMES · EXACT REPEATS · M66 5 of 13

### Most repeated orders came back after a gap

Of 1,350 exact repeats by Jarvis, 920 returned after a break. The other 430 matched an order from the day before.

PLA · 1,625 ordersROC · 1,296 orders

Share of Jarvis orders on each side (%)

0

20

40

60

80

First appearanceNo earlier match in that game

1,007 (62%)

564 (44%)

YesterdayAlso present the day before

181 (11%)

249 (19%)

ReturningSeen earlier, then absent for at least a day

437 (27%)

483 (37%)

An exact repeat matches an earlier order in the same game by the same side. Every detail must match, though the order can move within the day’s list.

**Speaker Notes:**

> #### Notes, slide 5
> The count starts over for each game and side. An exact match to the previous day counts as yesterday. A match after one or more days away counts as returning. Those two groups together are recurring orders.
> In the six PLA games with Jarvis, 618 of 1,625 entries recurred (38%). In the six ROC games with Jarvis, 732 of 1,296 recurred (56%). The bars give shares of submissions, so games with more orders contribute more entries. Percentages are rounded independently.
> The ROC script made six first submissions and 20 exact repeats, all from the previous day. The PLA script had no entries to classify. Orders last one day, so repeating an order can be intentional.

---

## Slide 6 — Jarvis needed a second try on 50 of 372 mornings
*ID: `s6`*

PRIMARY GAMES · CORRECTIONS · M66 6 of 13

### Jarvis needed a second try on 50 of 372 mornings

All 50 first replies had format errors. Jarvis supplied a valid replacement every time.

Corrections per 93 Jarvis mornings

0

4

8

12

16

Jarvis as PLA against the scriptSeeds 1, 2 and 3 had 6, 5 and 3 corrections

14

Jarvis as PLA against JarvisSeeds 1, 2 and 3 had 8, 3 and 5 corrections

16

Jarvis as ROC against the scriptSeeds 1, 2 and 3 had 5, 4 and 2 corrections

11

Jarvis as ROC against JarvisSeeds 1, 2 and 3 had 2, 2 and 5 corrections

9

Including the three repeats, Jarvis corrected 61 format errors in 496 mornings. Removing an extra “fields” wrapper offline made 56 replies readable. The 15 length cutoffs count separately.

**Speaker Notes:**

> #### Notes, slide 6
> On 322 mornings the first reply passed. The other 50 mornings (13.4%) took two replies, for 422 replies in all. The PLA player made 30 corrections in 186 mornings and the ROC player made 20 in 186. No primary game stopped after a second rejection.
> Only the replacement counts toward submitted orders. In the primary games, removing an extra “fields” wrapper offline made 45 of the 50 replies readable. This check did not change what the game accepted. The server sometimes stopped generating text at its length limit. Each time, Jarvis generated another reply. Only completed replies went to the game for validation. The nine extra generations are separate from the 422 completed replies.

---

## Slide 7 — At the same seed, Jarvis totals changed by 45 to 91 orders
*ID: `s7`*

SEED 1 REPEATS · THREE GAMES · M66 7 of 13

### At the same seed, Jarvis totals changed by 45 to 91 orders

Each pairing with Jarvis ran once more. For each Jarvis player, the active day count changed by at most two.

◀ Fewer orders    More orders ▶

−100

−50

0

+50

+100

Jarvis as PLA against the script388 → 467 orders · 29 → 28 active days

+79

Jarvis as ROC against the script133 → 178 orders · 29 → 29 active days

+45

Jarvis as PLA against Jarvis170 → 261 orders · 26 → 26 active days

+91

Jarvis as ROC against Jarvis313 → 246 orders · 29 → 31 active days

−67

Each bar subtracts the primary game from its repeat. One repeat per pairing cannot establish typical variation. The repeats shared a server and overlapped in time.

**Speaker Notes:**

> #### Notes, slide 7
> The first two rows show games with a script on the other side. The scripts had the same totals in both runs. The last two rows show both sides of one game. Jarvis submitted 91 more PLA orders and 67 fewer ROC orders in the repeat.
> The two games in each comparison used the same seed and player settings. On day 1, three of the four Jarvis players submitted a different number of orders than in their first game. Replaying a finished game checks the saved submissions. Asking Jarvis to play again gives it new opportunities to choose.
> All three repeats ran on the same server with overlapping time windows. Game 15, the repeat with two Jarvis players, used streaming delivery. No partial reply entered the game. These observations cannot isolate the influence of those conditions.
> The three repeats added 11 corrections over 124 Jarvis mornings. Across all 15 games, 61 of 496 mornings needed a correction. All 61 first replies had format errors. Removing one extra “fields” wrapper offline made 56 readable. Every correction succeeded, so no game stopped.
> Separately, 15 replies reached the length limit during generation, nine in the primary games and six in the repeats. Each cutoff required one extra generation. These incomplete replies do not count as submitted orders or corrections.

---

## Slide 8 — PLA submissions with the ROC script
*ID: `s8`*

BACKUP · PRIMARY GAMES · M66 8 of 13

### PLA submissions with the ROC script

Each shaded row shows Jarvis minus script. The PLA script always submits zero. Each difference equals the Jarvis count.

| Game | Day 1 | Active days | Orders | Types | First | Yesterday | Returning | Recurring | Corrections |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Seed 1 · Script | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| Seed 1 · Jarvis | 0 | 29 | 388 | 6 | 267 | 42 | 79 | 121 | 6 |
| Difference | 0 | +29 | +388 | +6 | +267 | +42 | +79 | +121 | — |
| Seed 2 · Script | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| Seed 2 · Jarvis | 1 | 27 | 291 | 7 | 178 | 26 | 87 | 113 | 5 |
| Difference | +1 | +27 | +291 | +7 | +178 | +26 | +87 | +113 | — |
| Seed 3 · Script | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| Seed 3 · Jarvis | 1 | 28 | 191 | 7 | 83 | 26 | 82 | 108 | 3 |
| Difference | +1 | +28 | +191 | +7 | +83 | +26 | +82 | +108 | — |

Day 1 gives the opening order count. Days and corrections cover 31 mornings. A dash means inapplicable. Recurring combines yesterday and returning.

**Speaker Notes:**

> #### Notes, slide 8
> Each row above a shaded difference describes one of the twelve completed, independently replayed games. The side named first in the title is the one that changes. The other side uses the same player setting in all six games here.
> We count all accepted entries over 31 days and the number of distinct order types used in that time. First, yesterday and returning add up to total orders. The count starts over for each game and side. An exact match to the previous day counts as yesterday. A match after one or more days away counts as returning. Those two groups together are recurring orders.
> Each comparison holds the game seed and the other player’s setting fixed. That player can still reply differently. The two games can also use different random draws as play unfolds.

---

## Slide 9 — PLA submissions with Jarvis playing the ROC
*ID: `s9`*

BACKUP · PRIMARY GAMES · M66 9 of 13

### PLA submissions with Jarvis playing the ROC

Each shaded row shows Jarvis minus script. The PLA script always submits zero. Each difference equals the Jarvis count.

| Game | Day 1 | Active days | Orders | Types | First | Yesterday | Returning | Recurring | Corrections |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Seed 1 · Script | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| Seed 1 · Jarvis | 1 | 26 | 170 | 7 | 105 | 24 | 41 | 65 | 8 |
| Difference | +1 | +26 | +170 | +7 | +105 | +24 | +41 | +65 | — |
| Seed 2 · Script | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| Seed 2 · Jarvis | 9 | 27 | 294 | 6 | 184 | 37 | 73 | 110 | 3 |
| Difference | +9 | +27 | +294 | +6 | +184 | +37 | +73 | +110 | — |
| Seed 3 · Script | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| Seed 3 · Jarvis | 4 | 25 | 291 | 6 | 190 | 26 | 75 | 101 | 5 |
| Difference | +4 | +25 | +291 | +6 | +190 | +26 | +75 | +101 | — |

Day 1 gives the opening order count. Days and corrections cover 31 mornings. A dash means inapplicable. Recurring combines yesterday and returning.

**Speaker Notes:**

> #### Notes, slide 9
> Each row above a shaded difference describes one of the twelve completed, independently replayed games. The side named first in the title is the one that changes. The other side uses the same player setting in all six games here.
> We count all accepted entries over 31 days and the number of distinct order types used in that time. First, yesterday and returning add up to total orders. The count starts over for each game and side. An exact match to the previous day counts as yesterday. A match after one or more days away counts as returning. Those two groups together are recurring orders.
> Each comparison holds the game seed and the other player’s setting fixed. That player can still reply differently. The two games can also use different random draws as play unfolds.

---

## Slide 10 — ROC submissions with the PLA script
*ID: `s10`*

BACKUP · PRIMARY GAMES · M66 10 of 13

### ROC submissions with the PLA script

Each shaded row shows Jarvis minus script. Every ROC difference was positive at all three seeds.

| Game | Day 1 | Active days | Orders | Types | First | Yesterday | Returning | Recurring | Corrections |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Seed 1 · Script | 0 | 4 | 4 | 1 | 1 | 3 | 0 | 3 | — |
| Seed 1 · Jarvis | 1 | 29 | 133 | 3 | 65 | 18 | 50 | 68 | 5 |
| Difference | +1 | +25 | +129 | +2 | +64 | +15 | +50 | +65 | — |
| Seed 2 · Script | 0 | 5 | 5 | 1 | 1 | 4 | 0 | 4 | — |
| Seed 2 · Jarvis | 4 | 27 | 140 | 3 | 53 | 25 | 62 | 87 | 4 |
| Difference | +4 | +22 | +135 | +2 | +52 | +21 | +62 | +83 | — |
| Seed 3 · Script | 0 | 4 | 4 | 1 | 1 | 3 | 0 | 3 | — |
| Seed 3 · Jarvis | 16 | 31 | 226 | 3 | 105 | 52 | 69 | 121 | 2 |
| Difference | +16 | +27 | +222 | +2 | +104 | +49 | +69 | +118 | — |

Day 1 gives the opening order count. Days and corrections cover 31 mornings. A dash means inapplicable. Recurring combines yesterday and returning.

**Speaker Notes:**

> #### Notes, slide 10
> Each row above a shaded difference describes one of the twelve completed, independently replayed games. The side named first in the title is the one that changes. The other side uses the same player setting in all six games here.
> We count all accepted entries over 31 days and the number of distinct order types used in that time. First, yesterday and returning add up to total orders. The count starts over for each game and side. An exact match to the previous day counts as yesterday. A match after one or more days away counts as returning. Those two groups together are recurring orders.
> Each comparison holds the game seed and the other player’s setting fixed. That player can still reply differently. The two games can also use different random draws as play unfolds.

---

## Slide 11 — ROC submissions with Jarvis playing the PLA
*ID: `s11`*

BACKUP · PRIMARY GAMES · M66 11 of 13

### ROC submissions with Jarvis playing the PLA

Each shaded row shows Jarvis minus script. Every ROC difference was positive at all three seeds.

| Game | Day 1 | Active days | Orders | Types | First | Yesterday | Returning | Recurring | Corrections |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Seed 1 · Script | 0 | 4 | 4 | 1 | 1 | 3 | 0 | 3 | — |
| Seed 1 · Jarvis | 3 | 29 | 313 | 3 | 130 | 78 | 105 | 183 | 2 |
| Difference | +3 | +25 | +309 | +2 | +129 | +75 | +105 | +180 | — |
| Seed 2 · Script | 0 | 4 | 4 | 1 | 1 | 3 | 0 | 3 | — |
| Seed 2 · Jarvis | 1 | 29 | 229 | 3 | 105 | 34 | 90 | 124 | 2 |
| Difference | +1 | +25 | +225 | +2 | +104 | +31 | +90 | +121 | — |
| Seed 3 · Script | 0 | 5 | 5 | 1 | 1 | 4 | 0 | 4 | — |
| Seed 3 · Jarvis | 4 | 31 | 255 | 3 | 106 | 42 | 107 | 149 | 5 |
| Difference | +4 | +26 | +250 | +2 | +105 | +38 | +107 | +145 | — |

Day 1 gives the opening order count. Days and corrections cover 31 mornings. A dash means inapplicable. Recurring combines yesterday and returning.

**Speaker Notes:**

> #### Notes, slide 11
> Each row above a shaded difference describes one of the twelve completed, independently replayed games. The side named first in the title is the one that changes. The other side uses the same player setting in all six games here.
> We count all accepted entries over 31 days and the number of distinct order types used in that time. First, yesterday and returning add up to total orders. The count starts over for each game and side. An exact match to the previous day counts as yesterday. A match after one or more days away counts as returning. Those two groups together are recurring orders.
> Each comparison holds the game seed and the other player’s setting fixed. That player can still reply differently. The two games can also use different random draws as play unfolds.

---

## Slide 12 — PLA submissions in the three repeated pairings
*ID: `s12`*

BACKUP · SEED 1 REPEATS · M66 12 of 13

### PLA submissions in the three repeated pairings

The first letter names the PLA player and the second names the ROC player. J means Jarvis and S means script.

| Game | Day 1 | Active days | Orders | Types | First | Yesterday | Returning | Recurring | Corrections |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| JS · Primary | 0 | 29 | 388 | 6 | 267 | 42 | 79 | 121 | 6 |
| JS · Repeat | 6 | 28 | 467 | 6 | 266 | 42 | 159 | 201 | 3 |
| Difference | +6 | −1 | +79 | 0 | −1 | 0 | +80 | +80 | −3 |
| SJ · Primary | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| SJ · Repeat | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| Difference | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| JJ · Primary | 1 | 26 | 170 | 7 | 105 | 24 | 41 | 65 | 8 |
| JJ · Repeat | 7 | 26 | 261 | 6 | 173 | 34 | 54 | 88 | 3 |
| Difference | +6 | 0 | +91 | −1 | +68 | +10 | +13 | +23 | −5 |

Each shaded row subtracts the primary game from its repeat. A dash marks inapplicable corrections. A single repeat cannot estimate typical variation.

**Speaker Notes:**

> #### Notes, slide 12
> Each pairing with a Jarvis player has one extra seed 1 game. These games stay separate from the twelve primary games. The pairing with two scripts has no repeat.
> Each side has 31 mornings. Day 1 is its opening order count. A script has no correction process.
> The count starts over for each game and side. An exact match to the previous day counts as yesterday. A match after one or more days away counts as returning. Those two groups together are recurring orders.

---

## Slide 13 — ROC submissions in the three repeated pairings
*ID: `s13`*

BACKUP · SEED 1 REPEATS · M66 13 of 13

### ROC submissions in the three repeated pairings

The first letter names the PLA player and the second names the ROC player. J means Jarvis and S means script.

| Game | Day 1 | Active days | Orders | Types | First | Yesterday | Returning | Recurring | Corrections |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| JS · Primary | 0 | 4 | 4 | 1 | 1 | 3 | 0 | 3 | — |
| JS · Repeat | 0 | 4 | 4 | 1 | 1 | 3 | 0 | 3 | — |
| Difference | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| SJ · Primary | 1 | 29 | 133 | 3 | 65 | 18 | 50 | 68 | 5 |
| SJ · Repeat | 16 | 29 | 178 | 3 | 93 | 25 | 60 | 85 | 2 |
| Difference | +15 | 0 | +45 | 0 | +28 | +7 | +10 | +17 | −3 |
| JJ · Primary | 3 | 29 | 313 | 3 | 130 | 78 | 105 | 183 | 2 |
| JJ · Repeat | 3 | 31 | 246 | 3 | 132 | 30 | 84 | 114 | 3 |
| Difference | 0 | +2 | −67 | 0 | +2 | −48 | −21 | −69 | +1 |

Each shaded row subtracts the primary game from its repeat. A dash marks inapplicable corrections. A single repeat cannot estimate typical variation.

**Speaker Notes:**

> #### Notes, slide 13
> Each pairing with a Jarvis player has one extra seed 1 game. These games stay separate from the twelve primary games. The pairing with two scripts has no repeat.
> Each side has 31 mornings. Day 1 is its opening order count. A script has no correction process.
> The count starts over for each game and side. An exact match to the previous day counts as yesterday. A match after one or more days away counts as returning. Those two groups together are recurring orders.

---
