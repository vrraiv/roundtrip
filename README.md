# roundtrip

This project studies the economics of New York's ride-hail market using the city's public
trip data. The TLC publishes trip records for high-volume for-hire vehicles, which in
practice means Uber and Lyft and amounts to 15–20 million trips a month. A pipeline re-runs
on these records every month and applies causal inference, heterogeneous-effect estimation
and standard ML to them. Nothing is published until it has passed owner review.

![Post-period effects on the CBD under three comparisons](REPORTS/figures/comparisons.png)

The public site at https://roundtrip.vikramrai.com shows the last approved release, along
with the owner's notes and the charts.

## Headline results

The latest approved release (2026-09, approved with notes) covers the first year of
congestion pricing, from January 5, 2025 to January 3, 2026. The table below shows the
estimated effects on the CBD under three comparisons. Each estimate is measured against the
counterfactual, net of what happened in comparable zones outside the CBD.

| Outcome             | Prior-year comparison | Synthetic control   | Pre-window comparison |
| ------------------- | --------------------- | ------------------- | --------------------- |
| CBD pickups         | -4.6% [-5.2, -3.9]    | -5.6% [-15.9, +4.6] | -4.8% [-6.7, -2.8]    |
| Mean wait for a car | -5.0% [-6.0, -4.1]    | -1.5% [-4.2, +1.2]  | -5.4% [-7.2, -3.6]    |
| Mean base fare      | +6.1% [+5.6, +6.6]    | +2.0% [-0.5, +4.5]  | +6.4% [+4.5, +8.5]    |

The ranges are 95% intervals, and for the synthetic control they are conservative and based on placebos,
which is why they are much wider than the other two. All three designs point
in the same direction: fewer pickups, shorter waits and higher fares. But the
synthetic control cannot rule out the absence of an effect for any of the three outcomes.
The full report, with diagnostics, placebos and limitations, is in
[REPORTS/congestion_pricing.md](REPORTS/congestion_pricing.md).

The review of the 2026-08 release raised one caveat, which is that the CBD was losing trip
share throughout 2024. This complicates both the event study design and the synthetic
control, and it led to a redesign of the trips synthetic control, recorded in
[reviews/2026-10-29-synth-redesign.md](reviews/2026-10-29-synth-redesign.md). From the next
release onward, the trips comparison is the step-adjusted, seasonally anchored design.

The numbers on main may be a newer candidate than the published release.
[releases/index.json](releases/index.json) records what has been approved, by whom and with
what notes.

## Status

The project is in phase 2, which covers the event study, the synthetic control, the report
and the review gate.

| Phase | Scope                                                                                        | State                               |
| ----- | -------------------------------------------------------------------------------------------- | ----------------------------------- |
| 1     | Config, ingest, validation suite, zone-hour panel, CI green                                  | done; 44 months in R2               |
| 2     | Congestion-pricing analyses, diagnostics, first report, review gate, candidate PR end to end | this PR; HTE causal forest deferred |
| 3     | Wait-time and driver-pay models with drift monitoring; uplift on an RCT                      | later                               |
| 4     | Optional: Chicago, weather, interactive site                                                 | maybe                               |

## Phase 1 on real data

Two months were processed end to end on the standard GitHub Actions runner from the
`phase-1/scaffold` branch, in runs 40607735699 and 40607914444. R2 was not configured for
these runs, and the outputs were kept as workflow artifacts.

| Month   | Rows       | Raw size | Wall time | Peak RSS | Validation | Schema         | Panel               | Sample              |
| ------- | ---------- | -------- | --------- | -------- | ---------- | -------------- | ------------------- | ------------------- |
| 2024-12 | 21,068,851 | 507 MB   | 19 s      | 2.3 GB   | pass       | hvfhv-2019     | 365,227 rows, 23 MB | 96,758 rows, 3.7 MB |
| 2025-01 | 20,405,666 | 491 MB   | 23 s      | 2.2 GB   | pass       | hvfhv-2025-cbd | 364,630 rows, 23 MB | 96,774 rows, 3.7 MB |

Both runs stayed well inside the 10 GB DuckDB cap, so a 44-month backfill takes about 20
minutes of runner time. At about 27 MB of derived output per month, the R2 footprint from
January 2023 to date is about 1.2 GB, inside the 2 GB target. If that becomes a constraint
later, rounding the panel's floats or trimming columns would halve it.

These two months reveal three important limitations of the data:

- In every month checked, 1.2% of trips have a pickup timestamp earlier than the request
  timestamp; that is, 221,000 of 18.5 million trips in January 2023. This looks like a steady
  reporting quirk, and the affected trips are excluded from wait-time means. The owner
  decided that the check stays hard, with its own 5% limit
  (`max_pickup_before_request_share`), so that only a real break stops the run.
- `on_scene_datetime` and `originating_base_num` are null for about 25% of trips through
  February 2025, because Lyft did not report them, but from March 2025 `on_scene_datetime`
  is filled for all but 4.5% of trips. The null-rate check treats a fall like this as a soft
  warning and a rise as a hard failure.
