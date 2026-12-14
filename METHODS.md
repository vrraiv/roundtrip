# Methods notes

## Use of a coding agent

The engineering scaffold of this repository was drafted with Claude Code from a written
brief by the owner. In phase 1, the scaffold covered the configuration, ingest, validation
suite, panel SQL, tests, workflows and this file. The owner supplies the economic
judgement, which covers the choice of identification strategy, the control groups, the
interpretation of estimates and the sign-off on every release. The agent does not make
those decisions, and wherever it would have had to, the place is marked `OWNER DECISION`
in the code and listed in the README.

Agent-written code is validated in five ways.

- Tests come first, and every transform is tested against synthetic data with known
  properties. The fixture in `tests/conftest.py` generates a month of trips shaped like the
  TLC files, with parameterized corruptions. The validation suite is tested to fail on each
  corruption and to pass on clean data. The panel is checked against an independent pandas
  recomputation, and the sample is checked for determinism and stratum caps.
- Strict typing and linting, with `mypy --strict` and `ruff`, run on every PR.
- Real-data runs are reviewed by a person. The backfill and monthly workflows print the
  validation report and profile to the job summary, and the owner reads them before
  anything is mirrored into a release.
- Facts are checked against primary sources, with the HVFHV schema taken from TLC's data
  dictionary of March 2025 and the CBD zone list from the MTA's published dataset
  (data.ny.gov `yfdc-w5jh`). Both sources are cited in the code.
- In phase 2, the causal estimators are tested on a simulated zone-day panel with a known
  treatment effect (`tests/test_causal.py`). The synthetic control, the fixed-effects event
  study and the three comparisons each recover a 15% fall in trips and a 10% rise in waits
  within tolerance. The fake-date placebos return zero, and the 2023 test window returns a
  gap near zero. This test caught one real bug before any real data was touched: the donor
  adjustment subtracted percentage changes, which is biased when the common trend is large,
  and it now divides ratios instead. The headline estimate is to be compared with published
  benchmarks that the owner supplies, and the report holds a placeholder for them.

## Study design decisions (owner)

### Anticipation window, November 14, 2024 to January 4, 2025

Congestion pricing was announced on November 14, 2024, revived at $9, and took effect on
January 5, 2025. Behaviour in between may already be influenced by the policy, so those weeks are
neither a clean "before" nor a clean "after". The owner's design, set on October 27, 2026,
builds a synthetic control for the CBD from zones outside it, fits it on the period before
the announcement, and forecasts CBD outcomes over the window. The gap between the actual
outcome and the forecast is the anticipation effect. The event study then treats the
window as its own period, rather than folding it into the pre-period.

The design is first tested on the same calendar window one year earlier, from November 14,
2023 to January 4, 2024, when no policy change occurred, so a good design forecasts that
window with no systematic gap.

The owner specified the rest of the design. The outcomes are daily trip counts, mean wait
time and mean base fare, and the units are daily zone totals. The donor pool is non-CBD
Manhattan plus the inner Brooklyn and Queens zones on the East River, with airports
excluded. The estimator is the standard synthetic control, with non-negative weights summing
to one, fitted from January 2023 to November 13, 2024, with placebo-in-space inference.

### Three comparisons for the main event study

The owner chose three comparisons on October 27, 2026, and all three are reported. The
first is the same weeks one year earlier, the second is the synthetic control above, and
the third is the clean pre-event window from June 2024 to November 13, 2024. The brief's
zone-based control groups, Manhattan north of 60th and inner Brooklyn and Queens, remain as
the control units inside the fixed-effects event study.

### Fare measure

The fare outcome uses TLC's `base_passenger_fare`, which excludes tolls, taxes, fees and the
CBD congestion fee, so surcharge pass-through does not enter it. The fee itself is reported
separately.

## Estimation choices (phase 2)

### Sufficient statistics

Every analysis starts from zone × day sums of trips, waits, fares, pay, tips and shared
requests. Outcomes are ratios of these sums, so group and weekly aggregates are exact and
consistent with each other.

### Synthetic control scaling

The CBD aggregate is far larger than any donor zone, so every daily series is divided by its
own fit-window mean before the weights are fitted, and the forecast is then rescaled to CBD
units. The weights are non-negative and sum to one, estimated by non-negative least squares
(NNLS) with a penalized sum-to-one row and fitted from the first day of data to November
13, 2024. Donors with more than 2% missing days are dropped.

Placebo-in-space inference refits every donor as if it were treated, and donors whose
pre-period fit is more than five times worse than the CBD's are excluded from the ranking.
The interval on the gap is the treated gap plus or minus 1.96 placebo-gap standard
deviations, and the p-value is the rank of the CBD's post/pre RMSPE ratio.

For trips, the counterfactual is the *step-adjusted seasonally anchored* design described
below (owner decision 13, October 29, 2026). It is fitted the same way and
read like the placebo-in-space inference refits, and its placebos refit every donor
under the same design. Waits and fares keep the simplex (decision 8).

### The 2023 test

The same design is fitted up to November 13, 2023 and evaluated from November 14, 2023 to
January 4, 2024, when nothing happened. Its gap is reported next to the real one, and it
bounds what the design can resolve.

### Out-of-sample test

