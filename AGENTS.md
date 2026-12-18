# AGENTS.md

Read these project rules before making changes.

## What this repo is

rainmaker-bot is an advisory bot for betting on US-city weather markets on
Polymarket. It gathers weather forecasts from multiple free sources, turns them
into a calibrated probability for each market outcome, compares that probability
to the market price, and produces a daily report of bets ranked by edge
(expected value). A human reviews the report and places bets manually.

Status: MVP 1.0 advisory is live for 11 US cities (phases 0-4 done, the Phase 5
city expansion, the TMIN slice, and the monthly-precipitation slice; only the
daily-precipitation form remains). MVP 2.0 is
code-complete: a scheduled GitHub Actions run (every 3h) persists to Supabase
Postgres and settles past markets against NOAA actuals; a separate daily run
writes the P&L/calibration snapshot (moved off the 3h cadence to bound
Supabase egress); the read-only dashboard lives in `dashboard/` (the Vercel +
Cloudflare Access deploy is an operator step). MVP 3.0 (automated trading) has
started with a paper phase: a dry-run trader will price each recommended bet
against the live CLOB order book and record it without placing orders (design:
`docs/superpowers/specs/2026-11-01-mvp3-trading-design.md`).

## Working principles

The four principles in `~/.claude/CLAUDE.md` apply here: think before coding,
simplicity first, surgical changes, goal-driven execution. This file adds only
what is specific to this project; it does not repeat them.

## Where decisions live

Read these before proposing changes that touch their area:

- `docs/superpowers/specs/2026-05-29-mvp1-advisory-design.md` - the approved MVP
  1.0 design. Architecture, the forecast/calibration/ranking logic, the data
  model, and the phase plan. This is authoritative until the code exists; once
  code lands, the code wins and this doc gets updated in the same PR.
- `docs/architecture/` - stack and policy decisions, the data model, the domain
  math, extracted from the spec as the code lands. Empty at pre-implementation.
- `docs/operations/` - how to run, deploy, and operate the bot: environments,
  secrets policy, the daily-report runbook. Filled in from Phase 1.
- `docs/superpowers/plans/` - dated plans. Existing plans in `docs/plans/` remain available.

When a contradiction appears between code and a doc, the code wins and the doc
is corrected in the same change.

## Core rules specific to this project

These are easy to get wrong and they break the whole premise:

- Rank by edge, not by raw confidence. The "best call" is the one where our
  forecast probability most exceeds the market price, subject to a confidence
  floor and a minimum-source gate. A 95% outcome priced at 97 cents loses money;
  an 80% outcome at 55 cents is a good bet. Never recommend on confidence alone.
- Forecast the exact quantity that settles the market. The resolution source
  (station, agency, rounding, settlement time) is sacred. Getting the wrong
  station or variable makes a perfect forecast worthless. Confirm each market's
  resolution rule before trusting any prediction for it.
- Never emit a recommendation on partial or stale data. If a forecast source is
  down, proceed with the rest and reflect reduced coverage in confidence. If
  Polymarket is down, abort with a clear message. Exclude data past its
  freshness limit and say so in the report.
- Free sources only in MVP 1.0: NWS/NOAA and Open-Meteo. Paid sources are a
  revenue-gated roadmap item, not part of 1.0. Do not add a paid API without it
  being an explicit decision.
- Polymarket access stays read-only through the MVP 3.0 paper phase. No order
  placement, no trading credentials, no funded wallet until the live phase has
  its own sign-off.

## Roadmap (do not pull later phases forward)

- MVP 1.0: advisory. Done for temperature (11 cities, TMAX and TMIN) and the
  monthly-precipitation slice. Only the daily-binary precipitation form remains
  (its Phase 0 rules are captured; the daily form is just unbuilt).
- MVP 2.0: tracking. Done: Supabase Postgres store, daily scheduled runs,
  NOAA-proxy settlement, P&L/calibration tracking, and the web dashboard.
- MVP 3.0: automated trading via Polymarket's CLOB API. Started: the paper
  phase (dry-run trader against the live order book). Live orders wait for the
  go-live criterion in the MVP 3.0 spec and a separate sign-off.

The store is dual-backend: SQLite locally and in tests, Supabase Postgres when
`DATABASE_URL` is set (the cloud run). Keep the shared SQL portable; do not add
SQLite-only features. Changes to existing tables go through migrations in
`store/migrate.py`; new tables go in the base schema.

