# What I Built with LLMs — Matt Cancian

Source: `/var/home/qyfs/GoogleDrive/Presentations/what-i-built-with-llms/what-i-built-with-llms.html` (27 slides). Showcase of concrete research/wargaming tools built with LLMs (`lore`, VS Code Writer, `shipwatch`, `morse`, `Blockade`, `ZeroDay`, replication, `EventSchedulerHTML`).

---

## Slide 1 — What I Built with LLMs
*Section: `Introduction` · ID: `start`*

### What I Built with LLMs

How I've incorporated LLMs into research & wargaming

Matt Cancian

Associate Professor, Naval War College

**Speaker Notes:**

> Opening question: how do you actually incorporate LLMs into serious research without giving up your sources? We start with Lore—a personal research library an LLM can search and cite—and then trace how those same ideas power writing tools, empirical papers, and wargames.

---

## Slide 2 — What Could You Ask?
*Section: `Introduction` · ID: `map`*

### What Could You Ask?

LoreWhich paper explained how the radar horizon limits ship detection?↗ vscode-officeCan you format all of my references?↗ ShipwatchCan you integrate weather data into my model of satellite reconnaissance?↗ MorseWhat was the sortie rate of F-16s in Desert Storm? Can you show me the table you used?↗ BlockadeWhat are the size and cargoes of all Taiwanese-owned ships?↗ ZeroDayIf I change one assumption in my wargame, can you show me what changed in the results and why?↗ Hierarchy of HatredCan you add new control variables to the ordinal logistic regression and build a graph?↗ EventSchedulerHTMLIf I add a CUB to G21, what else on the schedule has to move?↗

**Speaker Notes:**

> Ask the audience to imagine typing these questions into a chatbot. Start by finding the radar-horizon paper in Lore. Follow its citekey into a VS Code Markdown draft and then into Shipwatch. Use Morse to trace a number to the original report. Then use Blockade to bring data into a game, ZeroDay to explain a change in a simulation, and Hierarchy of Hatred to rerun an analysis and update a graph. Finish the demos with EventSchedulerHTML to see what else has to move when I change a schedule. Then return to these questions.

---

## Slide 3 — How do I let an LLM search this library and show me what I wrote?
*Section: `01 / lore` · ID: `lore`*

01 / Lore

### How do I organize my readings and notes?

Marine Corps

Blockade Stuff

#### Paper folders

File documents by topic. Misses digital media. No tagging. Physical search.

Research/

- Marine Corps/

Blockade Stuff/

- Articles/

#### Digital folders

Carry and search the files. Connections across folders are still in my head.

Biddle & Oelrich · Future Warfare in the Western Pacific

- PDF attachment

- Reading notes

- Blockade tag

#### Digital Reference Managers

Keep citations, PDFs, and notes together with tags.

None are LLM friendly

**Speaker Notes:**

> Start with the filing boxes. Digital folders make the same material portable and searchable. Zotero puts the Biddle and Oelrich citation, PDF, and notes together and lets me record links between sources. In each of these workflows, the chatbot still needs a way into my library.

---

## Slide 4 — How I built a library the chatbot can search
*Section: `01 / lore` · ID: `lore-pipeline`*

01 / Lore

### How I built a library the chatbot can search

01Accrue Sources 02Make Them Machine Readable 03Make Them Efficiently Searchable 04Connect Items and Notes to LLM Harnesses 05Browse the Library

#### Save sources as I read

*[Image: Title, subtitle, and authors from the first page of Biddle and Oelrich’s saved PDF]*

Future Warfare in the Western Pacific Biddle & Oelrich · *International Security* (2016)

*[Image: Les satellites chinois et la surveillance maritime, title crop from the first page of the refreshed East Pendulum PDF]*

Les satellites chinois et la surveillance maritime clementM · *East Pendulum* (2016)

+96 other sources tagged Satellites and 7,049 total items

#### OCR turns static pages into structured Markdown

Original PDF · Biddle & Oelrich, p. 23

*[Image: Zoomed view of Biddle and Oelrich, page 23, showing the discussion of the radar horizon]*

→OCR

Extracted text · biddle2016future/content.md

```
Future Warfare in the Western Pacific | 23

Radar's detection range against surface ships is influenced by many variables, but the most important is the physical horizon.
```

#### Two models from Hugging Face

