# 6BUIS017W Coursework 1: S&P 500 Stock Segmentation Using Weekly Beta and Adapted RFM

Business intelligence analysis of S&P 500 shares, 1 January 2021 to 1 January 2025 (end date exclusive), benchmark `^GSPC`.

## How to run
1. Open `CW1_SP500_RFM_Clustering.ipynb` in Google Colab.
2. Upload the `data/` folder from this repository to reproduce the exact results (`USE_CACHE = True`). Delete it, or set `USE_CACHE = False`, to download fresh data.
3. Runtime → Run all. Outputs are written to `outputs/` and figures to `figures/`.

## Contents
| Path | Description |
|---|---|
| `data/sp500_constituents.csv` | Wikipedia constituent list with retrieval timestamp |
| `data/prices_daily_long.csv.gz` | Daily Open, High, Low, Close, Adj Close, Volume, Dividends, Stock Splits snapshot (yfinance) |
| `data/provenance.json` | Sources, retrieval and download times, study window, yfinance version |
| `outputs/exclusion_log.csv` | Validation and RFM inclusion/exclusion log |
| `outputs/feature_table.csv` | One row per included share: mean weekly return, beta, R, F, M |
| `outputs/feature_table_with_clusters.csv` | Common share set with Ward and K-means assignments (both matrices) and the R+F sensitivity solution |
| `outputs/high_volume_events.csv.gz` | Every high-volume event day with its threshold |
| `outputs/sp500_bi_mart.sqlite` | Star-schema data mart with provenance (`dim_calculation_run`) |
| `outputs/package_versions.json` | Package versions used |
| `figures/` | Dendrograms, elbow and silhouette plots, cluster plots, correlation and sector heatmaps |

## Key settings
Observation date = final common completed trading date. Weekly returns use Friday-ending (`W-FRI`) Adj Close. High-volume day = volume > 2 × mean of the preceding 20 sessions (current day excluded). F and M use the latest 60 sessions. Ward and K-means are fitted on standardised features for k = 2 to 8; K-means uses `random_state=42` and `n_init=50`.
