# Time Series Analysis of Air Raid Alerts in Ukraine

Mini Python project (Jupyter notebook) analyzing patterns in Ukrainian air-raid alerts across the full-scale war. Each section frames findings around a concrete civilian or institutional action.

**[View the results report ->](https://andrii-kondratok.github.io/ukrainian-air-raid-analysis/)**

## Key findings

- **Seasonality (Section A).** Alerts cluster heavily at night (22:00–05:00, peaking Wed/Thu early mornings) in most of Ukraine, but Donetska oblast shows the opposite pattern — daytime concentration (10:00–18:00), reflecting frontline artillery rather than strategic strikes.
- **Long-term trends (Section B).** A clear regime change in mid-2024: mean alert duration roughly doubled (60 → 130 min), total alert-hours roughly tripled (~2500h → ~7000h per month), and the share of every month spent with ≥10 oblasts simultaneously alerted quadrupled (~10% → ~40%). Frequency rose only modestly — per-attack intensity rose massively.
- **Precursor patterns (Section C).** Mass attacks (defined via an external missile-launch dataset, not alert volume) are preceded by ~30% more cumulative alert-hours in the prior 24–72h, with no difference in alert count, geographic spread, or border-region concentration. Statistically very strong (p ≈ 4×10⁻⁶). Consistent with russia's documented use of probing drone waves to exhaust air defences before main strikes.
- **Predictive baseline (Section C.5).** Logistic regression and random forest classifiers on these features reach AUC ≈ 0.63 — a real but weak signal. Too noisy as a standalone alert, useful as one input in a multi-source operational dashboard.

## Methodology choices worth flagging

- **Strict step separation:** discuss → find data → code → interpret. Interpretations are NOT written alongside code; they appear at the end of each section after analysis is finalised.
- **Mass attacks come from external ground truth** (piterfm Kaggle dataset of confirmed missile/drone strikes), not from alert volume — avoids circular logic of "detecting" mass attacks with the same signal we predict them from.
- **Rolling 75th-percentile threshold** (180-day window) for mass-attack flagging, rather than a fixed weapon-count threshold. The absolute scale of attacks grew ~10× over the war; era-relative thresholding gives balanced sampling across years.
- **Coverage cutoff at end of November 2025.** In December 2025, Ukraine switched air-raid alerts from oblast-level to raion-level by default ([source](https://texty.org.ua/fragments/116501/v-ukrayini-zaprovadzhuyetsya-novyj-pidxid-do-oholoshennya-povitryanyx-tryvoh-svyrydenko/)). Post-cutoff data is not directly comparable, so the analysis is constrained to the oblast-era.
- **Forecasting (originally Section D) was replaced** under time constraint by a minimal precursor classifier on Section C features, which directly answers the more interesting question: *how predictable are mass attacks from public alert data?*

## Notebook structure

- Section 0 — Data loading, timezone normalization, cleaning
- Section A — Seasonality (hour × day-of-week heatmaps per oblast)
- Section B — Long-term trends (monthly counts, durations, concurrency)
- Section C — Precursor analysis vs. external ground truth
- Section C.5 — Logistic regression + random forest classifier

## Data sources

- **`data/official_data_en.csv`** — air-raid alert log, [Vadimkin/ukrainian-air-raid-sirens-dataset](https://github.com/Vadimkin/ukrainian-air-raid-sirens-dataset). Official Telegram-channel-based, oblast-level, UTC timestamps, from 15 March 2022.
- **`data/missile_attacks_daily.csv`** — confirmed mass missile/drone strikes, [piterfm/massive-missile-attacks-on-ukraine](https://www.kaggle.com/datasets/piterfm/massive-missile-attacks-on-ukraine). Used for Section C ground truth.

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

The first cell installs all dependencies. Run cells top to bottom.

## Limitations

- Alert data is volunteer-aggregated from a Telegram channel, not an official government feed. Some alerts may be missing or have estimated end times.
- Analysis covers the oblast-alert era (Mar 2022 – Nov 2025). Findings do not directly extend to the post-December 2025 raion-level alert regime.
- The predictive classifier (AUC ≈ 0.63) is a baseline, not a deployment-ready predictor. Its value is methodological — quantifying that a real but weak precursor signal exists in public alert data.