Chandra OCR 2Datalab · 5.3 billion parameters

KDL Frontier Parser NanoKoreaDeep · 1.2 billion parameters

#### My workstation

2 × NVIDIA RTX PRO 6000GPUs for running the models locally

200,000-token windowBeyond the window

Biddle & Oelrich · full paper27,919 tokens · 14% of a window

***The U.S.-China Military Scorecard* · Heginbotham et al. (2015)298,733 tokens · ≈1.5× the window

All papers tagged Satellites in Lore≈1 million tokens · ≈5× the window

#### Fuzzy matching

`future war pac`

↓

Future Warfare in the Western PacificBiddle & Oelrich

#### Tags

Satellites

↓

Les satellites chinois et la surveillance maritimeclementM

#### Retrieval Augmented Generation (RAG)

What limits radar range at sea?

↓

“… the physical horizon.”Passage sent to chat · Biddle & Oelrich, p. 23

#### Give the chatbot access to my notes

An MCP connection lets chat open my `biddle2016future` notes and find related papers tagged Blockade.

*[Chart/Diagram: MCP hub diagram connecting chat apps like Claude and VS Code through the local lore serve MCP plug to four library actions: search passages, read your notes, browse by tag, and inspect original PDF pages — WHERE YOU CHAT | Claude / Chat UI | Everyday Q&A | VS Code / Draft | While writing papers | Swappable Models | Cloud or local LLM | No re-uploading PDFs | asks tool | passages | STANDARD PLUG | MCP …]*

#### Lore in the terminal

