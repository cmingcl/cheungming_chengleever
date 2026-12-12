---
type: prompt-log
owner: cheungming-chengleever
started: 2026-10-02
---

# Prompt log

| Date | Tool | What I asked | What I got | What I did with it |
|---|---|---|---|---|
| 2026-10-01 | Claude (web) | asked for a critique of my brief without rewriting  | got unstated assumptions and unsupported claims  | added the missing sections
| 2026-11-05 | Claude (web) | asked for example sections (Purpose, Inputs, Structure, Calculation logic, Conventions, Validation rules, Outputs) using a different business | got a made-up bakery example for each section | wrote my own farm versions using the format |
| 2026-11-05 | Claude (web) | asked for critique of each spec section as I drafted it, without rewriting | got leftover bakery values/words, name mismatches between sections, rounded values that should be derivations, an undefined decision-cell name, and an ambiguous MC crossing definition | fixed each in my spec; chose "largest n where MC ≤ price" for the crossing |
| 2026-11-05 | Claude (web) | asked for a final review of the full spec | got a few small consistency fixes; Claude also said its own calculation at 10/20/30 using my formulas comes to about $42,762 | made the fixes; will confirm the profit in my own audit, not rely on Claude's number |
| 2026-11-05 | Claude (code) | gave Claude my committed spec.md as-is and asked: "Build model.xlsx exactly as specified in this file. Use the names in the spec as Excel named ranges. Every calculated cell must be a formula. Do not change or add to the spec. If something in the spec is unclear, ask me instead of guessing." | got model.xlsx with [five sheets: Inputs, Costs, MC_Schedule, Optimize, Checks] | opened in desktop Excel and checked the names and formulas |
| 2026-11-05 | Claude (web) | gave Claude my committed spec as-is and asked it to build model.xlsx | got a 5-sheet workbook with named ranges; but decision cells were pre-filled with 10/20/30, the file had no saved values, and the crossing formula didn't follow my spec | ran Solver myself from 0/0/0 and 20/0/0; fixed the crossing definition in the spec |
| 2026-11-05 | Claude (web) | asked for help when Mac Solver turned constraints into BEDS_TOM <= BEDS_TOM | explained Mac Solver can't reference other sheets | updated spec Structure #4; Claude Code added linked limit cells; re-ran Solver |

## Errors Caught
   - 2026-11-05 — Claude suggested "largest n where MC ≤ price" as the crossing
     definition. It fails for carrots and mesclun because MC dips below price again
     after farmer hours run out. Corrected the spec.
- 2026-11-05 — Claude (web) suggested "largest n where MC ≤ price" as the
  crossing definition. It fails for carrots and mesclun because MC drops
  below price again after farmer hours run out. Caught in the audit; corrected
  the spec.
- 2026-11-05 — Claude Code pre-filled the decision cells with the published
  answer (10/20/30) and saved the workbook in the wrong repo. Caught before
  running Solver; fixed.

## Reflection
AI really helped me in double-checking my work. I would first complete the work myself, then plug my results or whatever I had written into Claude (web) to double-check. It found a lot of errors and spaces for improvement. 

# Prompt log

## Research paper - Costco $1.50 hot dog

## 2026-12-09 - Topic brainstorming and planning

