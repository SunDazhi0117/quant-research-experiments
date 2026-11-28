# Research Experiment 001 · Covariance Shrinkage

Does Ledoit–Wolf shrinkage improve out-of-sample covariance estimates and lower the realised risk of a minimum-variance portfolio?

## Method

The [notebook](research_experiment_001.ipynb) downloads 2024 adjusted closing prices for SPY, TLT and GLD with Yahoo Finance via `yfinance`. It compares sample covariance and Ledoit–Wolf shrinkage across 172 rolling windows. Each window uses 20 daily returns to estimate the covariance matrices and construct fully invested, long-only minimum-variance portfolios. The following 60 daily returns provide a benchmark covariance matrix for the Frobenius error and the returns used to measure realised portfolio volatility.

## Results

| Metric | Sample covariance | Ledoit–Wolf |
| --- | ---: | ---: |
| Mean out-of-sample Frobenius error | 0.000100 | 0.000079 |
| Mean realised annualised portfolio volatility | 10.56% | 9.65% |

Ledoit–Wolf had lower covariance error in 141 of 172 windows (82.0%) and lower portfolio volatility in 128 (74.4%). Both metrics improved in 116 windows. In 12 windows, shrinkage led to lower realised portfolio volatility despite a higher covariance error.

The experiment covers three ETFs in one calendar year. Adjacent evaluation windows share 59 of 60 returns, and the benchmark covariance is itself estimated from a finite sample.

## Run locally

Tested with Python 3.14.6. An internet connection is required to download the historical prices.

From the repository directory, run these commands on macOS or Linux.

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Open `research_experiment_001.ipynb` in VS Code with the Python and Jupyter extensions, select the `.venv` interpreter as the notebook kernel, and choose **Run All**.