*[Image: Lore's attachment menu for The U.S.-China Military Scorecard, listing the PDF, content.md, notes.md, and summary.md]*

*[Image: Codex response ranking five works in Lore by how closely they address Biddle and Oelrich’s research question]*

#### gpt-6.2-sol answers

> “Can you tell me what works are most similar to Biddle and Oelrich's 2016 IS article?”

`biddle2016future` · `src/lore/mcp_server.py` · `README.md`

**Speaker Notes:**

> Both saved sources appear in Shipwatch’s bibliography. Follow Biddle and Oelrich from the saved PDF to the pages cited in Shipwatch. Lore page 17 is printed page 23. About a million tokens is a rough estimate based on the size of the Satellites collection. The paper and book counts use the o200k_base tokenizer on Lore’s OCR text, excluding the processing headers. The Scorecard spans 430 PDF pages. Use fuzzy matching when you remember parts of a title, and tags when you want to browse a topic you filed. With retrieval-augmented generation (RAG), Lore searches for relevant passages and gives them to the chatbot to use in its answer. Through MCP, the chatbot can open the article and reading notes by citekey and find related work by tag.

---

## Slide 5 — Trust problems? Open the file!
*Section: `01 / lore` · ID: `lore-open-file`*

01 / Lore

### Trust problems? Open the file!

While working on a recent draft, I used Lore to look for this figure.

*[Image: Diagram from the source file showing an array of aircraft with overlaid circles]*

Airbase Vulnerability to Conventional Cruise-Missile and Ballistic-Missile Attacks: Technology, Scenarios, and U.S. Air Force Responses John Stillion and David T. Orletsky · 1999 report · `stillion1999airbase`

**Speaker Notes:**

> This report aids the U.S. Air Force in addressing a potential vulnerability of its in-theater bases: highly accurate attacks against USAF aircraft on parking ramps made possible by the proliferation of GPS guidance and submunition warhead technologies. Tags: Military - Airbase Targeting · Military - Airborne · Military - Combat

---

## Slide 6 — Same draft, different citation style
*Section: `02 / vscode-office` · ID: `vscode-office`*

02 / VS Code Writer

### VS Code Writer - Writing articles with LLMs

Before · Chicago Style

*[Image: The draft’s current citation format, with numbered footnotes showing Lore citekeys and full references]*

After · APA

*[Image: The same references in APA style, with reformatted author names, dates, titles, and links]*

**Speaker Notes:**

> Show the draft’s original footnotes. Ask the LLM integrated into VS Code to reformat the citations in APA style. Advance once to show the result.

---

## Slide 7 — From sketch to figure
*Section: `02 / vscode-office` · ID: `figure-request`*

02 / VS Code Writer

### From sketch to figure

Request

Give me four example figures based on this sketch.

*[Image: Original annotated sketch of a satellite radar sensor and its projected ground swath]*

---

## Slide 8 — Four figure options
*Section: `02 / vscode-office` · ID: `figure-options`*

02 / VS Code Writer

### Four figure options

*[Image: Annotated sketch-style rendering of the satellite and ground swath]*

Sketch-style diagram

*[Image: Academic-style illustration combining a satellite schematic and a line chart]*

Academic illustration

*[Image: Illustration of satellite coverage over a globe above a line chart]*

Pacific scene

*[Image: Line chart comparing two example curves across viewing angles]*

Line chart

---

## Slide 9 — Using LLMs to extend simulations
*Section: `03 / shipwatch` · ID: `shipwatch`*

03 / Shipwatch

### Using LLMs to extend simulations

shipwatch: A program that models Chinese satellite detection and identification of surface ships

My co-author, who teaches SAR tomography, wrote the core program and made figures like this.

*[Image: Original Shipwatch figure showing satellite coverage across the study area]*

**Speaker Notes:**

> Start with my co-author’s figure from paper/figures/fig-1.png. Advance once to play 30 seconds from the saved Shipwatch run over Taiwan. The viewer plays the simulation at 60×, with a Natural Earth basemap. Then turn to how we added weather to the base model.

---

## Slide 10 — Four conversations to add weather
*Section: `03 / shipwatch` · ID: `shipwatch-weather`*

03 / Shipwatch

### Four conversations to add weather

- 01Find data

- 02Get rules with Lore

- 03Integrate it

- 04Check against weather

#### What publicly available sources are there for weather?

Many sessions and turns to find Western Pacific coverage, a consistent record, and both weather variables.

NOAA PORTS

U.S. port observations · no region-wide coverage

NOAA NDBC buoys

Station-by-station coverage · some files cover only part of a year

ISCCP

Global cloud climatology · needs a separate wave source

MODIS

Global satellite cloud observations · needs a separate wave source

CERES

Cloud and radiation data · needs a separate wave source

Copernicus ERA5

Selected · Global hourly cloud cover and wave height

#### Use Lore to get rules

#### Classify with hull and wake

Combines hull shape and wake patterns in optical satellite images.

Liu et al. (2023), Tables 3–4

#### Compare detection models

Compares radar detection methods by mean average precision and model size.

Pan et al. (2024), Table 11

#### Check against vessel reports

Matches detections in one radar image to reported vessel positions.

Greidanus et al. (2017), Table 4

*[Image: Pan et al., Table 11. Nine methods compared on LSSDD+ by framework, mean average precision, and parameter count.]*

Pan et al. (2024) · Detection benchmark

*[Image: Greidanus et al., Table 4. Of 32 interpolated reported positions, 25 matched a detection and 7 did not.]*

Greidanus et al. (2017) · Comparison with reported positions

- Download weather files

- Move NetCDF files into the project

- Import with Python / xarray

`postprocess.py`

Pseudocode

```
for mode in [detect, identify]:
    if EO pass fails weather check:
        skip pass in that mode
```

Observe effects across simulations.

79.6% of detections are blocked

#### Simulated weather was consistent with external benchmarks

*[Image: World map of mean annual cloud frequency from MODIS observations, with a 0 to 100 percent scale.]*

Wilson & Jetz (2016), Fig. 1A · MODIS cloud frequency, 2000–2014

Cloud cover

Checked seasonal patterns against Weather Spark’s MERRA-2 summaries for Taipei and Kadena, Okinawa.

Sea state

Fanti et al. (2023) compared ERA5 wave heights directly with coastal buoy measurements.

**Speaker Notes:**

> The video showed what I built around the model. This slide shows how I extended the model itself. The four conversations summarize the workflow from recollection. Find data. The saved cloud-data prompt considered ISCCP, MODIS, and CERES. NOAA PORTS and NDBC illustrate coverage and continuity constraints. Copernicus ERA5 supplied both inputs. Use Lore to get rules. Use the three papers to distinguish visual evidence for classification, performance measured on a benchmark dataset, and agreement with reported vessel positions. Liu et al. (2023), Tables 3–4 (liu2023ship), describe hull and wake features together in optical satellite imagery and examine how those features contribute to classification. Pan et al. (2024), Table 11 (pan2024tagnet), compare detection methods on LSSDD+ using mean average precision (mAP) and parameter count. The table compares results on that dataset. Greidanus et al. (2017), Table 4 (greidanus2017sumo), compare detections in one example radar image with interpolated reported positions. For the 32 reported positions outside the land mask, 25 matched a detection and 7 did not. A detection without a matching report may still be a vessel. Integrate it. I used the LLM to turn the downloaded files into a repeatable Python analysis. era5_covariance_analysis.py matches cloud and wave records at shared places and times. The joint estimate became an input to my co-author’s simulation. postprocess.py contains degraded_dab() for detection and degraded_iab() for identification. The pseudocode summarizes a weather-derived pass-success check. The base-case run applies it to identification, and other sensitivity runs also use the detection filter. Check against weather. We compared the simulation’s weather with outside references and found consistent cloud cover and sea states in our areas of interest. Wilson and Jetz (2016), Fig. 1A (wilson2016remotely), gives a visual benchmark for long-run regional cloudiness based on MODIS cloud frequency over 2000–2014. Weather Spark’s seasonal summaries for Taipei (clvincndtaipei) and Kadena, Okinawa (clvincndkadena) give us a comparison with another reanalysis, NASA’s MERRA-2. Fanti et al. (2023), citekey fanti2023improved, compared ERA5 wave heights directly with coastal buoy measurements, giving us a published check on the wave data feeding the simulation. Related precipitation methods from Lore. Chen et al. (2021), § 2.2 (chen2021assessing), used historical station observations to correct modeled rainfall bias. Wang et al. (2022), citekey wang2022evaluation, evaluated Taiwan’s Mei-yu rainfall forecasts against observations.

---

## Slide 11 — Claude, how would I account for covariance?
*Section: `03 / shipwatch` · ID: `shipwatch-night`*

03 / Shipwatch

### Claude, how would I account for covariance?

### Three blocking probabilities

#### Cloud cover

53.0%

of daylight records

#### Wave height

14.8%

of daylight records

#### Nighttime

49.2%

of all hours · annual estimate

### Assume clouds and waves are independent

ℙ(B)=1−ℙ(D)×ℙ(C∣D)×ℙ(W∣D) =1−(0.508×0.4702×0.8524)

79.6%blocked across all hours

### Account for cloud–wave covariance

ℙ(B)=1−ℙ(D)×[ℙ(C∣D)×ℙ(W∣D)+Cov(C,W∣D)] =0.492+0.508×[1−(0.4008+0.0218)]

78.5%blocked across all hours 49.2% darkness + 29.3% daylight weather

*B* = blocked · *D* = daylight · *C* = clouds OK · *W* = waves OK

Correlation with daylight · cloud cover −0.02 · wave height ≈ 0

**Speaker Notes:**

> Appendix D used an annual daylight share of 50.8%, based on an astronomical estimate. That leaves 49.2% of all hours blocked by darkness. The 50% daylight share in the matched ERA5 sample follows from its six-hour sampling schedule. The cloud and wave blocking rates on the left are calculated within daylight. The matched daytime records give a weather blocking share of 57.74%. Weighting that share by the annual daylight fraction gives 29.3% of all hours. Adding 49.2% darkness gives 78.5% blocked. Each hour counts once. Appendix D separately checked daylight against cloud cover and wave height. Daylight had a weak association with clouds and effectively zero association with wave height. The covariance term on the slide is between the two acceptable-weather indicators in daylight. See Shipwatch paper/Appendix_D.md, Tables D.2 and D.3, and era5_covariance_analysis.py.

---

## Slide 12 — Updating draft figures
*Section: `03 / shipwatch` · ID: `shipwatch-artifact`*

03 / shipwatch

With this system, running the code automatically updates the draft figures; LLMs can then update the text to match.

*[Image: Shipwatch project files beside a manuscript preview with its generated heatmap and accompanying text]*

**Speaker Notes:**

> Point out the project files, generated figure, and manuscript text in the same workspace. Run the analysis again to regenerate the figure, then ask the LLM to revise the surrounding paragraphs to reflect the updated results. Next, use Morse to trace a number back to the table it came from.

---

## Slide 13 — Morse table extraction
*Section: `04 / morse` · ID: `morse`*

04 / Morse

Morse turns tables from Lore’s PDFs into queryable DuckDB rows and links each row to its source page.

*[Image: The Morse review interface shows the original source table on the left and the extracted grid on the right, with the value 203 highlighted for review.]*

Above: Spot checking an extracted table from the Gulf War Air Power Survey

`docs/orchestration.md` · `docs/orchestration-rules.md` · `Git 5f9cc0a1`

**Speaker Notes:**

> Instead of trusting OCR blindly, Morse puts the cropped PDF scan directly next to the extracted grid so the researcher can confirm or correct disputed cells in seconds.

---

## Slide 14 — Morse answers: How many F-16 sorties per aircraft per day in Desert Storm?
*Section: `04 / morse` · ID: `morse-check`*

04 / Morse · Answers

### How many sorties per F-16 per day in Desert Storm?

| Proven Force alone | USAFE/LG F-16 row | 0.75 | My hand-extracted estimate |
| --- | --- | --- | --- |
| USAFE/HO F-16 row | 0.83 |  |  |
| USAFE/HO F-16 Total row | 0.91 |  |  |
| GWAPS and T198 (2 estimates) | 1.05 |  |  |
| USAFE/LG F-16 Total row | 1.14 |  |  |
| Desert Storm alone | Subtract 1,685 sorties (USAFE/LG F-16 Total) | 1.38 |  |
| Subtract 1,560 sorties (T198, T196 GWAPS, T198 matched dates) | 1.40 |  |  |
| Subtract 1,346 sorties (USAFE/HO F-16 Total) | 1.42 |  |  |
| Subtract 1,223 sorties (USAFE/HO) | 1.44 |  |  |
| Subtract 1,108 sorties (USAFE/LG) | 1.45 |  |  |
| T198 matched dates, per FMC aircraft | 1.48 |  |  |
| Both operations together |  | 1.35 |  |
| All USAF sorties over Gulf aircraft | Per possessed aircraft, including Proven Force sorties | 1.58 |  |
| Per FMC aircraft, including Proven Force sorties | 1.68 |  |  |
| My previous estimates | Average of daily ratios | 1.59 |  |
| Average using T98’s 29 January value | 1.60 |  |  |
| Median of daily ratios | 1.62 |  |  |
|  | 0.700.951.201.451.70 |  |  |

Sorties per aircraft per day

| Fleet totals | Gulf-based (T98 USAF minus T198) | 268.07 |  |
| --- | --- | --- | --- |
| T205 combat sorties, 43 days | 303.86 |  |  |
| T98 USAF, 43 days | 304.35 |  |  |
| T98 USAF and Bahrain, 43 days | 308.21 |  |  |
| T98 USAF, 42 days without 28 February | 311.14 |  |  |
| T98 USAF and Bahrain, 42 days | 315.10 |  |  |
|  | 260275290305320 |  |  |

Fleet sorties per day

**Speaker Notes:**

> The Desert Storm estimates subtract Proven Force sorties. The 1.40 estimate appears three times: T198, T196 GWAPS, and the T198 matched-date estimate per possessed aircraft. FMC means fully mission capable. Fleet sorties per day are totals without an aircraft denominator.

---

## Slide 15 — Tracking merchant ships
*Section: `05 / Blockade` · ID: `blockade`*

05 / Blockade

### LLMs can aggregate data for wargames

Our goal was to track Taiwan’s merchant fleet and U.S. government-owned merchant ships. We scraped a public website for data on the Taiwanese fleet.

*[Image: Spreadsheet of Taiwanese merchant vessels, showing vessel names, types, reported ports, and position records.]*

---

## Slide 16 — And used that information to calculate energy flows to Taiwan
*Section: `05 / Blockade` · ID: `blockade-artifact`*

05 / Blockade · Live web UI & engine results

### And used that information to calculate energy flows to Taiwan

The browser walks players through a 4-step turn wizard (`Dispatch → Combat → Arrivals → Advance`).

The Python engine computes fleet capacity, cargo arrivals, power capacity, and fuel inventories—and returns a clean scorecard.

*[Image: Dark-themed Blockade Engine web dashboard showing Fleet Status on the left and the four-step Turn wizard at Step 2 Combat on the right]*

*[Image: Blockade Engine post-turn Scorecard and Economy panel showing cargo arrivals, Normal damage tier, 100 percent production, 57,923 MW available power capacity, and coal, gas, and oil inventories]*

Left: live 4-stage turn wizard. Right: post-turn `Scorecard` and `Economy` panel computed by the Python engine.

`blockade/web/app.py` · `ARCHITECTURE.md` · `docs/web.md`

**Speaker Notes:**

> Separating the thin browser UI from the Python turn engine lets you swap or test combat and economy modules without rewriting the interface.

---

## Slide 17 — 06 · ZeroDay
*Section: `06 / ZeroDay` · ID: `zeroday`*

06 / ZeroDay · Wargames / Receipts & provenance

### ZeroDay: A 31-day simulation of a Taiwan invasion with variable assumptions

ZeroDay applies `morse`’s provenance discipline directly to wargaming: source-backed evidence memos (including the same *Gulf War Air Power Survey*), an exception ledger, and digest-pinned golden records.

*[Image: Line chart showing simulated PLA force levels across a 31-day run.]*

`CLAUDE.md` · `data/README.md` · `data/evidence/sam-encounter-risk.md`

**Speaker Notes:**

> ZeroDay carries Morse's core idea—pinning sources, separating pending from approved, and attaching receipts to every number—straight into a multi-phase campaign wargame.

---

## Slide 18 — Inspect tactical steps
*Section: `06 / ZeroDay` · ID: `zeroday-artifact`*

06 / ZeroDay · Attack-step receipt viewer

### A viewer allows for every tactical step to be inspected

*[Image: ZeroDay viewer snapshot after the eighth missile attack showing a 26-ship convoy formation on a kilometer grid with missile aim paths, ship hit markers, sunk and damaged states, and a Defence tally receipt accounting for all 12 incoming missiles]*

`tools/gate/golden/check_golden.py` · `design/layout.md`

**Speaker Notes:**

> This real viewer snapshot makes simulation legibility tangible: every incoming missile is accounted for in the Defence tally, and any change to pinned outcomes requires explicit human approval.

---

## Slide 19 — How assumptions change outcomes
*Section: `06 / ZeroDay` · ID: `zeroday-assumptions`*

06 / ZeroDay

### ZeroDay allows for quick comparison of how assumptions change outcomes

*[Chart/Diagram: Eight cumulative changes in the simulated day-31 total, from 174 to 146 battalions ashore — Change in number of PLA battalions on Taiwan on day 31 | Running total | 1. Interceptor Pk .7→.6 | 2. Vary missile approach directions | 3. Supply convoys need escorts | 4. Decrease available escorts | 5. Allow for ship overkill | 6. Limit simultaneous intercepts | 7. Add civilian LCTs | 8. Decrease LPD capacity]*

---

## Slide 20 — An LLM is Giving the Orders
*Section: `06 / ZeroDay` · ID: `zeroday-orders`*

06 / ZeroDay · LLM Orders

### LLMs can give the orders.

*[Chart/Diagram: Victory-margin distribution: scripted policy versus LLM command — Victory margin · scripted vs LLM | games | PLA − ROC battalions at game end | scripted policy · N=30 | LLM vs LLM · N=30]*

LLM play results in more favorable ROC outcomes than scripted policies

```
Role: Red Commander

[THOUGHT] Taichung Port must be seized within 10
turns to enable heavy sealift. Delaying will
result in supply cascading failure.

[THOUGHT] I will pin the 584th Armored with the
14th Amphibious and commit the 5th for combat
support to guarantee a FEBA push.

> move(brigade="PLA-73-14-Amph", hex="43_13")
> commit(brigade="PLA-72-5-Amph", hex="43_13")
> end_turn(seed=742819)
```

LLMs reason coherently when given the rules of the game

**Speaker Notes:**

> Same scenario, engine and seeds—only the order-giver changed. The LLM commander shifts the victory-margin distribution left by a median of three battalions (K–S D = 0.37, p = 0.035), and the transcript shows it reasoning about Taichung Port and issuing moves. It is neither a lookup table nor a human player.

---

## Slide 21 — 07 · hierarchy-of-hatred-replication
*Section: `07 / hierarchy-of-hatred` · ID: `hierarchy-of-hatred`*

07 / hierarchy-of-hatred · Research / Lore + Replication

### Once the workflow is established, survey analysis becomes much easier

For my dissertation, I surveyed 2,301 Peshmerga fighters in Iraq. Afterwards, it took me nine months to program the statistical analysis for my dissertation...

Now, it takes a week with an LLM

*[Image: A group of people, some in uniform and others in civilian clothes, posing outside a building.]*

`README.md` · `run_all.py` · `Analyses_Production/SCRIPTS_TO_FIGURES.md`

**Speaker Notes:**

> After the simulation, show how an LLM can update a research analysis and its figure. Use the fieldwork photo to introduce the dissertation and the change in time needed to program the analysis. The next slide shows one figure from the study.

---

## Slide 22 — 07 · One question, five groups
*Section: `07 / hierarchy-of-hatred` · ID: `hierarchy-of-hatred-artifact`*

07 / hierarchy-of-hatred · Figures for Experiments

### One question, five groups

Stated willingness to offer life-saving medical aid drops from 98% for fellow Peshmerga to 34% for local ISIS fighters.

*[Image: Stacked response bars by target identity. Very likely to offer aid: 98 percent for Other Peshmerga (n=528), 80 percent for Displaced Sunni (n=260), 46 percent for Sunni Collaborator (n=494), 34 percent for Local ISIS Fighter (n=503), and 45 percent for Foreign ISIS Fighter (n=507).]*

`figures/Outcomes/figure4_medical_aid_by_condition.png` — rebuilt deterministically via `medical_aid_visualization.py`.

`Analyses_Production/01_Outcomes/medical_aid_visualization.py`

**Speaker Notes:**

> Published Figure 4 showing stated willingness to offer medical aid across the five randomized target identity conditions.

---

## Slide 23 — Several turns with Claude later
*Section: `07 / hierarchy-of-hatred` · ID: `hierarchy-of-hatred-check`*

07 / hierarchy-of-hatred · adding variables

### Several turns with Claude later, we've cleaned up the messy R and have a pretty regression in python

*[Image: Ordered-logit coefficients for unwillingness to provide medical aid, with 99.5% confidence intervals. Predictors are grouped by target identity and psychological factors.]*

---

## Slide 24 — EventSchedulerHTML: Build multi-role swimlane Gantt charts for scheduling who needs to be where when
*Section: `08 / EventSchedulerHTML` · ID: `eventschedulerhtml`*

08 / EventSchedulerHTML · Tools / Running the game

### EventSchedulerHTML: Build multi-role swimlane Gantt charts for scheduling who needs to be where when

`docs/data/index.md` · `docs/renderers/index.md` · `src/render/html_render.py`

**Speaker Notes:**

> Finish the demos by scheduling the people who play a wargame. EventSchedulerHTML generates an entire interactive briefing deck from a single validated JSON schedule.

---

## Slide 25 — Game sponsor wants to add a CUB the week before? No problem!*
*Section: `08 / EventSchedulerHTML` · ID: `eventschedulerhtml-artifact`*

08 / EventSchedulerHTML · Rendered Global 21 briefing deck

### The week before execution the game sponsor changes their mind and wants to add a CUB in the middle of the day?

### No problem!

Changing the event location in one place changes it in all places, and prints out conflicts

`output/global_21_30min_html/index.html` · `src/render/html_render.py`

**Speaker Notes:**

> The Commander’s Update Brief (CUB) event slide lists the assigned room, attendees, inputs, and outputs. Changing the room in the schedule updates the rendered views and reports conflicts.

---

## Slide 26 — EventSchedulerHTML warning
*Section: `08 / EventSchedulerHTML` · ID: `eventschedulerhtml-warning`*

08 / EventSchedulerHTML

### WARNING: Attempting to figure out this system right before a departmental brief will cause Bart Sampson to try to kill you with his eyes

*[Image: Portrait of Bart Sampson.]*

---

## Slide 27 — Table of contents
*Section: `Conclusion` · ID: `closing-map`*

### What Could You Ask?

LoreWhich paper explained how the radar horizon limits ship detection?↗ vscode-officeCan you format all of my references?↗ ShipwatchCan you integrate weather data into my model of satellite reconnaissance?↗ MorseWhat was the sortie rate of F-16s in Desert Storm? Can you show me the table you used?↗ BlockadeWhat are the size and cargoes of all Taiwanese-owned ships?↗ ZeroDayIf I change one assumption in my wargame, can you show me what changed in the results and why?↗ Hierarchy of HatredCan you add new control variables to the ordinal logistic regression and build a graph?↗ EventSchedulerHTMLIf I add a CUB to G21, what else on the schedule has to move?↗

---