- In January 2025, the mean `cbd_congestion_fee` on pickups in the 38 CBD zones is $1.48,
  against a per-trip charge of $1.50, and $0.14 elsewhere, which is consistent with the MTA
  zone list used in `config.py`.

## What runs every month

1. **Discover:** The pipeline probes TLC's CDN for months not yet in the manifest, with one
   HEAD request per month from the configured start month to today.
2. **Ingest:** The month's parquet file, about 500–700 MB, is streamed to a transient cache,
   and its SHA-256 is computed as it streams. Its size, hash, ETag, row count and column
   types are recorded in `manifest.json`. The raw file is deleted at the end of the job,
   since TLC is the archive.
3. **Validate:** The schema is versioned by month, since `cbd_congestion_fee` first appears in
   2025. The checks compare the row count with the trailing 12-month median and null rates
         with bands built from history. They also check timestamp order and month membership,
         fare and pay sanity, zone IDs against the lookup and licence codes against known bases.
         A hard failure stops the run and opens a GitHub issue, while the validation report is
         written as JSON and Markdown and attached to the candidate PR.
4. **Build: ** The pipeline builds two parquet outputs: a zone-hour panel by pickup zone × hour ×
   base, with trip counts, waits, fares, surcharges, driver pay, tip rate and shared-ride
   shares, and a fixed-seed, stratified trip-level sample with sampling weights.
5. **Record: ** A `run.json` file records the git SHA, the manifest hash, package versions and
   the full config, and the derived outputs are mirrored to Cloudflare R2, within 2 GB in
   total.
6. **Analyze: ** The analyses run on the full panel and produce one `estimates.json` bundle plus
   figures. They include the synthetic control for the CBD, with the 2023 test window and
   placebo-in-space inference, and the three comparisons (prior year, synthetic control and
   pre-window). They also include zone-week event studies against two control groups, with
   pre-trend tests, and fake-date and fake-zone placebos.
7. **Report and open a candidate PR:** `REPORTS/congestion_pricing.md` is rebuilt from the
   bundle, with a review dashboard that shows the validation table, the estimates side by
   side with the last approved release, and what changed. The PR `candidate: YYYY-MM`
   carries the report, the review record to fill in, the validation reports and the
   manifest.

Each month is processed in one GitHub Actions job, on a runner with 4 cores and 16 GB, with
DuckDB capped at 10 GB and 4 threads. The backfill workflow loops over a range of months in
sequence and prints the peak RSS and wall time for each month to the job summary.

## Data

- TLC HVFHV trip records, as monthly parquet files from January 2023 onward. The owner
  confirmed the start month, which is set by `ROUNDTRIP_START_MONTH`. The fields used are
  the request, on-scene, pickup and dropoff times, pickup and dropoff zones, miles and
  time, fares and pay (base fare, tolls, surcharges, tips and driver pay), shared and
  accessible-vehicle flags, and the dispatching base.
- The TLC taxi zone lookup, which lists 265 zones with their boroughs.
- The CBD zones, which are the 38 taxi zones in the MTA's Central Business District Taxi
  Zones dataset. They are hard-coded in `config.py`, with the source noted, and the owner
  is to confirm the treatment of the boundary before estimation.

Raw data never enters git or R2. Only derived outputs do.

## Review process

The owner, an economist, is the reviewer. Every candidate PR carries the validation
reports, the estimates side by side with the last approved release, the placebo results and
a plain-language list of what changed. It also links to a preview of the site built from the
candidate, which is a Cloudflare Pages preview deployment marked "Not yet reviewed". The process:

1. Read the preview site, or `REPORTS/congestion_pricing.md` on the candidate PR, starting
   with "What the reviewer should look at".
2. Open the review form linked from the PR, answer it and submit it. The form is a GitHub
   issue form with the month and run id already filled in. The `review` workflow writes
   `reviews/YYYY-MM.md` from the answers, checks it, and refuses a form whose run id is not
   the candidate's. On approval it merges the PR and starts `publish.yml`, and on rejection
   it records the reason in `releases/index.json` and closes the PR. Only the repository owner,
   or logins listed in the `REVIEWERS` repository variable, can review.
3. Approve the deployment in the GitHub `release` environment, which takes one tap in the
   GitHub app. The owner is the environment's required reviewer. `publish.yml` then records the
   approval in `releases/index.json`, keeps the approved `estimates.json` under
   `releases/YYYY-MM/`, builds the static site from `REPORTS/` and deploys it to Cloudflare
   Pages. Finally, the site URL is posted to the review issue and the issue is closed.

The same record can also be written by hand. To approve, fill in `reviews/YYYY-MM.md`,
replacing every `_fill_`, since the `review-check` workflow otherwise fails the PR, then
merge and run `publish.yml` for that month. To reject, run
`roundtrip release reject --month YYYY-MM --reason "..."`.

`releases/index.json` lists every approved and rejected run with its git SHA, manifest hash,
reviewer and date. As a result, the git history shows, month by month, what was looked at
and when the answer was no. The owner has one piece of one-time setup, which is to create
the `release` environment in the repository settings with the owner as its required
reviewer.

