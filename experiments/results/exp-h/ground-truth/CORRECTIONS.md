# Ground-truth sheets — post-hoc corrections (added 2026-11-17)

The ten sheets `sheet-1..10.md` in this folder are the pre-registered versions, committed on
2026-07-24 before any report was generated. They are left **unchanged** (their sha256 hashes in
`../PROVENANCE.md` still hold). During the 2026-11-17 review of the article, after all three
scoring passes, five measured values in four sheets were found to be computed inconsistently.
The article's Table 1 prints the corrected values listed below.

**No score changes.** Every corrected value lies in the same data-supported range the scorers
used, so the phenomenon points, error counts and hallucination counts of passes I–III are
unaffected.

## Burned fraction (wildfire, reports 7 and 8)

The metric (D34) is: non-left-column ash / (all trees − left-column trees). The sheets instead
divided by the step-0 count of non-burning trees. That count also leaves out the column-1 trees
ignited at step 0.

| Report | Sheet value (pre-registered) | Corrected value | Data-supported range (unchanged) | Evidence |
|---|---|---|---|---|
| 7 (p = 0.50, rep1) | 0.0594 = 107 / 1802 (5.9 %) | **0.0585 = 107 / 1830 (5.8 %)** | 0.04–0.15 | rep1 export, step 10: 107 ash with x > 0; EXP-F sweep manifest `burned_frac` 0.05847 |
| 8 (p = 0.70, rep1) | 0.9925 = 2502 / 2521 (99.25 %) | **0.9773 = 2502 / 2560 (97.7 %)** | 0.96–0.99 | rep1 export, step 85: 2 547 ash, 2 502 with x > 0; 2 605 trees, 45 in the left column; EXP-F sweep manifest `burned_frac` 0.977344 |

## Step counts (reports 1, 2 and 8)

The engine records steps 0…T and reports `steps_completed` = T + 1. Sheets 1, 2 and 8 gave the
last step index, while sheets 5 and 6 gave the count. The article now prints counts throughout.

| Report | Sheet value | Corrected (count of executed steps) | Source |
|---|---|---|---|
| 1 | 45 steps | **46** | `*-simulation.json` / `run.json` of the run |
| 2 | 44 steps, ≈ 2.3 agents/step (100 / 44) | **45**, ≈ 2.2 agents/step (100 / 45) | `*-simulation.json` / `run.json` of the run |
| 8 | 85 steps | **86** | EXP-F sweep manifest |

The step counts in sheets 5 and 6 (98 and 46) were already counts and are unchanged.

## Labelling only (no value changed)

The per-agent egress times in sheets 5 and 6 (10.8 ± 6.4 s and 6.76 ± 3.25 s) are condition
means over 5 runs (`exp-e/stats.json`), not values of the single analysed run. Table 1 of the
article now labels them that way.

Number registry with the same corrections: `../../_article/KEY-NUMBERS.md` §7d.
Table generator: `../../../harness/exph_tables.py` → `../../_article/tables/TABLES.md`.
