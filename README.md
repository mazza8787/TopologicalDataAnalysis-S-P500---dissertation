# S&P 500 Topological Data Analysis

Testing whether Topological Data Analysis can give an early warning of stock market crashes, using the full S&P 500 price history. The method uses Takens embeddings, persistent homology, and distances between persistence diagrams (landscape and Betti curve), evaluated on the dot-com crash, the 2008 financial crisis and the 2020 COVID crash.

Part of my final-year dissertation, which won the **Outstanding Dissertation Prize** (Nottingham Trent University, 2026). The same pipeline is applied to two other domains: [earthquakes](https://github.com/mazza8787/TopologicalDataAnalysis---EarthquakeDetection---Dissertation) and [El Niño events](https://github.com/mazza8787/TopologicalDataAnalysis---ElNino---Dissertation).

## Key findings

- **Reactive, not predictive:** for markets, the topological signal peaks *during* crashes rather than before them. Before COVID there was no build-up at all: zero signals above threshold in the 60 days before onset. It's a crash detector, not an early warning.
- **Tracks crash speed, not size:** the signal was strongest for the fastest crash (COVID 2020), then 2008, then the dot-com crash, regardless of how far prices fell.
- **What drives it:** connected components (H0) slightly dominate loops (H1), about 1.37 to 1, which fits sudden fragmentation rather than a gradual build-up.
- **Caveat:** there are only three crashes in the sample, so these results are descriptive. No statistical significance is claimed.

That contrast is the interesting part of the wider project: the same method showed genuine lead time before some earthquakes and El Niño events, but not before market crashes.

## Overview

Instead of treating the S&P 500 close price as a plain 1D series, the notebook reconstructs its dynamics as a point cloud in higher-dimensional space (Takens' embedding theorem), then tracks how the shape of that cloud changes over time with persistent homology. Sudden changes in shape are compared against known crash windows and against a simple first-derivative baseline.

## What's in the notebook

1. **Data loading:** full-history S&P 500 (`^GSPC`) daily closes via `yfinance`.
2. **Resampling:** forward-filled daily series from 1980 onward.
3. **Time-delay check:** validates `tau=2` with the Fraser & Swinney (1986) mutual-information criterion.
4. **Takens embedding:** a 3D point cloud (`dimension=3`, `time_delay=2`) with `giotto-tda`.
5. **Sliding windows:** overlapping windows (`size=31`, `stride=4`).
6. **Baseline:** a first-derivative-of-price signal for comparison.
7. **Persistence diagrams:** H0 and H1 Vietoris–Rips persistent homology per window.
8. **Homological derivative:** successive distances between diagrams, using landscape and Betti-curve metrics.
9. **Crash analysis:** the dot-com crash, 2008, and COVID-19 as an external-shock case study.
10. **Precision/recall evaluation:** a threshold sweep against labelled crash windows.
11. **Log-returns comparison:** whether stationary log-returns give a cleaner signal than raw prices.
12. **H0/H1 decomposition:** which topological feature drives the crash signal.

Landscape distance proved more informative and robust to noise than Betti-curve distance, so it's used for the main analysis.

## Requirements

- Python 3.9+
- `giotto-tda`, `yfinance`, `numpy`, `pandas`, `scipy`, `seaborn`, `matplotlib`, `scikit-learn`, `joblib`

```bash
pip install -r requirements.txt
```

## Running it

```bash
jupyter notebook tda-practices-p500.ipynb
```

The notebook downloads live data with `yfinance` each run, so the most recent results will shift slightly over time. It was built on Kaggle, so remove the `!pip install` cell before running locally.

## Repo structure

```
.
├── tda-practices-p500.ipynb   # main analysis notebook
├── images/                    # saved plots
├── requirements.txt
└── README.md
```

## License

MIT