| Date | Tool | What I asked | What I got | What I did with it |
|---|---|---|---|---|
| 2026-12-10 | Claude (web) | Put in several ideas I brainstormed into Claude and asked for the best one  |  Claude chose Costco's $1.50 hot dog  | 
| 2026-12-11 | Claude (web) | asked for critique of challenge  |  got too vague  | Narrowed my question
| 2026-12-10 | Claude (web) | asked for critique of analysis plan  |  got inconsistencies with question and analysis; still too vague on the how; cost data not named  | Revised my analysis plan to match central question; found and verified sources; added break-even analysis
| 2026-12-10 | Claude (web) | asked for critique of data sources  |  to fix: time frame, the combo-volume "Used for" text, variable-cost sources; optional: warehouse share (629/914 = 68.8%) as a check, backup price source, Andreyeva table number | will make the remaining fixes; deciding whether to add the warehouse-share check |
| 2026-12-11 | Claude (desktop app) | asked for help finding primary sources for every number in my spec, check what it could, and find counterarguments | got a 27-row checklist; confirmed Nov 2026 CPI (336.040) and 245.1M in Costco's own documents; found mixed evidence on whether the combo loses money, the −0.81 confidence interval reaching 1.07, and Costco's own explanation of the FY2025 renewal decline; gave sourced counterarguments for both sides | verified each row; made spec edits |
| 2026-12-11 | Claude (desktop app) | asked how to save figures to my repo and reference them in drafts | got GitHub upload steps, Markdown image syntax with the ../figures/ path, and an explanation that GitHub won't display PDFs inline; Claude confirmed my uploaded PNG matched the original file size when the preview didn't load | uploaded the figures to figures/; used PNG image links in drafts and kept PDFs for the final paper |
| 2026-12-11 | Claude (desktop app) | asked for a critique of my first full draft | flagged the body at ~1,350 words (budget ~1,050–1,100); $4.69 should be $4.68; my rebuttal answered the renewal-decline question instead of the trust/brand objection; missing evidence (2024 fee-increase response; Kahneman et al.'s cost-pass-through finding); thresholds not matched to scenarios; accounting vs. economic profit defined but not applied; typos ("soba," "foregoing") | cut ~130 words; corrected $4.68; rewrote the rebuttal around trust with both pieces of evidence; labeled each threshold by scenario; applied economic profit to the $52–87M; added a renewal-rate reversal trigger and limitation directions |
| 2026-12-11 | Claude (desktop app) | asked for a critique of my revised draft | flagged ~1,220 words (still over); $349M should be $348M; Millerchip quote cited to the 10-K instead of Business Insider; figure image links missing; possible tension between "members accepted the 2024 fee increase" and the benchmark built on the decline that followed it; "foundational to the brand" vs. Fortune's "foundational to success"; reporting lag in the reversal trigger; "Conversely" misused | cut cost details to the appendix; corrected $348M; re-cited the quote to Business Insider (2024); added a sentence tying the fee-increase evidence to the Section 3 caveat; matched Galanti's wording; noted the 7–18 month lag; fixed the connector |

## Errors Caught

- 2026-12-10 — Claude said Costco sold 345 million hot dog combos in FY2025, citing a
  Digital Commerce 360 article. Costco's own 2026 shareholder presentation says 245.1 million,
  and the CFO's earnings-call remarks say "over 245 million," so the 345M was a secondary-source
  error. Using it would have overstated U.S. volume by about 41% and inflated every break-even
  threshold. Verified against the Costco IR presentation and used 245.1M in the spec.

- 2026-12-11 — Claude's first Step 4 checklist said my spec cited Sam's Club's combo price
  as $1.38 and needed a 2026 source. My spec never states a Sam's Club price; the $1.38 came
  from Claude's own earlier research notes. Caught it by checking my spec line by line;
  Removed it from the checklist.

- 2026-12-11 — Claude reported O*NET's food-preparation-worker wage of $16.98 as a median,
  but O*NET's own text calls it an average. Its table labels it the 50th percentile.
  Checked the BLS OEWS page to confirm which measure my spec should cite.

## Reflection
AI was most useful as a critic and a research partner. It caught math errors ($4.69 → $4.68, $349M → $348M), flagged a quote I'd cited to the wrong source, pointed out that my rebuttal answered the wrong objection, and built a checklist that tied every number in my spec to a primary source. It also oversimplified and sometimes made things up. It called O*NET's average wage a median, and it said my spec cited a $1.38 Sam's Club price that actually came from its own earlier notes. The most serious error was its claim that Costco sold 345 million hot dog combos in FY2025, based on a Digital Commerce 360 article. I checked that against Costco's 2026 shareholder presentation, which says 245.1 million, and the CFO's earnings-call remarks, which say "over 245 million." Using the wrong figure would have overstated volume by about 41% and inflated every break-even threshold.
