## RL Market Order — Reproducing LOB RL Methodology

This repository implements a four-stage pipeline to reproduce the methodology described in the accompanying paper on Reinforcement learning in a dynamic limit order market by Kwan et al. (`paper.pdf`). 
The paper works on data from Australian Securities Exchange, we have attempted to do the same for the US equities market particularly on Apple and Google stock data.
It processes raw order book event data into limit order book (LOB) snapshots, constructs RL transitions, performs value iteration, and produces paper-style results and plots.

### Pipeline Overview
- 1) Multiday data build: load and filter raw daily message files into a unified parquet
- 2) LOB snapshots: reconstruct the book and snapshot at fixed intervals
- 3) RL modeling: build state transitions and run value iteration (constrained/unconstrained)
- 4) Results: run regressions and generate figures/tables

### Repository Structure
- `create_multiday_data.py` — CLI to build multi-day parquet from raw CSVs
- `create_lob_snapshots.py` — CLI to reconstruct the LOB and snapshot
- `model.py` — CLI to construct transitions and run value iteration
- `results.py` — CLI to generate results; saves tables and figures
- `run_all.py` — Orchestrates the full pipeline end-to-end
- `paper.pdf` — Reference methodology

### Quick Start
1. Install dependencies:
```
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

2. Run the pipeline (example):
```
python run_all.py \
  --raw-glob "/path/to/xnas-itch-*.mbo.csv" \
  --instrument-id 7152 \
  --snapshot-interval-ms 100 \
  --workdir "."
```

This will produce:
- `data/processed/instrument_<ID>_multi_day_data.parquet`
- `data/lob/instrument_<ID>_lob_snapshots.parquet`
- `outputs/qvalues/out_<tag>_{qvalues_unconstrained, qvalues_constrained}.parquet`
- Tables in `outputs/tables/` and figures in `outputs/figures/`

### Individual CLIs

Multiday build:
```
python create_multiday_data.py \
  --glob "/path/to/xnas-itch-*.mbo.csv" \
  --instrument-id 7152 \
  --out "data/processed/instrument_7152_multi_day_data.parquet"
```

LOB snapshots:
```
python create_lob_snapshots.py \
  --input "data/processed/instrument_7152_multi_day_data.parquet" \
  --snapshot-interval-ms 100 \
  --out "data/lob/instrument_7152_lob_snapshots.parquet"
```

RL model:
```
python model.py \
  --snapshots "data/lob/instrument_7152_lob_snapshots.parquet" \
  --dt-in-rows 1 \
  --save-prefix "out_monthly" \
  --outdir "outputs/qvalues"
```

Results:
```
python results.py \
  --prefix "outputs/qvalues/out_monthly" \
  --outdir "outputs"
```

### Notes
- Ensure raw CSVs contain the required columns referenced in the scripts.
- All scripts create parent directories as needed.
- Figures are saved (no interactive popups) to keep batch runs reproducible.

### License
MIT — see `LICENSE`.


