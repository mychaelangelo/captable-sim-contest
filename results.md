# Cap Table Simulator — Harness/Model Benchmark
 
Comparison of two harness + model combinations building the same self-contained
"Cap Table Simulator" from an identical prompt. 
 
**Correctness oracle (defaults $22M pre / $3M in / 8% pool):**
$25M post-money · $20.00/share · 150,000 investor shares (12%) ·
100,000 pool shares (8%) · founders 80% (40/40) · all rows sum to 100%.
 
Both are single clean runs (did not average over multiple runs).
 
---
 
## Comparison summary
 
| Metric | Opus 4.8 — Claude Code | GLM 5.2 — opencode |
|---|---|---|
| Model (slug) | claude-4.8-opus-20260528 | z-ai/glm-5.2-20260616 |
| Provider (via OpenRouter) | Anthropic | Z.AI (pinned) |
| Wall-clock (`time` total) | 5:26.92 (~327s) | 5:37.52 (~338s) |
| Requests (generations) | 31 | 28 |
| Total cost | **$2.33** | **$0.31** |
| Input tokens (total) | 2,418,681 | 622,326 |
| — of which cached | 2,327,837 (~96%) | 543,232 (~87%) |
| Output tokens (total) | 24,080 | 12,391 |
| Reasoning tokens (total) | 1,493 | 3,369 |
| Browser self-verification | Yes (Playwright MCP) | Yes (Playwright MCP) |
| Self-caught + fixed a bug | not reported | Yes (4 bugs caught + fixed) |
| Correctness vs oracle | Pass (all values exact) | Pass (all values exact) |
 
> Both are clean single-provider runs through OpenRouter. Headline contrast:
> GLM did the same correct build for ~1/7th the cost ($0.31 vs $2.33) in
> roughly the same wall-clock.
 
---
 
## Opus 4.8 — Claude Code (complete)
 
**Setup:** Claude Code, headless (`claude -p`), routed through OpenRouter's
Anthropic skin. Playwright MCP attached for browser verification.
 
**Metrics (from OpenRouter CSV, 31 generations):**
- Total cost: $2.33 (net, after cache discount; cache saved ~$10.36 vs uncached)
- Input tokens: 2,418,681 total — 2,327,837 cached (~96%), heavy prompt-cache reuse
- Output tokens: 24,080
- Reasoning tokens: 1,493 (very low — minimal extended thinking on this route)
- Wall-clock: 5:26.92
- Run window: 15:53:10 → 15:58:27

**Verified behaviors (self-reported, browser-checked over HTTP):**
- First load: Founder A/B 500,000 each (50/50), Total 1,000,000 / 100%,
  post-round column + 4 KPIs empty, donut 50/50, no JS errors.
- Apply (defaults): $25,000,000 post-money, $20.00/share, investor 150,000
  (12%), pool 100,000 (8%), founders 80% (40/40), total 1,250,000, sums to 100%.
  Donut animates to four-way split; founders shown 100% → 80% with delta badges.
- Pool-shuffle generalizes: at 10% pool → $19.50/share, founders 78%, investor
  still 12% (pool dilutes founders, not investor). Correct.
- Revert-to-BEFORE on any round-input edit (field or slider); synced controls.
- Live founder edits (750,000 → 60/40) preserve focus and caret.
- Reset restores defaults and returns to BEFORE.
- Offline/clean: only request is index.html itself (inline SVG favicon).

**Verdict:** Correct and complete. Cost is the headline trade-off. 
 
---
 
## GLM 5.2 — opencode (complete)
 
**Setup:** opencode, headless (`opencode run`), `openrouter/z-ai/glm-5.2`,
served by Z.AI. Provider pinned (`order: ["z-ai"]`, `allow_fallbacks: false`)
and `small_model` pinned to GLM via opencode.json, so the run is single-provider
and Haiku-free. Playwright MCP attached.
 
**Metrics (from OpenRouter CSV, 28 generations, all Z.AI):**
- Total cost: $0.31
- Input tokens: 622,326 total — 543,232 cached (~87%)
- Output tokens: 12,391
- Reasoning tokens: 3,369 (more than Opus's 1,493 — most of it in the build
  generation, which alone reasoned ~2,186 tokens over ~116s)
- Wall-clock: 5:37.52
- Run window: 16:25:55 → 16:31:22

**Verified behaviors (browser-checked over HTTP; strong self-correcting loop):**
- Caught and fixed FOUR of its own bugs during verification: a dead duplicate
  `renderKpics` function, founder rows hidden on first load, the Total-shares
  row not updating to 1,250,000 after Apply, and a founder-edit state-key
  mismatch (`state["a"]` vs `state.founderA`) — re-verifying after each fix.
- First load: two founders (50/50), Total 1,000,000 / 100%, donut 50/50, KPIs
  empty, console clean (favicon 404 only).
- Apply: investor 150,000 (12%), pool 100,000 (8%), founders 40/40 (80%),
  total 1,250,000, KPIs $25M / $20.00 / 12% / 100%→80%, donut animates to four.
- Revert-to-BEFORE on round-input edit; live founder edits (900k → 64.3/35.7);
  Reset restores defaults.
- Self-contained: inline CSS/JS, hand-drawn animated SVG donut, synced
  sliders + numeric fields, vanilla transitions, works offline.

**Verdict:** Correct and complete, at roughly 1/7th the cost of Opus and comparable
wall-clock. The standout is the agentic loop: it shipped a buggy first draft
but the browser-verify cycle caught and fixed four real defects before finishing,
which is exactly the behavior the prompt's verification step is meant to elicit.
 
---
 
## Methodology notes / caveats
 
- **Single runs.** Each cell is one run; agentic runs vary. Repeat 3x in fresh
  folders for a defensible average before publishing.
- **Opus route asymmetry.** Opus ran through OpenRouter's Anthropic skin, where
  extended thinking may not fully carry over (reasoning tokens were only ~1,500).
  For a "true native Opus" number, re-run on the native Anthropic API. GLM is on
  a more standard path. Flag this in any writeup.
- **GLM provider pinning.** GLM is multi-provider on OpenRouter (this run: Wafer).
  Pin the provider (`order` + `allow_fallbacks: false`) so all GLM runs hit the
  same backend.
- **Cost ≠ efficiency across models.** Compare token counts to judge effort;
  compare dollars as the real bill. Opus is far pricier per token by design.
- **Time isn't perfectly comparable** across harnesses (different tool-call
  overhead), but both did the browser-verify loop, so they're in the same
  condition.