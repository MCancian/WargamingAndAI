# Proposal to the Smith Richardson Foundation: *Wargaming and AI* (version A, by approach)

Organised by the ways of emulating a PLA commander; [version B](proposal-b-resources.md) organises the same project by what the money buys.
Target length: one page, non-technical. Sections follow SRF's one-page executive summary ([programs](notes/srf-programs.md#strategy-and-policy-fellows-program)),
plus funding levels. Bullets and tables are agent suggestions for `USER` to cut; figures marked `[verify]` come from research notes or web summaries.
The approaches table is longer than a page allows.

## Proposal data

- Organization and principal investigator: `USER` to fill; SRF pays a U.S. 501(c)(3).
- Project: *Wargaming and AI*, a single-author book.
- Time frame: `USER` to fill.

## Issue

- Every wargame of a Taiwan invasion needs someone to play the PLA, and no one has shown how to make an AI do it credibly.
  - Wargames study how human decision-makers choose; campaign analysis scores outcomes one mission area at a time ([Ch 2 outline](../../chapters/02-wargaming-theory/outline.md)).
  - An AI commander lets a campaign be played hundreds of times, but only if its play resembles the adversary's. An AI that plays as an American analyst would is a mirror, not an opponent.
  - Defense organizations are putting language models into games before there are rules for what an AI-played game is evidence of ([Ch 1 outline](../../chapters/01-introduction/outline.md), section 3). `[UNVERIFIED]` as a claim about current practice; needs a source.
  - Fit with SRF's stated priorities: "great power competition" and "disruptive technologies" ([programs](notes/srf-programs.md#international-security-and-foreign-policy-program)).

## Project

- The book builds and compares several ways of making an AI command the PLA side of ZeroDay, a 31-day campaign model of a PLA invasion of Taiwan that the author built with AI agents ([Ch 4 outline](../../chapters/04-ai-as-architect/outline.md)).
  - A general-purpose language model already commands either side; 15 full campaigns are complete ([status](../../chapters/05-ai-as-player/notes/jarvis-status.md)).
  - Research behind the table: [doctrine model](../../chapters/05-ai-as-player/notes/doctrine-model.md), [Chinese corpora](../../chapters/05-ai-as-player/notes/chinese-corpora.md), [decision models](../../chapters/05-ai-as-player/notes/decision-models.md).

| Approach | What it is | Advantage | Resources |
|---|---|---|---|
| Plain instruction | Tell a general AI model it commands the PLA | Running today; the starting point for every comparison | None new |
| Doctrine at hand | Give the model PLA doctrinal texts to consult each turn | Cheap; shows which passage drove an order | Translated doctrine, free in part; no new hardware |
| Doctrine training | Retrain an existing model on PLA doctrinal publications | Doctrine shapes the model's instincts, not only its reference shelf | Two GPUs, so training runs while games continue; a doctrine corpus; days of computing |
| A staff of commanders | Several AI officers, each with one concern (air, sealift, logistics, political), under a commander | Mirrors a real staff; specialists catch what a single commander misses | More computing per game; a seat today takes 1.0–1.7 hours of machine time `[verify]` |
| A player trained by play | A small model that learns from tens of thousands of games, in the manner of the systems that mastered chess and StarCraft | Finds the strongest play the rules allow and exposes the game's loopholes; fast enough for thousands of games | Engineering time of weeks; runs on the workstation's existing processor, about 80 seconds a campaign |
| A language model built from nothing | Train a model on Chinese and doctrinal text alone | A clean statement of what the model has read | Out of reach: years of computing on four GPUs, and no doctrine corpus of the size needed |
| Hand-written rules | A PLA specialist writes the commander's rules; no AI | Transparent; the baseline the others must beat | Specialist time |
| Human experts as Red | PLA specialists play, and their games and critiques teach the AI | The traditional standard; the best teaching material | Specialist time; play sessions |
| Plans tested before commitment | The AI drafts several courses of action and plays each forward in the simulator | Foresight, as a staff wargames its own plan | Processor time already owned; some engineering |
| Lessons from its own games | The AI reads each after-action record and briefs its successor | Improves without retraining | None new |
| The command system | Limit what the AI sees and may do as PLA command arrangements would | Emulates the institution, which doctrine text does not | Specialist time; design work |
| Model and language | A Chinese-built model instructed in Chinese against a Western one in English | Nearly free; tests whether the model's origin matters | Translation of the game's instructions |

- The approaches combine, and the book reports which combinations change how the PLA side plays.
  - Example chain: a doctrine-trained model teaches a fast player trained by play, held close to doctrinal behaviour ([decision models](../../chapters/05-ai-as-player/notes/decision-models.md), option E).
  - Each approach commands the PLA on the same set of seeded campaigns, so differences in outcome trace to the approach ([doctrine model](../../chapters/05-ai-as-player/notes/doctrine-model.md#5-an-experiment-four-cards-support)).

- PLA specialists judge the play, because doctrine states what the PLA says it will do and no one knows how it would fight.
  - Blind scoring of each AI commander's orders by specialists; checks against doctrine; comparison with accounts of PLA exercises.
  - The product is a range of Red commanders, cautious to aggressive, not a single forecast.

## Policy implications

- The book tells wargamers which ways of building an AI adversary are worth their cost, and what a game played against one can and cannot show.
  - Method: an account others can copy, with the resources each approach took.
  - Limits: "what an AI-played game is and is not evidence of" ([Ch 1 outline](../../chapters/01-introduction/outline.md)); AI play as part of a larger whole ([Ch 7 outline](../../chapters/07-conclusion/outline.md)).
  - Training: AI adversaries for wargames run by war colleges and staffs ([Ch 6 outline](../../chapters/06-ai-as-trainer/outline.md)).
  - Publication plans: `USER` to fill.

## Funding levels

- Each level includes the one before it; the approaches that need nothing new proceed at any level.

| Level | Adds | Approaches it opens | Direct cost |
|---|---|---|---|
| 1. Compute | Two RTX PRO 6000 Blackwell 96 GB GPUs | Doctrine training; a staff of commanders; more campaigns for every comparison | $16,000 at `USER`'s figure; about $32,000 at December 2026 listings `[verify]` |
| 2. Compute and expert judgment | A one-day workshop of about eight readers from wargaming, AI and PLA studies, who also score the AI commanders | Validation by specialists; criticism of the manuscript before submission | Level 1 + about $15,000 (placeholder) |
| 3. Full program | Specialist and translator time, doctrine texts, engineering for the player trained by play, author time, publication costs | Hand-written rules, human experts as Red, the command system, a player trained by play | `USER` to set; SRF's book fellowship is $60,000 |

Costs and their sources: [budget notes](notes/budget.md).
