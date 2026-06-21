# Project: Ukrainian Air Raid Alerts — Time Series Analysis

## Goal
Mini Python project (Jupyter notebook) analyzing patterns in Ukrainian air-raid alerts. Submitted as a GitHub repo. Each section is committed separately. Interpretations of results are NOT written in the code phase — they belong to a separate later step.

## Data sources
- `data/official_data_en.csv` — alert log from https://github.com/Vadimkin/ukrainian-air-raid-sirens-dataset (raw URL: https://raw.githubusercontent.com/Vadimkin/ukrainian-air-raid-sirens-dataset/main/datasets/official_data_en.csv). Columns: `oblast, raion, hromada, level, started_at, finished_at, source`. Timestamps in UTC.
- `data/missile_attacks_daily.csv` — piterfm Kaggle dataset, mass missile/drone attacks since Oct 2022. Used only for Section C.

## Notebook structure (sections) — PROJECT COMPLETE
- **Section 0** — Data loading & cleaning. ✅ DONE
- **Section A** — Seasonality heatmaps (hour × day-of-week per oblast). ✅ DONE
- **Section B** — Long-term trends (monthly count, duration, concurrency, mass-alert share). ✅ DONE
- **Section C** — Precursor patterns before mass attacks (uses piterfm dataset as ground truth). ✅ DONE
- **Section C.5** — Minimal precursor classifier (logistic regression + random forest). ✅ DONE
- **Interpretations** — Markdown interpretation cells added to all sections. ✅ DONE
- **Section D** — Forecast alert-hours per oblast for next N days. 🚫 SKIPPED — replaced by Section C.5 minimal precursor classifier (time constraint; the forecasting question is deferred).

