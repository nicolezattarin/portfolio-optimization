<p align="center">
  <img src="assets/cover.png" alt="Cover: a balance scale with coloured spheres in front of an efficient frontier" width="100%" />
</p>

# Portfolio Optimization

Given a list of tickers, this project builds every possible portfolio of a fixed size, finds the weights that best balance return and volatility, and ranks the results. It uses daily prices from Yahoo Finance.

<p align="center">
  <img src="imgs/es_stocks.png" alt="Return against volatility for every portfolio, coloured by correlation" width="700" />
</p>

Each point is a portfolio. The x-axis is the volatility, the y-axis is the return, and the colour is the correlation between its assets.

## Getting started

```bash
git clone https://github.com/nicolezattarin/portfolio-optimization.git
cd portfolio-optimization
pip install numpy pandas scipy matplotlib seaborn yfinance
cd src
```

### 1. Download the prices

`DataSource` accepts any ticker available on Yahoo Finance:

```python
from data_source import DataSource

tickers = ['NVDA', 'TSLA', 'NIO', 'AAPL', 'AMZN', 'AMD', 'INTC', 'BAC']
data = DataSource(tickers, '2018-01-01', '2024-01-01')
data.get_data()
```

The [`tickers`](tickers) folder has ready-made lists of stocks, ETFs, bonds, funds, futures, indices and currencies:

```python
import pandas as pd

asset_classes = ['stocks', 'ETF']
lists = [pd.read_csv(f'../tickers/{name}.csv') for name in asset_classes]
tickers = pd.concat(lists)['ticker'].values
```

### 2. Compute the statistics

```python
data.get_stats()
data.stats        # mean return, volatility and Sharpe ratio of each asset
data.corr_matrix  # correlation between daily returns
```

> [!NOTE]
> `get_stats` reads the `Adj Close` column. Recent versions of yfinance only return it when `auto_adjust=False` is passed to `yf.download`.

### 3. Optimize

```python
from optimizers import get_portfolio_base

portfolios = get_portfolio_base(data.stats, data.corr_matrix, n_assets=5, min_weight=0.1)
```

The function works in two steps:

1. For every combination of `n_assets` assets, it finds the weights that maximize the mean return and minimize the volatility. Each asset gets at least `min_weight`.
2. It returns all portfolios in one table, sorted by return, volatility and correlation. Use `sort_by` to change the order.

<p align="center">
  <img src="imgs/portfolios.png" alt="Table of portfolios with assets, weights, correlation, mean return and volatility" width="900" />
</p>

The number of combinations grows quickly: 25 assets in groups of 5 already give 53,130 portfolios.

A complete example is in [`src/test.ipynb`](src/test.ipynb).

## License

Released under the [MIT License](LICENSE).