## Phase order

Phase 0 (discovery spike) is a hard gate. Do not build the forecast pipeline
before confirming that live Polymarket US-city weather markets exist and
documenting how they resolve. If they are absent or thin, stop and raise it (for
example, consider Kalshi) rather than building on an unverified premise. See the
spec for the full phase plan.

## Toolchain

Python 3.11+ managed with uv. Commands:

- Install: `uv sync`
- Run: `uv run rainmaker run` (discovers all live US-city markets; `--reports-dir`, `--db`)
- Settle: `uv run rainmaker settle` (record NOAA actuals for past markets)
- Prune: `uv run rainmaker prune` (drop all-but-latest intraday rows per
  (settled market, UTC day) from prices/predictions/forecasts; bounds storage)
- Track: `uv run rainmaker track` (gross P&L with net-of-fee ROI beside it, an
  interval and a lead split, plus calibration and a per-(variable, lead)
  Brier/hit-rate breakdown; `--since YYYY-MM-DD` restricts the P&L block and
  the breakdown to runs started on or after that date)
- Tail check: `uv run rainmaker tail-check` (claimed-vs-realized tail calibration
  and PIT tail ratios per variable/lead, read-only diagnostic; `--by-hour`,
  `--since YYYY-MM-DD` to restrict to runs started on or after that date)
- Gate sweep: `uv run rainmaker gate-sweep` (replay the recommendation gate --
  min_edge, YES/NO floors, lead filter, venue -- over settled history at
  alternate values, one factor at a time; read-only diagnostic, ad hoc, not
  part of a scheduled workflow; `--since YYYY-MM-DD` matches `track`/`tail-check`)
- Venue decomp: `uv run rainmaker venue-decomp` (decompose the Kalshi-vs-Polymarket
  edge gap: ROI by city x venue, plus a price-proxy reprojection at implied_prob
  vs ask; read-only diagnostic, ad hoc, not part of a scheduled workflow;
  `--since YYYY-MM-DD` matches `track`/`tail-check`)
- Delay replay: `uv run rainmaker delay-replay` (re-price settled recommended
  Polymarket bets at run time +1h/+3h/+6h/+12h from the CLOB trade history, ROI
  per delay and lead beside the recorded-ask ROI, plus a +0h trade-price row;
  missing prices are counted by reason; read-only, ad hoc, not part of a
  scheduled workflow; `--since YYYY-MM-DD` matches `track`/`tail-check`;
  refuses a Postgres DSN unless `--allow-prod`)
- Paper report: `uv run rainmaker paper-report` (report over the paper
  orders: status counts, fill rate, net ROI, execution gap, per-era counts, and
  the PENDING / GO / NO-GO verdict against the go-live criterion; read-only,
  `--db`; the policy era is the `PAPER_ERAS` constant, not a flag)
- Trade: `uv run rainmaker trade` (the paper trader: prices the latest run's
  recommended Polymarket bets against the live order book and records them in
  `paper_orders`; places no order; `RAINMAKER_TRADE_MODE` unset, `off` or
  unknown does nothing, `paper` runs it, `live` is refused; `--db`)
- Snapshot: `uv run rainmaker snapshot` (upsert the daily metrics row the dashboard reads)
- Backfill: `uv run rainmaker backfill --city <X>` (fit a calibration cell and
  backtest accuracy from history; `--city all` covers every city)
- Backtest: `uv run rainmaker backtest` (forecast calibration and win-rate over
  history; synthetic ladder plus a real closed-market reality check, no P/L)
- Backtest P/L: `uv run rainmaker backtest-pnl` (hypothetical betting P/L over
  closed markets, replayed at several leads against the historical CLOB price,
  gated by the same full-calibration policy as the live run; `--city`,
  `--days`, `--leads`, `--reports-dir`, `--db`, `--floor-no`)
- Test: `uv run pytest`
- Lint: `uv run ruff check .`  Format: `uv run ruff format .`
- Type check: `uv run mypy src`