A decision taken between releases, such as a redesign or a change of rule, is recorded as an
ad hoc review. An ad hoc review is any `reviews/<date>-<name>.md` file with a title, a
one-paragraph summary and a `## Reviewer` section. The site renders every record under
`reviews/` and lists the ad hoc ones on the Releases page. The first of these is
`reviews/2026-10-29-synth-redesign.md`, which records the eleven synthetic-control redesign
decisions.

## Reproduce locally

```bash
uv sync                                  # Python 3.12, all deps, dev tools
uv run pytest                            # synthetic-data tests, < 1 min
uv run roundtrip discover                # which months TLC has that we do not
uv run roundtrip process-month -m 2024-12 --keep-raw   # ~1 GB download, a few minutes
uv run roundtrip validate -m 2024-12     # re-run checks on the cached raw file
uv run roundtrip build-panel -m 2024-12  # rebuild panel and sample from the cache
uv run roundtrip sync                    # pull derived outputs from R2 (needs .env)
uv run roundtrip run-causal              # analyses on every panel month on disk (~20 s)
uv run roundtrip report                  # REPORTS/congestion_pricing.md from the newest run
uv run roundtrip release prepare -m 2026-08   # review record from the template
uv run roundtrip build-site --out site   # static HTML from REPORTS/
```

Outputs are written under `data/derived/`, which git ignores, and setting
`ROUNDTRIP_DATA_DIR` keeps the DuckDB file and the parquet mirror out of a synced folder. For R2 access, copy
`.env.example` to `.env`, although the pipeline also runs without it.

Validation thresholds, zone lists, dates, the seed and the sample size are all set in
`src/roundtrip/config.py`, and each can be overridden with a `ROUNDTRIP_*` environment
variable, using `__` for nested fields, as in `ROUNDTRIP_VALIDATION__ROW_COUNT_TOLERANCE=0.2`.

## Layout

```
src/roundtrip/
  config.py      settings, zone definitions, thresholds
  db.py          DuckDB connection, SQL templates, trips/zones views
  ingest/        TLC probing and streaming download, manifest
  validate/      versioned schema, check runner, report
  features/      zone-hour panel and trip sample
  pipeline.py    per-month orchestration, run.json
  storage/r2.py  R2 mirror (boto3, S3 API)
  causal/        data.py (zone-day statistics, zone groups), synth.py, comparisons.py,
                 event_study.py, run.py (estimates bundle), figures.py
  report/        build.py (REPORTS/*.md), summary.py (tables), site.py (the public site),
                 charts.py (its two inline SVG charts)
  release.py     review gate: prepare / from-issue / check / approve / reject, releases/index.json
  cli.py         typer CLI
  models/ uplift/   phase 3
sql/
  views/         trips.sql, zones.sql
  checks/        timestamps, money, zones, bases
  panel/         zone_hour.sql, trip_sample.sql
  causal/        zone_day.sql
REPORTS/         candidate report, figures and the estimates bundle it was built from
pages/           hand-written site pages (method.md), reviewed like code
reviews/         TEMPLATE.md, one record per candidate month, and ad hoc reviews
                 (decisions taken between releases); all rendered on the site's Releases page
releases/        index.json (approved and rejected runs) and approved bundles
tests/           synthetic month generator, simulated causal panel; 87 tests
.github/workflows/
  ci.yml           ruff, mypy --strict, pytest on every PR
  backfill.yml     process a range of months, one job per month, with profiling
  monthly.yml      weekly: discover, process, push to R2, analyse, preview site, candidate PR
  analysis.yml     re-run the analyses and rebuild the report on demand
  review.yml       turn a submitted review issue form into the record; merge, publish or reject
  review-check.yml fail a candidate PR whose review record is unfilled
  publish.yml      release-environment approval, record it, deploy the site to Pages
.github/ISSUE_TEMPLATE/review.yml  the review form (works in a phone browser)
```

[METHODS.md](METHODS.md) describes how the code was produced and validated, including the
use of a coding agent.

## Owner decisions

- The data start in January 2023.
- The licence is MIT.
- The pickup-before-request check is hard, at 5%.
- The anticipation window, November 14, 2024 to January 4, 2025, is handled by a
  synthetic-control forecast tested on the same window a year earlier.
- The event study has three comparisons: the prior year, the synthetic control, and a June
  to November 2024 pre-window.
- The fare measure is the base passenger fare, which excludes the congestion fee (details
  in METHODS.md).
- The R2 bucket and repository secrets are in place. The bucket secret may be named
  `R2_BUCKET` or `R2_BUCKET_NAME`, and the workflows accept either.

These decisions remain open:

- Whether to drop airport trips. The default keeps them, and the setting is
  `ROUNDTRIP_EXCLUDE_AIRPORT_TRIPS`. The panel can only drop airport pickup zones, not
  airport-bound trips from other zones. Excluding the latter would need an extra set of
  panel columns and a re-backfill.
- Which benchmark estimates to compare against, for which the report has a placeholder.
- Whether the deferred pieces of section 6a of the brief, causal-forest heterogeneity on
  zone-hour cells and hour-of-day splits, are wanted next.