In this test, requested in the review of the 2026-08 release, each counterfactual model is
trained on January 1 to November 13, 2023 only and, with its parameters frozen, forecasts
the untreated year that follows. The adopted design for each outcome is judged on this
forecast, which must be within 3% over the year and over its last quarter, and the results
for the other designs are reported. Trained only to November 2023, the trips design cannot
see the December 2023 break, so it fails this test for the reason the rolling-origin rule
below allows for. The rule, not this test, selects the design, and the report says so.

### Change-point test

The log share of the CBD in the donor pool over the pre-policy period, and each forecast
gap, is tested for a single mean shift against a constant, a line, and a step plus trend.
Model selection uses BIC, and the Quandt sup-F statistic is compared with every donor as a
placebo. Run on October 28, 2026, the test found a step in the week of December 18, 2023
and no trend, which is why no trend term enters the design.

### Candidate trips designs

Besides the simplex and ridge, the candidates for trips include an *anchored* design and a
*growth-rate* design. The anchored design adds the mean gap over the last 90 training days
to the simplex weights, which makes it a difference-in-differences on the synthetic
control. The growth-rate design fits simplex weights on week-over-week changes in log trips,
and its counterfactual is a weighted geometric index of the donors, pinned to the CBD's log
level over the last 90 days. A free intercept and synthetic difference-in-differences were
also tried and dropped, because the first reproduced the simplex and the second rested on
ten effective days of time weights.

Two *seasonally anchored* designs (owner decision, October 29, 2026) take the season out of
the anchor. One adds to the simplex weights a calendar-month profile of the training
residual over the last twelve training months, and a level over the last 90 days net of
that profile. The other, the *step-adjusted* design, first nets out a level shift inside
the training window when the change-point test finds a step there, so that a break is not
read as seasonality. The shift is measured on calendar months seen on both sides of the
break in different years, that is, the same-month difference, because within one year a
step and a seasonal profile are not separable. With no such month, the step is left alone.

### Rolling-origin validation

This is the selection rule for the trips design (owner decision, October 28, 2026). Every
candidate is trained from January 1, 2023 through the end of each quarter from June 2023 to
September 2024. It is then scored on untreated days 1 to 3, 4 to 6 and 7 to 12 months ahead,
cut at November 13, 2024. At every origin, every donor is refitted as treated for the
placebo share. A design passes only if its mean gap across origins is within 2 points at
every horizon, and RMSPE breaks ties.

An origin counts toward the rule only if the level break of December 18, 2023 is
identifiable in its training window, that is, if some calendar month is seen on both sides
of the break in different years, which holds from the March 2024 origin on. The reason
(owner decision 12, October 29, 2026) is that an origin that trains before the break is
asked to forecast a shift it cannot see. Under this rule the 7 to 12 month horizon rests on
one origin, and the table over every origin is reported beside the rule.

On October 29, 2026 (run 20261029T142313Z), the step-adjusted seasonally anchored design was
the only one within 2 points at every horizon, and it was adopted (decision 13). The
state-space fallback was not run. Waits and fares keep the simplex design.

### Comparisons

The prior-year and pre-window estimates divide the CBD's change by the donor pool's change,
which is a difference-in-differences in logs. Intervals are 7-day block bootstraps with 1000
replications and a fixed seed. The post window is the first 364 days after January 5,
2025, so that the prior-year design never compares two treated days.

### Event study

The event study uses a zone-week panel, with log trips and level outcomes, zone and week
fixed effects, and standard errors clustered by zone (pyfixest, CRV1). The static
specification has anticipation and post dummies, with the clean pre-period as the
reference. The dynamic specification has one dummy per relative week, binned at +/-30, with
the last full week before the announcement as the reference. The pre-trend test is a joint
Wald test on the clean leads.

There are two sets of placebos: three fake treatment dates in 2024, using only
pre-announcement data, and twenty draws of fake treated zones, each a random third of the
control group, with the true dates.

### Not yet done from the brief

Two parts of the brief are not done yet: causal-forest heterogeneity with econml, and
hour-of-day splits. Both need a zone-boundary distance covariate from the shapefile, and
they belong to a follow-up after the owner has read the first report.

## Data handling choices (phase 1)

- Raw TLC files are streamed, hashed and discarded. For each month, the manifest records the
  URL, size, SHA-256, ETag, row count, column types and null rates, so any derived output
  can be traced to exact bytes and reproduced by re-streaming from TLC.
- A month is skipped if its manifest entry matches the remote size and ETag. A mismatch is
  reported as a TLC revision and reprocessed only with `--force`, and the previous hash is
  kept in `revision_of`.
- The panel keeps every in-month trip in the counts, but it excludes implausible values,
  such as negative fares and waits above three hours, from the means they would corrupt.
  The share of such trips is a hard validation check, so silent degradation is not
  possible.
- Pickups outside the file's month are dropped from the panel, though not from validation,
  so that months do not overlap.
- Null-rate bands are built from months that passed validation. A null rate above the band
  is a hard failure, since it indicates that data is going missing. A rate below the band is
  a soft warning, because that is what a reporting improvement looks like. Lyft began
  filling `on_scene_datetime` in March 2025, taking its null rate from about 25% to under
  5%, and the backfill stopped on that month until this rule was introduced.
- Schema checks compare type families (integer, float, timestamp, string) rather than exact
  widths, because TLC has said it may standardize parquet types across years. Exact types
  are recorded in the manifest so that drift is visible.
- The trip sample is stratified by base × pickup borough × hour of day, with a fixed cap
  per stratum and a deterministic hash order, and it carries a sampling weight. Changing the
  seed changes the sample; nothing else does.