## Key decisions and rationale
- Filter to `level == 'oblast'` only; hromada/raion are localized and double-count.
- Convert UTC → Europe/Kyiv timezone; civilians plan around local time.
- Keep alerts >24h (real prolonged threats), flag as `is_long`.
- Section B uses time-weighted concurrency (sweep-line) for "mean simultaneous oblasts."
- Mass-alert threshold for Section B: ≥10 concurrent oblasts.
- For Section C, "mass attack" is defined by external ground-truth (piterfm), NOT by alert volume — avoids circular logic. Threshold: **180-day rolling 75th percentile** (min_periods=30) of daily total weapons launched, flagging day D when `launches[D] > rolling_Q75[D]`. Rationale: absolute weapon counts grew substantially over the war, so an era-relative threshold is fairer than a single fixed cutoff. Yields ~382 mass-attack dates across Oct 2022 – Nov 2025 (2022: 12, 2023: 111, 2024: 136, 2025: 123).
- Coverage filter: drop months with <500 alerts (Vadimkin's pipeline degrades after mid-2025).
- **Section C.5 random seed**: `CLF_SEED = 42` for train/test split, StratifiedKFold, LogisticRegression, and RandomForestClassifier.

## Known data quirks
- Max sweep-line concurrent oblasts = 50, but Ukraine has 25 oblasts → the dataset has overlapping alerts for the same oblast. For Section B trends this is acceptable (bias is constant). For Section C precursor detection, dedupe per oblast first.
- Luhanska oblast has only 2 alerts — mostly occupied, alert system non-functional. Expected; do not treat as anomaly.
- Dataset updates degraded after mid-2025; coverage filter handles this.

## Coding conventions
- Use `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`. Already in `requirements.txt`.
- Plots: `figsize=(14, ...)`, color-blind-safe palettes, clear titles and axis labels.
- One notebook, section-by-section. Commit per section.
- No interpretation in the notebook during the code phase — only code and minimal markdown headers.

## Verification criteria (how to know a section is done)
1. Notebook runs end-to-end via `jupyter nbconvert --to notebook --execute notebook.ipynb --output _executed.ipynb` with no errors.
2. All plots render (open the executed notebook and visually inspect embedded images).
3. No flat-line tails at the end of time-series plots (coverage filter applied).
4. Axis labels, titles, legends are present and readable.
5. No deprecation/timezone warnings in execution output.
6. `git status` clean before stopping; commit message describes what was done.

## Self-improvement protocol
After completing any task, append to `## Lessons learned` below anything that would help a future session:
- Pitfalls hit and how they were resolved
- Column names or data quirks discovered
- Slow operations and faster alternatives
- Style fixes that improved plot readability

## Lessons learned
- **`nbconvert` not pre-installed**: `jupyter nbconvert` is not bundled with `ipykernel`; must `pip install nbconvert nbclient nbformat` before executing notebooks programmatically.
- **Timezone warning on `.to_period('M')`**: calling `series.dt.to_period('M')` on a tz-aware DatetimeSeries emits a UserWarning. Fix: strip tz first with `.dt.tz_localize(None).dt.to_period('M')`. Cell 3 had a redundant (unfixed) assignment; removing it silences the warning.
- **Coverage filter placement**: insert the filter cell *after* the initial `monthly` aggregation, not before — the initial aggregation is used to identify which months to drop. Recompute `monthly` inside the filter cell using filtered `alerts`.
- **`\n` inside cell source strings**: when building notebook cell source as Python string lists, do not embed literal `\n` inside f-strings — it causes a `SyntaxError` at nbconvert execution time. Use separate `print()` calls for blank lines.
- **2025-09 / 2025-10 low counts**: these months have ~1400 alerts vs ~3500 in summer 2025 — above the 500-alert threshold but showing a real downtrend at the series end. This is likely partial pipeline degradation but passes the coverage filter; accepted as-is.
- **Sweep-line max = 50 with 25 oblasts**: expected — the dataset has overlapping (duplicate) alerts per oblast. The time-weighted monthly mean (7–10 oblasts) is far more interpretable and well below 25; the raw max is not plotted.
- **seaborn 0.13 `palette` deprecation**: `sns.violinplot(palette=...)` without `hue=` emits a FutureWarning in seaborn 0.13+. Fix: pass `hue='label'` (same column as `x`) and `legend=False`.
- **`set_xticklabels()` UserWarning**: calling `ax.set_xticklabels(...)` without first calling `ax.set_xticks(...)` emits a UserWarning in matplotlib. Fix: always call `ax.set_xticks([0, 1])` before `set_xticklabels()`.
- **piterfm rows are per-weapon-type, not per-day**: the CSV has 3–4 rows per calendar date (one per weapon model). Aggregate with `.groupby('date')['launched'].sum()` before computing thresholds.
- **Volume proxy is very broad**: raw (non-deduplicated) concurrent ≥15 flags ~81 % of all days in the window as "mass alert" days. Jaccard with piterfm Q75 definition = 0.18. The two definitions measure different things; the proxy captures 79 % of piterfm attacks but with very low precision.
- **Precursor features computed via clip-and-sweep**: `clip(lower=start_t, upper=end_t)` on tz-aware DatetimeSeries works correctly in pandas 3.0. Duration calculations after clipping are accurate.
- **Rolling-threshold migration pitfall — NaN at window start**: when the piterfm data starts only a few days before the analysis window (Sep 28 vs Oct 1), the rolling Q75 is `NaN` for the first ~26 days of the window (until min_periods=30 is satisfied). `value > NaN` evaluates to False, so those days are simply not flagged — correct behavior, not a bug. The printed threshold at `start` will show `nan`; that is expected and informative.
- **Fill date gaps before rolling**: piterfm has no rows on days with no recorded attacks. Reindex to a complete daily DatetimeIndex and fill missing `total_launched` with 0 before computing the rolling window, so the 180-day count is truly calendar-based rather than skipping quiet days.
- **Rolling Q75 drifts upward visibly over time**: with the 180-day window the threshold rises from ~28 (mid-2023) to ~189 (end-2025), reflecting the real escalation in attack scale. A flat or non-drifting threshold is a sign the reindex/fill step is missing.
- **Sanity check improves substantially**: rolling-threshold definition yields Jaccard = 0.37 vs 0.19 with the fixed Q75, and proxy recall rises from 80 % to 93 %. Better alignment expected since both definitions now adapt to attack-scale growth.
- **`to_markdown()` needs `tabulate`**: `DataFrame.to_markdown()` requires the `tabulate` package, which is not installed by default. Add `%pip install -q tabulate` alongside other C.5 imports.
- **C.5 AUC range 0.58–0.63**: classifiers trained on pre-attack vs baseline alert features show modest but consistent predictive signal across all three window lengths. CV AUC closely tracks test AUC (no overfitting). `total_alert_hours` is the dominant feature in both LogReg and RF. AUC well below 1.0 confirms no data leakage.
- **Pipeline required for leakage-free CV**: when using `cross_val_score` with a scaler, wrap model in `Pipeline([('sc', StandardScaler()), ('model', ...)])` so the scaler is refit on each training fold only — fitting scaler on full X before CV introduces data leakage.
- **Notebook patch via Python script**: when inserting many cells into an existing notebook, write a standalone `_patch_notebook.py` script and run it with `python _patch_notebook.py`; embedding large multi-line strings via `python -c` in bash causes shell quoting failures.
- **requirements.txt placement**: `!pip install -q -r requirements.txt` at the very top of the notebook (as a setup cell) supersedes individual `%pip install` cells scattered through the notebook; keep all deps in one place.
- **nbformat MissingIDFieldWarning**: manually constructed cells (e.g. injected via JSON) lack the `id` field required by nbformat 5.1+. Non-fatal today but will become an error in a future nbformat release; add `"id": "<8-char-hex>"` to each cell dict to silence it proactively.