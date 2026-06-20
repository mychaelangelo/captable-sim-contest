Build a single self-contained HTML file, index.html, called "Cap Table
Simulator" — an interactive tool for a founder-owned startup's first
priced round.

HARD CONSTRAINTS:
- One .html file, all CSS/JS inline. No external resources of any kind
  (no CDNs, scripts, fonts, or network calls) — it must work fully offline.
- Draw the ownership chart yourself (inline SVG or canvas), no charting
  library. Animation is expected — write your own transitions in vanilla
  JS/CSS; smooth motion on state changes is part of the quality bar.
- Must render correctly on first load with no JS errors, and every control
  must work.

STARTING CAP TABLE (founder-owned): Founder A 500,000 shares, Founder B
500,000 shares. No investor or pool yet. Share counts are editable numeric
inputs; ownership % is computed from them and updates live. First load shows
just these two rows (50% each) plus a Total row, and the chart shows 50/50.

THE ROUND adds a new investor and creates an option pool at once. Three
inputs, each with a synced slider AND numeric field:
- Pre-money valuation (default $22,000,000)
- Investment amount (default $3,000,000)
- Option pool, as % of post-money (default 8)

ROUND MECHANICS (must be correct):
- Post-money = pre-money + investment; investor % = investment / post-money.
- The new pool equals the target % of POST-money fully diluted shares, and
  is issued from the pre-money ("option pool shuffle") — so it dilutes the
  founders, not the investor.
- Price per share = pre-money / (founder shares + new pool shares);
  investor shares = investment / price per share.
- Every holder's % recomputes on the new total and sums to exactly 100%.
- Defaults must yield: $25M post-money, $20.00/share, 150,000 investor
  shares (12%), 100,000 pool shares (8%), founders 80%.

TWO STATES:
- BEFORE (default): only the two founders shown; post-round % column and the
  four KPIs are empty.
- AFTER ("Apply round" clicked): investor and pool rows appear, post-round %
  fills, the chart transitions to the four-way split, KPIs populate, and the
  founders' % visibly drops.
- Editing any round input reverts to BEFORE until Apply is pressed again;
  editing founder shares is always live. "Reset" restores all defaults and
  returns to BEFORE.

LAYOUT (top to bottom): title + one-line description; ownership section
(holder table with a Total row, plus the chart); the three round inputs; a
row of 4 KPI tiles — post-money, price per share, investor %, and founders'
combined % shown before → after.

Aim for a clean, modern, light-mode, professional look suitable for a
founder demo; make your own tasteful choices. Correctness first, polish
second.

VERIFY BEFORE FINISHING: you have a Playwright MCP browser tool;
use it (serving over http), don't just describe testing. Confirm first load, 
Apply, and Reset all behave as above, inputs work correctly, and the console 
is clean; fix and re-check anything broken. Deliver only the saved index.html
and save it in the current folder. Do not print the HTML in your reply.
