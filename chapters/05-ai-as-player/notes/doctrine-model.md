# A Doctrine-Trained PLA Player: Options

Working note on `USER`'s aim of training a model on PLA doctrinal publications to command the PLA side.
Hardware and Jarvis facts are read from the machine (2026-12-16). Sizing, token counts and the comparison of training routes are
rule-of-thumb arithmetic and general experience with language models, recalled from published training runs and not measured `[verify]`.

Related notes: [Chinese corpora](chinese-corpora.md), [decision models](decision-models.md),
[funding budget](../../../funding/smith-richardson/notes/budget.md).

## 1. Hardware and the current player

- GPUs: two NVIDIA RTX PRO 6000 Blackwell Workstation Edition cards, 97,887 MiB each, each at a 300 W power limit (`nvidia-smi`). Two more are proposed, for four cards and 384 GB.
- Host: ASUS Pro WS W790E-SAGE SE, one 56-core / 112-thread CPU, 502 GB of memory (`lscpu`, `free`).
- Jarvis serves Qwen3.8-Flash-Next in NVIDIA's 4-bit NVFP4 form, split across both cards
  (`vllm serve /models/Qwen3.8-Flash-Next-NVFP4 --tensor-parallel-size 2 --gpu-memory-utilization 0.90`; 124 GB on disk).
- Its model card: "125B in total and 6B activated, plus 51B n-gram embedding and 4B MTP" (`~/models/qwen3.8-flash/README.md`). About 180B parameters in all.
- Both cards are held by the vLLM workers (93.7 GB each), so any training either waits for Jarvis to stop or runs on new cards.

## 2. Training capacity

Memory left for activations is taken as 20–25 percent of the cards.

| Method | Memory per parameter | Two new cards (192 GB), Jarvis still serving | All four (384 GB), Jarvis stopped |
|---|---|---|---|
| Adapter (LoRA) on a frozen 4-bit base | about 0.7 bytes | about 200B parameters | about 400B |
| Adapter on a frozen 16-bit base | 2 bytes | about 70B | about 145B |
| Full fine-tune, every weight updated | 8–16 bytes | 10–19B | 19–38B |
| From scratch | limited by corpus and compute, not memory | | |

- The Jarvis model is about 124 GB in 4-bit form and about 360 GB in 16-bit form.
  A 4-bit copy fits on two new cards with about 65 GB to spare; a 16-bit copy does not fit on four with room to train.
- Whether adapter-training tools support this architecture and its NVFP4 weights is `[UNVERIFIED]`.
- A mixture-of-experts model holds every expert in memory but computes with only the active ones, so the Jarvis model costs memory like a 125B model and compute closer to a 6B one.
- Two more cards buy a doctrine-tuned copy of the model already in use, trained while games continue. They do not buy a much larger model.

## 3. Training a language model from scratch

An average book is taken as 100,000 tokens (about 80,000 English words).

| Result | Training text | Books | Four cards |
|---|---|---|---|
| Fluent paragraphs; no reliable instruction-following or reasoning (GPT-2 class, 0.1–0.5B parameters) | about 10 billion tokens | about 100,000 | about a day |
| The most four cards train in a month (a few billion parameters) | about 100 billion tokens | about 1 million | a month |
| Reads a game state and issues orders (early chat-assistant class) | hundreds of billions of tokens | several million | beyond four cards |
| A model of the class Jarvis runs | trillions of tokens | tens of millions or more | far beyond |

- The floor is set by language, not doctrine: a from-scratch model learns grammar, geography, arithmetic and prompt-following from the same text.
- A ZeroDay seat reads a prompt of about 22,000 tokens and returns valid orders ([method](jarvis-method.md)), so the useful threshold is the third row.
- Open Chinese web text exists at the scale of the first three rows ([corpora](chinese-corpora.md)); for general Chinese the limit is compute. Doctrinal text is orders of magnitude short of the first row.
- The month-long ceiling rests on an assumed throughput for these cards; treat it as good to a factor of a few.

## 4. Three routes to a 35B-parameter model

| | From scratch, doctrine only | From scratch, half doctrine and half general Chinese | Pretrained 35B, fine-tuned on doctrine |
|---|---|---|---|
| What it knows | Only what PLA texts say, including about the United States | General Chinese knowledge with a very heavy doctrinal weighting | Everything the base model knew, with doctrine layered on top |
| Skills | Continues doctrinal prose; no instruction-following, arithmetic or structured output unless doctrine teaches them | Broader language and world knowledge; no instruction-following without further training | Reads a game state, follows instructions, returns valid orders, in English or Chinese |
| The claim it supports | "This model has read nothing but PLA doctrine" | "This model has read only Chinese sources," weakened by translated Western material in web text | "This model leans toward doctrine"; doctrine cannot be separated from what it already knew |
| On four cards | Not feasible | Not feasible | Days |

- A 35B model from scratch wants roughly 700 billion tokens at 20 tokens per parameter; on the throughput assumed above that is years on four cards.
- Doctrine-only fails on diversity as well as volume: one formulaic genre teaches a model to write doctrine, not to decide under it.
- In the half-and-half mix the model learns the doctrine early and then memorises it; it is also weaker than a lab-trained model of the same size, which sees trillions of tokens.
- The fine-tune's weakness is contamination: the base model has read Western analyses of a Taiwan war and probably some PLA text. Training on raw doctrine mostly shifts style and recall; how far it changes play is unknown.
- The from-scratch routes trade capability for a cleaner statement of what the model has read. Only the fine-tune can hold a ZeroDay seat.

## 5. An experiment four cards support

- Three PLA commanders on the same seeds against the same ROC seat: the base model, the doctrine-tuned model, and the base model given doctrine passages in its prompt.
- Base against tuned measures the effect of doctrine training on play; tuned against the retrieval arm shows whether training adds anything over looking doctrine up.
- Knowing doctrine and acting on it are different things; the comparison measures the second.
- Seed count matters: repeat games at one seed swing by more than the scripted baseline's cross-seed standard deviation ([outcomes](outcomes.md)).

## 6. Open questions for USER

1. Corpus: which publications, roughly how many tokens, Chinese originals or English translations ([corpora](chinese-corpora.md))?
2. Does the tuned model replace Jarvis as the PLA seat or run beside it for comparison?
3. A decision model trained by play is a different route with a different claim ([decision models](decision-models.md)).
