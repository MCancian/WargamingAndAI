# Smith Richardson Foundation proposal

Working folder for a one-page funding proposal for *Wargaming and AI*.

| Path | Purpose |
|---|---|
| [proposal-a-approaches.md](proposal-a-approaches.md) | Proposal version A, organised by approach to emulating a PLA commander |
| [proposal-b-resources.md](proposal-b-resources.md) | Proposal version B, organised by resource area and level of effort |
| [area-one-pagers.md](area-one-pagers.md) | One page each on AI Commanders and Learning by Play |
| [presentation/](presentation) | Slide deck for SRF, with its [images and credits](presentation/images/README.md) |
| [notes/srf-programs.md](notes/srf-programs.md) | What the foundation funds, how to apply, budget rules |
| [notes/budget.md](notes/budget.md) | Costs behind each funding level |
| [reference/tattar-book-proposal/](reference/tattar-book-proposal) | Matthew Tattar's book proposal to MIT Press (`.docx` from Downloads, plus a Markdown extract) |
| [2014 Universal Proposal Template](reference/srf-universal-proposal/2014-Universal-Proposal-Template.pdf) | Smith Richardson Foundation proposal template ([original PDF](https://www.srf.org/wp-content/uploads/2014/10/2014-Universal-Proposal-Template.pdf)) |
| [reference/srf-strategy-policy-fellows/](reference/srf-strategy-policy-fellows) | SRF's Strategy and Policy Fellows application requirements and proposal template (PDF from srf.org) |

Both versions hold agent suggestions in bullets and `USER`'s settled text in prose ([drafting](../../docs/drafting.md)).

Book material the proposal draws on stays in its home: the arc in [README.md](../../README.md),
chapter status in [PLAN.md](../../PLAN.md), and each chapter's `outline.md` and `notes/`.

## Export proposal B to PDF

SRF requested a **one-page pre-proposal**. The [PDF](proposal-b-resources.pdf)
uses US Letter paper, one-inch margins and Liberation Serif. The title is 16 pt,
section headings are 13 pt, body text is 11 pt, and the table and funding note
are 10 pt. [proposal-b.css](proposal-b.css) controls spacing, the navy header,
shaded first column and teal prices.

Run this from `funding/smith-richardson/` with Pandoc, `uvx` and Liberation Serif
installed. Pandoc reads GitHub Flavored Markdown to preserve the table and
its line breaks. WeasyPrint applies the stylesheet and replaces the existing PDF.

```sh
pandoc -f gfm -t html --wrap=none proposal-b-resources.md | \
  uvx weasyprint@70.0 -e utf-8 -s proposal-b.css - proposal-b-resources.pdf
```

After each export, check that the totals and the note about cumulative funding
both fit on page one. `pdfinfo proposal-b-resources.pdf` reports the page count.

## Open questions for USER

1. Which SRF route: an informal one-pager to a program officer, a concept paper to the International Security
   and Foreign Policy Program, or the Strategy and Policy Fellows competition? Only the first two can carry
   graded funding levels ([programs](notes/srf-programs.md)).
2. Which U.S. 501(c)(3) institution receives and administers the grant, and would it own the GPUs?
3. "Book conference": a manuscript workshop before submission (assumed in the draft), or a launch event after publication?
4. Publisher interest to report, if any.
5. Outside experts: the cost of a retained PLA specialist ([budget](notes/budget.md#outside-experts)).
