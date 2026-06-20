# Cap Table Simulator — Model Contest

Same prompt. Same task. Two model+harness pairs. Which one builds a correct cap-table simulator faster and cheaper?

**[View the site](https://mychaelangelo.github.io/captable-sim-contest/)**

## Entries

| | Opus 4.8 — Claude Code | GLM 5.2 — opencode |
|---|---|---|
| Cost | $2.33 | $0.31 |
| Wall-clock | 5:27 | 5:38 |
| Correctness | Pass | Pass |

Both simulators passed the correctness oracle. GLM built the same correct result for ~1/7th the cost in comparable time.

Full methodology and results: [results.md](results.md)

## What was built

A single self-contained HTML file (no external dependencies, works offline) with an interactive cap table for a startup's first priced round — editable founder shares, three round inputs with synced sliders, animated ownership donut chart, and correct option-pool-shuffle math.