Every command uses local SQLite unless `DATABASE_URL` is set to a postgres DSN
(the scheduled GitHub Actions workflow sets it from a repo secret). The wrh
settlement fetcher uses an embedded weather.gov Synoptic token by default; set
`RAINYDAY_SYNOPTIC_TOKEN` to override it (see `docs/operations/README.md`).
Runtime deps:
httpx, pydantic, numpy, scipy, psycopg. The dashboard in `dashboard/` is
Next.js; verify it with `npm run build` there. API clients are tested against
saved JSON fixtures in `tests/fixtures/`, never live endpoints.

## Repo layout

```
.claude/
  settings.json       project settings; enables the superpowers plugin. The role
                      agents, tm- skills, and review workflows are NOT committed
                      here anymore (#181): they are installed user-scope from
                      the sv-tmueller/orchestrai template repo
src/rainmaker/
  fees.py             the one per-share taker fee helper (no imports; shared by ranking and trading)
  config.py           station registry (11 cities), Target, source config constants
  cli.py              run/settle/prune/track/snapshot/backfill/backtest/backtest-pnl entry points
  domain.py           shared types: Market, Bucket, Precip*, bucket-label parsers
  httpclient.py       HTTP client with retries for transient 5xx/read failures
  backfill.py         NCEI actuals + historical forecasts -> calibration fit; GSOM monthly precip
  backtest.py         forecast calibration + win-rate over history (no P/L)
  pnl_backtest.py     replay closed markets at historical CLOB prices -> betting P/L
  settle.py           settle past markets against NOAA actuals (idempotent catch-up)
  tracking.py         hypothetical P&L + calibration scoring, daily snapshot
  gate_sweep.py       replay the recommendation gate over settled history at alternate values
  venue_decomp.py     decompose the Kalshi-vs-Polymarket edge gap (city x venue, price-proxy)
  delay_replay.py     re-price settled bets at run time +1h..+12h from CLOB trade history (diagnostic)
  recover_gap.py      rediscover + reprice runs missed during the pre-#361 ICAO-guard gap
  settlement_divergence.py  divergence spike: NCEI vs ASOS vs resolved winners
  paper_tracking.py   grade paper orders at settle + the paper-report go-live verdict
  forecasts/
    base.py           ForecastSample, ForecastSet, ForecastSource protocol
    nws.py            NWS fetch + parse
    openmeteo.py      Open-Meteo multi-model and ensemble fetch + parse
    precip.py         precip sourcing (Open-Meteo + NWS QPF + climatology) -> monthly-total moments
    aggregate.py      pool sources, coverage, freshness
    wrh.py            wrh/timeseries (Synoptic API) actuals; token via RAINYDAY_SYNOPTIC_TOKEN
    asos.py           Iowa State Mesonet ASOS actuals (fallback + intl path)
  probability/
    distribution.py   pooled samples -> Gaussian (uncalibrated, sigma floor)
    precip_distribution.py  monthly total -> gamma by method of moments (var floor)
    calibration.py    per-(station, variable, lead) bias/spread fit + apply
    outcomes.py       integrate Gaussian over buckets (continuity-corrected)
    precip_outcomes.py  integrate the gamma over inch brackets + precip_settles
  ranking/
    edge.py           evaluate_market / evaluate_precip_market -> edge-ranked outcomes + gates
  report/
    render.py         terminal + markdown/JSON report, recommended-bets summary
  polymarket/
    client.py         Gamma discovery (read-only): temperature + monthly precip markets
    geoblock.py       geoblock check (read-only) + fail-closed trade guard
    markets.py        event JSON -> Market (target + buckets, ICAO guard)
    precip_markets.py monthly-precip event JSON -> PrecipMonthlyMarket (inch brackets)
    prices.py         CLOB price-history client (read-only) + snap to a timestamp
    trades.py         data-api BUY-fill history (read-only, for backtest asks)
    book.py           CLOB order book client (read-only) + stake fill-price walk
  kalshi/
    client.py         Kalshi discovery (read-only): daily high/low temp + monthly rain, secondary venue
    markets.py        Kalshi temp ladder -> Market (reuses Bucket/Target; per-variable guard)
    precip_markets.py Kalshi rain ladder -> PrecipMonthlyMarket (reuses the precip path)
  store/
    db.py             dual-backend store (SQLite default, Postgres via DSN)
    migrate.py        forward schema migrations (schema_migrations)
    record.py         persist a run (runs/markets/prices/forecasts/predictions)
    query.py          read-back helpers
    prune.py          drop all-but-latest intraday rows per (settled market, UTC day)
  trading/
    sizing.py         flat-stake sizing + risk caps (pure, no I/O)
    pricing.py        fee-aware paper fill walk + closed-form limit price (pure, no I/O)
    trader.py         paper trader: fresh run -> candidates -> sizing -> book -> paper_orders
dashboard/            read-only Next.js dashboard (Vercel, behind Cloudflare Access)
deploy/               systemd units, wrapper and env template for the 3h job on a host (runbook: docs/operations/host-deploy.md)
.github/workflows/
  daily-run.yml       scheduled cron (every 3h): run -> settle -> prune against Supabase
  daily-diagnostics.yml  scheduled cron (daily): snapshot -> track -> tail-check against Supabase
  ci.yml              lint/format/type/tests + dashboard build on every PR and main push
  regrade.yml         on-demand: bulk-regenerate US Polymarket outcomes on the current source
  delay-replay.yml    on-demand: delay-replay against prod (one full read per dispatch; since: regime, all, or YYYY-MM-DD); output in the job summary and an artifact
  snapshot-backfill.yml, backfill.yml, backup.yml, gate-sweep.yml,
  weekly-metrics.yml, keepalive.yml   on-demand/scheduled operators (see the files)
tests/
  fixtures/           saved API responses (NWS, Open-Meteo, NCEI, Polymarket)
  test_*.py           unit and I/O tests (pytest-httpx for mocked HTTP)
docs/
  architecture/       stack and policy decisions, data model, domain math
  operations/         run/deploy/operate: environments, secrets, runbooks
  superpowers/plans/  dated implementation plans
  superpowers/specs/  approved designs, YYYY-MM-DD-<topic>-design.md
```

