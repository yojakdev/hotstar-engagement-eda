# Hotstar Viewer Engagement: Exploratory Data Analysis

Original WsCube Tech coursework by Yojak Choubisa, using a fictional January–June 2024 course sample. This is an independent portfolio case study, not an official Hotstar analysis or an affiliation with Hotstar.

**Question:** After cleaning messy session logs, what patterns in viewing completion are worth investigating?

## What the course sample showed

- **800 → 725 session rows.** The notebook removes 35 exact duplicates, 15 near-duplicates under its course rule, and 25 sessions over the notebook’s five-hour cutoff.
- **Laptop: 65.7%; tablet: 54.2%.** These are averages of session-level completion percentages, not shares of viewers who finished. The 11.5 percentage-point gap is a lead for investigating playback and content mix, not evidence that tablets caused lower completion.
- **Blank ratings were not fabricated.** The notebook leaves them missing, labels unknown device/subtitle values, and flags estimated watch times and ages.

## Methods and limitations

The notebook covers missing values, duplicates, outliers, timestamps, derived features, descriptive plots, group comparisons, weekly trends and a short product brief. The original analysis and commentary are preserved. Treat presumed causes of logging anomalies as hypotheses, the duration cutoff as an assumption, and the reported duration-imputation comparison as in-sample. Session-level tests may overstate certainty if viewers appear repeatedly; group differences are exploratory. None of these figures describe Hotstar's broader audience.

## Run locally

The included [CSV](hotstar_viewer_engagement.csv) is the original fictional coursework dataset (800 session rows). It contains no real Hotstar viewer records. The file was renamed for the notebook; its contents are unchanged. The notebook's saved outputs remain cleared. A fresh run reproduced the row counts and device averages above.

```bash
python -m pip install -r requirements.txt jupyterlab
jupyter lab hotstar_engagement_eda.ipynb
```

Run all cells from top to bottom. Keep any other datasets or local exports out of version control.
