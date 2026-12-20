<!-- Agent suggestions in bullets for USER to cut or rewrite. Each area is meant to become its own page. Expands proposal-b-resources.md; dollar figures are that table's. -->

# Area 1: AI Commanders

- **Bottom line: more GPUs turn one general-purpose AI commander into a doctrine-trained PLA command staff, and let the project measure whether that changes how Red fights.**

## Issue

- A wargame of a Taiwan invasion is only as good as its Red, and a general-purpose AI model is not yet a PLA commander.
  - It may play as an American analyst would: a mirror, not an adversary.
  - No published comparison was found of the ways to fix this: instructing a model, giving it doctrine to consult, or training it on doctrine `[verify]`.

## What exists now

- A language model running on the author's own workstation already commands either side of ZeroDay for a full 31-day campaign.
  - Fifteen campaigns are complete, and every one can be replayed exactly ([status](../../chapters/05-ai-as-player/notes/jarvis-status.md)).
  - In the 12 primary games it issued orders on 338 of 372 mornings; the scripted commanders did so on 26 of 372 ([results](../../chapters/05-ai-as-player/notes/results-so-far.md)).
- Those games also show why more work is needed: an active commander is not necessarily a good one.
  - As the PLA, it landed 15 to 25 fewer surviving battalions than a script that issued no orders, in all three matched games. Three games are too few to settle the point ([outcomes](../../chapters/05-ai-as-player/notes/outcomes.md)).

## What the money buys

| Level | Adds | Question it answers | Product |
|---|---|---|---|
| **Basic, $8,000** | Cloud models to aid development | Does giving the commander PLA doctrine to consult change its play? | Comparison of the plain and doctrine-equipped commanders |
| **Intermediate, $24,000** | Two GPUs (four in total), so training runs while games continue | Does *training* on doctrine add anything over looking it up? Does a staff (air, sealift, logistics) outperform a lone commander? | A doctrine-trained commander and a first command staff |
| **Advanced, $56,000** | Four more GPUs (eight in total) for frontier-scale local models | Do the findings hold with a much stronger model, and with full staffs on both sides? | Opposing command staffs; a range of Reds, cautious to aggressive |

- Every commander plays the same campaigns against the same opponent, so differences in play can be traced to the commander.
  - Computing sets the pace: 40 campaigns by one AI commander take 40 to 68 hours, run one at a time.
- Renting is cheaper for a single training run; owning pays because use is continuous, and it keeps the model fixed so results can be reproduced ([budget](notes/budget.md#gpus)).

## Policy payoff and limits

- Wargaming offices learn which way of building an AI Red is worth its cost, from a method they can copy with unclassified sources.
- The result is a set of plausible Reds, not a forecast: doctrine is what the PLA says it will do, and judging realism takes the PLA specialists in Area 3.

---

# Area 2: Learning by Play

- **Bottom line: processors and a programmer let an AI learn from tens of thousands of simulated campaigns, finding strategies and flaws in the model that no human-played game could reach.**

## Issue

- Wargames are played a handful of times, so a surprising result may be insight or luck.
  - In ZeroDay, the same plans on both sides leave between 115 and 180 PLA battalions ashore on day 31, depending only on chance, across 40 runs ([outcomes](../../chapters/05-ai-as-player/notes/outcomes.md)).
- An AI that learns by playing offers something language models do not: a systematic search for the best move.
  - This is how machines mastered chess, StarCraft and poker. The poker system Pluribus trained in eight days on one 64-core server, without GPUs ([decision models](../../chapters/05-ai-as-player/notes/decision-models.md#3-precedents)).
  - No example was found of such a player trained on a month-long, multi-domain campaign like this one `[verify]`.

## What exists now

- ZeroDay is already fast enough to learn from.
  - A scripted campaign takes about 80 seconds of processor time, against 1.0 to 1.7 hours for each language-model seat.
  - The current workstation could run an estimated 60,000 campaigns a day if it did nothing else, but development and other simulations share the same processor.
- Automated sweeps already compare scripted strategies across 40 matched campaigns, which gives the learner a benchmark to beat.

## What the money buys

| Level | Adds | Question it answers | Product |
|---|---|---|---|
| **Basic, $12,000** | A completed second workstation for simulations | Which choices within a known plan matter most (landing order, missile reserves, air missions)? | Best plan found by automated search; ranking of the decisions that drive the outcome |
| **Intermediate, $50,000** | A programmer for about 10 weeks (400 hours): four to speed the simulation, six to build the learner | What is the strongest play against a fixed opponent, and does it exploit a real weakness or a flaw in the model? | A trained AI commander; a list of model loopholes found and fixed |
| **Advanced, $100,000** | About 13 more programmer weeks (525 hours) to train opposing AI commanders against each other | Which strategies survive an opponent that adapts? What does following doctrine cost? | Competing Red and Blue players, compared with commanders fine-tuned on doctrine |

- The work is staged so that each level is useful if the next one fails.
  - Basic needs only days of computing. Intermediate settles the main unknown, how many campaigns a learner needs, before Advanced is attempted.

## Policy payoff and limits

- Analysts gain a stress test: which defenses hold against the strongest attack the model allows, and which conclusions rest on a quirk of the rules.
- Such a player shows what is *possible* under the model's assumptions, not what the PLA would do; the gap between it and a doctrine-trained commander shows where a defender could be surprised.

---

# For USER: check before these go to SRF

1. **Programmer figures are estimates.** They assume $95 an hour, split by judgment rather than a quote ([budget](notes/budget.md#programmer)).
2. **"Small LLMs modeling one commander"** in the proposal table undersells what exists. The current model has about 180 billion parameters and has commanded both sides in the same game. Suggest "one mid-sized model, one commander per side."
3. **What the $8,000 of cloud use covers.** The page assumes development help. It could also pay for a frontier cloud model to play some campaigns.
4. **Speed figures.** The 80 seconds is one recorded figure and the 60,000 a day is derived from it. A benchmark run would firm up both.
5. Links are for checking and come out of the final version.
