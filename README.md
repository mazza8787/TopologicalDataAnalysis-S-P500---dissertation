# S&P 500 Topological Data Analysis (TDA)

Detecting stock market crashes and regime shifts in the S&P 500 using Topological Data Analysis — specifically Takens embeddings, persistent homology, and persistence-diagram distance metrics (landscape and Betti curve) as early-warning signals for the Dot-com crash, the 2008 financial crisis, and the 2020 COVID crash.

## Overview

The core idea: instead of treating the S&P 500 close price as a plain 1D time series, we reconstruct its underlying dynamics as a point cloud in higher-dimensional space (Takens' embedding theorem), then track how the *shape* of that point cloud changes over time using persistent homology. Sudden topological changes (measured via landscape or Betti curve distances between consecutive persistence diagrams) are compared against known historical crash windows to see whether TDA provides an earlier or cleaner signal than a naive first-derivative baseline.

## What's in the notebook

1. **Data loading** — pulls full-history S&P 500 (`^GSPC`) daily close prices via `yfinance`.
2. **Resampling** — forward-filled daily resampling from 1980 onward.
3. **Tau selection (mutual information)** — validates the embedding time-delay (`tau=2`) using the Fraser & Swinney (1986) mutual-information criterion.
4. **Takens embedding** — reconstructs the price series as a 3D point cloud (`dimension=3`, `time_delay=2`) using `giotto-tda`'s `SingleTakensEmbedding`.
5. **Sliding windows** — slices the embedded point cloud into overlapping windows (`size=31`, `stride=4`) for local topological analysis.
6. **Baseline** — a simple first-derivative-of-price metric as a non-topological comparison point.
7. **Persistence diagrams** — computes H0/H1 persistent homology (Vietoris-Rips) per window.
8. **Homological derivative** — a custom class computing successive distances between persistence diagrams using both landscape and Betti-curve metrics.
9. **Crash analysis** — applies the landscape-distance signal to the Dot-com crash and 2008 financial crisis windows, and separately to the COVID-19 2020 crash (an exogenous-shock case study).
10. **Precision/recall evaluation** — formal threshold-sweep evaluation (precision, recall, F1) of the topological crash signal against labeled crash windows.
11. **Log-returns comparison** — tests whether stationary log-returns give a cleaner signal than raw prices under an identical pipeline.
12. **H0 vs H1 decomposition** — separates the landscape distance into H0 (connected components) and H1 (loops) contributions to see which drives the crash signal.

## Requirements

- Python 3.9+
- Key libraries: `giotto-tda`, `yfinance`, `numpy`, `pandas`, `scipy`, `seaborn`, `matplotlib`, `scikit-learn`, `joblib`

Install with:

```bash
pip install -r requirements.txt
```

> **Note:** the notebook installs `giotto-tda` in-place with `!pip install -U giotto-tda` (a Kaggle convention). Once you have a `requirements.txt`, you can remove that line and rely on your environment instead.

## Running it

```bash
jupyter notebook tda-practices-p500.ipynb
```

The notebook downloads live data via `yfinance` on each run, so results (particularly for the most recent dates) will drift over time — this is expected.

## Repo structure

```
.
├── tda-practices-p500.ipynb   # main analysis notebook
├── images/                    # saved plots (generated on run)
├── requirements.txt
└── README.md
```

## Notes

- Originally developed on Kaggle (hence the `sys.path.append("/kaggle/input/plotting-tda")` reference and the `!pip install` cell) — some cells are Kaggle-specific and are marked accordingly or commented out with "OLD CODE" markers now that the notebook is self-contained with inline plotting.
- Landscape distance was found to be a more informative and noise-robust metric than Betti curve distance and is used for the main crash-analysis sections.

## License

Add a license of your choice (MIT is a common permissive default for portfolio/analysis projects like this).
