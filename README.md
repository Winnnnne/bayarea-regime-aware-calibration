# A Regime-Resolved and Cost-Aware Calibration Methodology for Freeway Speed Forecasts at Congestion Onsets in the San Francisco Bay Area

Code, results and figures for the paper submitted to **TAIMMA 2027** (Springer CCIS).

**Authors:** Vu Nguyen, Tuan Anh Tran, Thu Le (PKTmode LAB, FPT University HCM City)

## What the paper does

On 15-minute Caltrans PeMS speeds from 100 stations on US-101, I-280 and I-880 (2023–2024) and one global LightGBM forecaster, the paper

1. audits 90% prediction intervals within traffic regimes, including congestion onsets, with station-level bootstrap intervals;
2. compares eight calibration designs on the same forecasts: marginal split conformal, Mondrian-4, CQR, ACI, a conformal PID tracker, conditional-guarantee calibration on overlapping groups, and the proposed transition-aware Mondrian (TAM) and TAM-CQR;
3. turns interval coverage into alert cost over cost ratios of a missed onset to a false alarm, and codes the onsets that remain uncovered.

It builds on the first evaluation of the same data in
[Winnnnne/bayarea-regime-aware-speed-forecasting](https://github.com/Winnnnne/bayarea-regime-aware-speed-forecasting), which also holds the GRU, Chronos-Bolt, ablation and spatial-transfer results that the paper quotes.

## Repository layout

```
code/            scripts s0-s4, build_tables.py, pipBA.py and figure helpers (figlib9.py)
results/         CSV outputs used in the paper
figs/            the three figures of the paper (PDF and PNG)
data/raw/        bayarea_weather_hourly.csv (NOAA GHCNh, SJC, SFO, OAK), d04_vds_meta.csv (PeMS station configuration, Dec 2026)
data/processed/  station_site.csv (station -> nearest airport); place pems_d4.parquet here (see Data)
```

## Data

| Data | Source | In this repository |
|---|---|---|
| 15-minute PeMS speeds, flow and occupancy, 100 stations, 2023–2024 | Caltrans PeMS, District 4, https://pems.dot.ca.gov | `pems_d4.parquet` (54 MB), attached to [release v1.0](https://github.com/Winnnnne/bayarea-regime-aware-calibration/releases/tag/v1.0); place it in `data/processed/` |
| Hourly temperature and precipitation | NOAA NCEI GHCNh, doi:10.25921/jp3d-3v19 | `data/raw/bayarea_weather_hourly.csv` |
| Station configuration | PeMS VDS configuration file | `data/raw/d04_vds_meta.csv` |

The stations are the mainline stations with the lowest identifiers (400000–400372) on the three freeways.

## How to reproduce

Python 3.11 and `pip install -r requirements.txt`. Run from the repository root:

```bash
mkdir -p data/processed out
curl -L -o data/processed/pems_d4.parquet \
  https://github.com/Winnnnne/bayarea-regime-aware-calibration/releases/download/v1.0/pems_d4.parquet
python code/s0_rq1.py . out          # office-day and rain effects -> s0_rq1_rerun.csv
python code/s1_models.py . out       # LightGBM point and quantile forecasts -> s1_preds.npz (about 12 min on 2 CPUs)
python code/s2_intervals.py out      # eight designs minus GCC, bootstrap, alert cost, missed-onset coding -> s2_*
python code/s3_gcc.py out > out/s3.log   # conditional-guarantee calibration (compressed LP) -> s3_gcc.csv (about 25 min)
python code/s4_figs.py out figs && python code/pipBA.py figs
python code/build_tables.py out <paper_dir>   # numbers.tex and tab_*.tex used by the manuscript
```

`crossref_doi.py` and `crossref_lookup.py` only check reference metadata against Crossref.

## License

MIT (see `LICENSE`).
