# Projects built with Claude

A portfolio of systems I designed and built using Claude (Claude Code and the Claude API) as my
engineering partner. I set the goals, made the design calls and ran each system day to day;
Claude wrote most of the code alongside me.

Most of these run unattended on my own machine on a schedule (macOS `launchd`) and report back
to me over Telegram. Source code stays private because it touches brokerage accounts and personal
data. This page explains what each project does and how it is put together.

**Stack across projects:** Python, JavaScript/Node, Claude API and Claude Code (headless + subagents),
local LLMs via Ollama, Telegram Bot API, Excel automation (openpyxl), PowerPoint generation
(python-pptx), static sites on GitHub Pages, macOS launchd scheduling, Obsidian as a knowledge base.

---

## AI agent systems

### Brain: a multi-agent "personal COO"
An orchestrator agent that takes requests (typed or sent from my phone) and routes them to
**13 specialised subagents**: a quant researcher, three hedge-fund-style analysts (fundamental,
macro, tail-risk), a portfolio manager, a risk manager, a real-estate scout, a business-ideas
researcher, a personal-admin helper and an execution agent that is gated behind human approval.

- **How it works:** the analysts run in parallel on one question, a portfolio-manager agent combines
  their views, and a risk-manager agent sizes and hedges the result before anything reaches me.
  Every finding is written to an Obsidian vault that works as the system's long-term memory.
- **Telegram bridge:** a long-polling daemon (~500 lines of Python) pipes my phone messages into
  headless Claude Code sessions and sends the replies back, keeping the conversation going between messages.
- **Scheduled jobs:** an evening research run, a pre-close risk scan, a weekly self-review that
  scores the system's own hit rate, health audits and a nightly snapshot of the vault to git.
- **Guardrails:** hard rules about what the system may and may not do on its own. It never places
  real-money orders; it prepares an exact order ticket and a human submits it. It records
  every open decision for accountability.

### OpenClaw: local-first LLM routing
A local multi-agent setup that runs on a small open model (Qwen via Ollama) by default and **escalates
to a frontier model (Claude)** only when a request needs it. A `main` agent hands work to subagents
that each have their own workspace and model. Lifecycle hooks handle escalation, boot context,
command logging and session memory. A token-authenticated local gateway and a device-side denylist
block sensitive actions such as camera, SMS and contacts.

---

## Trading & quantitative tools

### bball-edge: basketball player-prop scanner
An automated research system that models WNBA/NBA player points, rebounds and assists and compares
those projections to sportsbook lines. *(~11k lines of Python)*

- Pulls box-score data (ESPN public API) and odds across soft and sharp books (The Odds API).
- Model: projected minutes × per-minute rate for each stat × an opponent adjustment → probability of
  going over the line. Removes the bookmaker margin, combines the result with the sharp-book
  consensus, and flags edges.
- Judges itself on **closing-line value (CLV)** rather than win rate, with a self-calibrating
  shrinkage factor and a 200-bet paper-trading threshold before any real money is used.
- Produces phone-friendly heatmap reports, Telegram alerts, and a public static dashboard rebuilt
  from the paper ledger: **[live picks dashboard](https://schredder1234.github.io/jstraded/)**.
- Switching leagues (WNBA → NBA) is a configuration change.

### Paper-trading ledger & track record
A scorecard that records every high-conviction call the system makes, so I can judge whether the
picks are actually profitable before deciding to follow any of them. Entries are priced from live
option chains, exits are managed automatically (target / stop / time-stop / broken thesis), and
every sale is reported. Produces an Excel ledger, daily HTML reports and batch summaries by idea type
and by the agent that suggested it. *(~2.7k lines)*

### Brokerage API integration layer
A typed order model (orders, legs, fills, account snapshots), a pre-flight validator (position-size,
structure and risk-gate checks), OAuth 2.0 token management, and mapping of multi-leg option
orders to the broker's JSON format. Used read-only for quotes, chains and positions. A built-in
mock client means no order can be sent by accident. *(~4.8k lines)*

### Automated markets newsletter
A pipeline that turns the private research into a general, educational newsletter issue. A single
headless Claude call runs with a strict "publish-safe" prompt (no personalised advice, positions
disclosed only in aggregate). The issue is saved as a beehiiv **draft** for human sign-off and
previewed on Telegram.

### Portfolio sector analysis
Classifies every holding by sector and industry and compares the weights with the S&P 500
benchmark. Outputs a five-sheet Excel report of over- and under-weights.

---

## Real estate

### Real-estate deal screener (Miami / Boston / Puerto Rico)
Turns a listing pool into a ranked, underwritten shortlist.
- Pulls listings, then layers in Zillow home-value and rent indices (with 1/3/5-year momentum) and
  Census ACS data.
- Underwrites each listing: rent estimate, market-specific expenses, NOI, cap rate, DSCR,
  cash-on-cash, the rent increase needed to reach a 1.20× DSCR, and $/sf compared with nearby listings.
- Scores each deal from 0 to 100 on yield, price versus comparables and value-add signals.

### Commercial acquisition underwriting model & investor decks
A financial model, generated in code, for a ~94,000 SF single-tenant education campus acquisition.
`build_model.py` generates the Excel model (edit the script, never the workbook), and
`build_decks.py` sets the model's inputs and reads its outputs to produce the investor
presentations. The model covers alternative investor-return setups (carried interest vs. fixed fee)
and lower-leverage cases, plus an audited-expense review and an investment memo.

### Multifamily underwriting platform (consulting)
Helping extend an existing multifamily underwriting platform (FastAPI + Next.js) toward a
vertically integrated asset-management tool. The focus is a document pipeline that takes the
financials that arrive by email, reads them and stores them with their source attached, so nobody
retypes the numbers by hand.

---

## Experiments I shut down (and why)

Part of building with AI is knowing when to stop. These were built, tested on live data, and retired:

- **Reddit "hype" stock scanner:** a mention-velocity scanner plus backtest. The data showed that
  mention spikes didn't turn into useful picks, so I shut it down.
- **Opening-range-breakout day-trading monitor:** an automated intraday system with fill watching
  and end-of-day flattening. It lost money in live testing, so a kill switch was triggered and I
  went back to catalyst-driven research.
- **Prediction-market arbitrage sweeps:** cross-venue arbitrage scanning, deactivated because
  apparent edges rarely held up once checked by hand on both venues.

---

## How I work with Claude

- **Specification first:** each project starts as a written brief with explicit success criteria
  (for example "positive average CLV over 200 bets" rather than "win a lot").
- **Agents with clear roles:** narrow subagents with their own instructions and output locations, combined by an orchestrator.
- **A human approves anything with real-world effects:** anything that spends money or contacts
  someone stops at a draft or ticket for me to approve.
- **Measure and retire:** every system keeps a ledger or log, so I judge it by its record.
