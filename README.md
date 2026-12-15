# Do Political Events Predict Sector Volatility?

ELEC/COMP 576 final project, Fall 2026, Rice University.

Testing whether structured political-event features from GDELT improve
next-day volatility classification for the XLE, XLF and XLK sector ETFs,
beyond what recent price returns already provide.

## Contents

- `Elec576_Project_Final.ipynb` : full pipeline: data preparation, the
  LSTM, GRU and Transformer models, the multi-seed evaluation, the
  dropout sweep and the permutation-importance analysis. All outputs are
  saved, so every number in the report can be traced to a cell.
- `data1.csv` : GDELT extract, 71,954 daily records across 20 CAMEO root
  categories, U.S.-coded actors, Feb 2015 to Dec 2024.
- `etf_prices.csv` : daily adjusted closing prices for XLE, XLF, XLK and
  SPY over the same period, 2,484 trading days.

## Running it

Open the notebook in Google Colab and run the cells in order from the
top. The data-loading cells read from a mounted Google Drive path; point
them at wherever you have placed `data1.csv` and `etf_prices.csv`.