The golden end-to-end test (fixture markets and fixture forecasts in, expected
ranked report out) is the safety net for the whole pipeline; keep it green
before any change that touches forecasting, calibration, or ranking.

Every skill and workflow built in this repo carries the `tm-` prefix
(`/tm-advisor`, `/tm-kickoff`, `/tm-review-changes`, and so on). The prefix
marks them as this project's own commands, so they are easy to tell apart from
the out-of-the-box and plugin skills (superpowers and the like) in the same
list. New project commands follow the same rule: name them `tm-<thing>`.

## How we work

### Commits

- Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `test:`,
  `refactor:`, `perf:`, `build:`, `ci:`. Imperative mood, lowercase, no period.
  The body explains why, not what.

Respect the phase order. Phase 0 remains a hard gate.

## Testing

The math (distribution, calibration, outcome probability, edge ranking) is TDD:
write the failing test against synthetic inputs with known answers first, then
the code. API clients are tested against saved JSON fixtures, never live
endpoints. Keep a golden end-to-end test that turns fixture markets and fixture
forecasts into an expected ranked report.

## Writing style (commits, PRs, docs, comments)

- No em dashes. Use regular hyphens, commas, or parentheses.
- No AI-cliche phrases ("leverage", "robust", "seamless", "comprehensive",
  "elevate", "delve", "in the realm of", "it's worth noting", "moreover",
  "furthermore"). Plain direct English. Short sentences.
- Add a comment only when the why is non-obvious. Do not restate what the code
  does.

## What not to do

- Don't push directly to `main`. Open a PR.
- Don't merge a PR that has not run the full check suite (lint, type check,
  tests including the golden e2e).
- Don't bypass git hooks (`--no-verify`). If a hook fails, fix the cause.
- Don't improve `.claude/` machinery only in this repo. Change the template
  repo (sv-tmueller/orchestrai) first, then reinstall it user-scope
  (`/plugin install orchestrai@orchestrai`); local-only edits are
  overwritten by the next install.
