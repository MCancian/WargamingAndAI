# Budget notes

Costs behind the funding levels in the proposal versions ([A](../proposal-a-approaches.md), [B](../proposal-b-resources.md)). Dollar figures other than the GPU listings are placeholders for `USER` to set.

## GPUs

- Card: NVIDIA RTX PRO 6000 Blackwell Workstation Edition, 96 GB.
- In the workstation now: two of them, each 97,887 MiB, with 94,398 and 96,887 MiB in use (`nvidia-smi`, 2026-12-16). Two more double capacity to four cards and 384 GB.
- Price, from web search summaries of trade press and price trackers, not from a retailer's page `[verify]`:

| Figure | Per card | Two cards |
|---|---|---|
| `USER`'s working figure | $8,000 | $16,000 |
| Launch price (2025) | $8,565 | $17,130 |
| NVIDIA marketplace listing, December 2026 (out of stock) | $16,000 | $32,000 |
| Price trackers, new, December 2026 | $14,900–$18,000 | $29,800–$36,000 |

- Leads: [Tom's Hardware, $8,565 launch listing](https://www.tomshardware.com/pc-components/gpus/nvidia-rtx-pro-6000-blackwell-gpu-is-listed-for-usd8-565-at-us-retailer-26-percent-more-expensive-than-the-last-gen-rtx-6000-ada);
  [Wccftech, $16,000](https://wccftech.com/nvidia-96-gb-rtx-pro-6000-blackwell-now-costs-16000-usd-double-its-original-price/);
  [Thunder Compute, December 2026 pricing](https://www.thundercompute.com/blog/nvidia-rtx-pro-6000-pricing);
  [gpuprix price history](https://gpuprix.com/us/gpus/rtx-pro-6000-blackwell).
- Get a dated vendor quote before a number goes in the proposal; an educational or institutional price may differ.
- One card (96 GB) does not hold a training copy of the model Jarvis serves (124 GB in 4-bit form); it trains a smaller model
  ([training capacity](../../../chapters/05-ai-as-player/notes/doctrine-model.md#2-training-capacity)).
- Host: the workstation's board is an ASUS Pro WS W790E-SAGE SE, and both cards run at a 300 W power limit (`nvidia-smi`, 2026-12-16).
  Four cards at that limit draw 1,200 W. Power-supply headroom and slot spacing for four cards are not checked.
- Rent instead of buy: SRF may ask. Cloud rental of this card is advertised from about $1.74 an hour `[UNVERIFIED]` (a search-result headline).
  At that rate two cards for three days cost 2 × 72 × $1.74 ≈ $250; the three days are an assumption, not a measurement.
  The case for owning rests on continuous use (training, games and a staff of commanders at once), a pinned local model, and keeping game records on the author's machine.

## What the compute buys

- Purpose: training a model on PLA doctrinal publications to command the PLA side.
- What four cards can train, the model Jarvis serves now, and the routes considered:
  [doctrine model](../../../chapters/05-ai-as-player/notes/doctrine-model.md).
- What text is available: [Chinese corpora](../../../chapters/05-ai-as-player/notes/chinese-corpora.md).

## Second workstation

- Purpose: a dedicated machine for training a player by play, so training does not compete with games on the main workstation
  ([decision models](../../../chapters/05-ai-as-player/notes/decision-models.md)).
- Its processor is similar to the main workstation's, and it needs memory only: 256 GB at about $12,000 (`USER`'s figure).
  Memory per running campaign is not measured.
- An engine rebuild is months of work and is not in the budget.

## Programmer

Estimates, not quotes. Rate: $95 an hour, an assumption for a contractor. The median wage for U.S. software developers, testers and analysts is $64.44 an hour
([BLS, 2025](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm)), before contractor overhead;
a staffing vendor lists U.S. freelance machine-learning engineers at [$95–$235](https://www.secondtalent.com/cost-to-hire/ml-engineer/) `[verify]` (both read as search summaries).

| Level | Money over the level below | Hours at $95 | Work |
|---|---|---|---|
| Intermediate | $38,000 | 400 (10 weeks) | 4 weeks speeding the simulation; 6 weeks building and testing the learner |
| Advanced | $50,000 | about 525 (13 weeks) | Opposing-commander training, the Blue player, and comparison with commanders fine-tuned on doctrine |

- The Advanced comparison can use the two GPUs in hand, with games paused while the doctrine model trains, so Area 2 does not depend on Area 1 funding.

## Outside experts

- Informal consultations: no cost.
- One retained PLA specialist: days and rate for `USER` to set.
- Conference: the workshop below, whose readers also score the AI commanders.

## Manuscript workshop

Placeholder arithmetic, not quotes:

| Item | Basis | Cost |
|---|---|---|
| Reader travel and lodging | 8 readers × $1,000 | $8,000 |
| Honoraria | 8 readers × $500 | $4,000 |
| Venue, meals, printing | one day | $3,000 |
| Total | | $15,000 |

## Full book support

Lines to price with the receiving institution: author time (summer salary or course release), a research assistant,
human play sessions against AI adversaries for Chapter 6, frontier-model API use, figure rights
([PLAN decisions](../../../PLAN.md#decisions)), indexing and open-access fees.

## Overhead

SRF caps overhead at 10 percent of direct costs in its fellowship rules ([programs](srf-programs.md#strategy-and-policy-fellows-program)).
Totals in the proposal are direct costs.
