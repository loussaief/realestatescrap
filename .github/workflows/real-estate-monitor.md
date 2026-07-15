---
emoji: 🏠
description: Daily real estate market monitor that scans listing/price signals and posts a concise brief.
on:
  schedule:
    - cron: "daily on weekdays"
  workflow_dispatch:

permissions:
  contents: read
  issues: read
  pull-requests: read
  copilot-requests: write

tools:
  github:
    mode: gh-proxy
    toolsets: [default]

steps:
  - name: Prepare data directory
    run: mkdir -p /tmp/gh-aw/data

  - name: Fetch market signals
    run: |
      set -euo pipefail
      curl -fsSL --max-time 30 \
        "https://api.github.com/search/issues?q=real+estate+Saudi+in:title,body&sort=updated&order=desc&per_page=20" \
        > /tmp/gh-aw/data/market-signals.json || echo '{"items":[]}' > /tmp/gh-aw/data/market-signals.json

safe-outputs:
  create-issue:
    title-prefix: "Real Estate Monitor:"
    labels: [report]
    close-older-issues: true
    expires: 7

network:
  allowed:
    - defaults
    - local
---

# Real Estate Monitor

## Task
Monitor real estate signals for the Saudi market and create a concise daily brief.

1. Read `/tmp/gh-aw/data/market-signals.json`.
2. Identify the most relevant 3–6 signals related to Saudi real estate, construction, Vision 2030 projects, or residential/commercial market shifts.
3. If there are no relevant signals, call `noop` with a short reason and stop.
4. Otherwise, create an issue summarizing:
   - Top signals and why they matter
   - Possible impact on timing, pricing, or demand
   - Suggested next actions
5. Keep the brief short, actionable, and in plain text.

## Report Structure
- Overview: 1-2 paragraphs
- Critical info: summary stats / signals
- Details: expanded content if needed
- Recommendations: 2-3 next actions

## Safe Outputs
Use `create-issue` for the daily brief. Use `noop` if there is nothing meaningful to report.