- Don't introduce a new dependency without saying why in the PR body.
- Don't point agent or ad hoc measurements at prod Supabase. Run them against a
  local store. The analysis scripts in `scripts/` refuse a Postgres DSN unless
  you pass `--allow-prod`; pass it only when the answer needs prod data, because
  every full read costs free-tier egress (#469).

## When in doubt

Ask. A 30-second clarifying question beats a 30-minute wrong direction.

Run the full check suite including the golden end-to-end test before review.
Stop for Thomas on new costs, dependencies, irreversible actions or conflicts
with architecture decisions. Leave `CLAUDE_CODE_SUBAGENT_MODEL` unset.

Claude Code and Codex use the local flow below by default. Keep the project
rules, safety gates and checks above. Use the legacy issue workflow only
when Thomas explicitly requests it. Keep GitHub settings and CI unchanged.

## Local flow

- Flow: local
- Integration branch: next

Read the milestone and trial notes before proposing work. Brainstorm with
Thomas and agree where the idea belongs. Keep each plan to 1 to 3 human
hours. Split larger work before starting. Use Superpowers brainstorming
and writing-plans. Cut the plan branch from next before committing the
design in docs/superpowers/specs/. Record the starting SHA as `Review base:`
in the plan under docs/superpowers/plans/. On project-sized designs, one
fresh builder check lists open questions. Ask Thomas to approve the design,
then write and commit the plan and ask him to approve the plan before building.

For an obvious low-risk change that fits in one message, show the exact edit
and wait for approval. Make it on its own branch from next, verify, commit,
push the branch and report. Skip the formal design, plan and review. Use a
normal plan for uncertain changes or ones affecting safety or data.

Execute normal plans with superpowers:executing-plans, Native, never
subagent-driven-development. Thomas tries the build and decides whether to keep it.

- Models: the session's model is the higher tier. Dispatch the builder check and the reviewer on it. Dispatch the developer one tier lower (Fable to Opus, Opus to Sonnet). Never dispatch anything on a model above the session's.
- Effort: medium for the session and every sub-agent.
- Developer, reviewer and builder check are general-purpose sub-agents. Never use the agent types named developer or reviewer: they belong to the old flow.
- The developer sub-agent executes the whole plan with superpowers:executing-plans. One developer run per plan, never one per task. More than one developer only for "Parallel groups" that Thomas confirmed in the plan: at most three, disjoint files, one worktree each, merged by the reviewer.
- The developer stops after the last task's ledger line and reports. It does not run the final review, the fix pass, the ledger cleanup or superpowers:finishing-a-development-branch.
- The reviewer may edit. It fixes findings that pass the gate below itself, each with a failing-then-passing test, commits them, and runs the check suite once at the end. It does not refactor, rename, or restyle.
- Wrong direction: if the build does not do what "Done means" asks, or a fix would mean rewriting a task, the reviewer fixes nothing, reports, and stops. Thomas decides.
- The reviewer's report lists every fix with its test, and everything it left alone.
- The final review covers Review base..HEAD only.
- Push the plan branch to origin after each completed task. It is not a shared branch.
- At finish: keep the plan branch and push it. No PR. Do not show the finish menu.
- Before deleting the ledger: append "## Outcome" to the plan file (rulings, deferred minors, not verified) and commit it.
- Never push or merge to main or to the integration branch. Thomas merges kept plans into the integration branch. main changes only by the milestone PR.
- The milestone PR is merged with a merge commit, never squash or rebase.
- Read GitHub issues only when Thomas requests inbox triage. Preview, hold uncertain items, and get approval for exact backlog lines before saving. After integration into remote next, preview eligible numbers and confirm before closing that exact list on a separate request.
- Notes from trying the build live in docs/feedback.md; read it before proposing work.
- docs/milestone.md names the current milestone, its "Done means", and its plans. Read it before proposing work; say whether a new idea belongs to it, to docs/later.md, or to the next milestone.

Scope rules:

- Every design states "Done means" (a short checklist) and "Not now" (what is left out on purpose).
- Build to "Done means" and stop. Do not improve beyond it.
- Anything noticed on the way that "Done means" does not need goes to docs/later.md as one line and is not worked on in this plan.
- Tests: write the tests "Done means" needs. No tests for cases outside it.
- Docs: write the docs "Done means" needs. Do not correct or extend other docs in this plan; note them in docs/later.md.
- Review Focus in a plan: at most two lines, only for crashes or lost data.
- In the final review, only findings that break "Done means", crash, or lose data enter the fix pass. Everything else goes to docs/later.md. Do not re-grade other findings upward.
- A ruling may narrow the work or keep it the same size. A ruling that would widen it is a stop: report and ask.
- If the same check fails after two fix attempts, stop and report instead of digging.

Use `plan/<slug>` branches. Commit the design, plan, implementation and
outcome on the plan branch. Run the project's applicable checks. Write
failing tests first for changes to logic. Keep the task ledger local.
If feedback notes do not exist yet, start them with the first trial.
