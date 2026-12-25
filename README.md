Pairs Trading Explorer

An interactive browser tool that trades the spread between two related stocks, and shows how a backtest that looks great can fail on data it has not seen.

Live demo: https://aarushsatpati-cloud.github.io/quant-trading-projects/05-pairs-trading/ (switch on GitHub Pages, see below)

Educational project. Not financial advice. Nothing here has been tested on live markets.

Example report Output of the companion Python script on synthetic data (not real stocks).

The idea

Two companies in the same business, like HDFC Bank and ICICI Bank, often move together. Define the spread:

spread = log(price A) - beta * log(price B)

If the pair is really linked, the spread wanders around an average and keeps coming back to it (mean reversion). The strategy measures how stretched the spread is with a z-score, the number of standard deviations from its recent average:

z-score	Meaning	Trade
above +entry	A is expensive compared with B	short A, buy B
below -entry	A is cheap compared with B	buy A, short B
between -exit and +exit	gap is back to normal	close the trade

A trade is also closed if the z-score goes beyond 4, because the relationship may have broken.

What the page does
Sliders for lookback window, entry z, exit z, cost per trade and the train/test split. Everything recalculates as you move them.
Four charts: rebased prices, the spread, the z-score with trades marked, and cumulative profit. A dashed line shows where training ends and unseen test data begins.
Stat cards: return correlation, hedge ratio (beta), half-life of the spread, train and test Sharpe ratio, and test max drawdown.
Grid search: tries 56 combinations of lookback, entry and exit on the training period only, then plots each one's train Sharpe against its test Sharpe. The setting that looked best in training is shown as a red dot. One button applies it to the sliders so you can see it on the charts.
Your own data: upload CSVs for two stocks. Files are read in your browser and are never sent anywhere.
New random pair: generates a new synthetic pair so you can see how results vary from luck alone.
How it works
Beta comes from a linear regression of log A on log B, fitted on training data only.
The z-score uses a rolling mean and standard deviation over the lookback window.
A position decided at today's close only earns tomorrow's move, which avoids look-ahead bias.
Each trade pays a cost on both legs.
The Sharpe ratio is the average daily profit divided by its standard deviation, scaled by the square root of 252.
The half-life is how many days the spread takes to close half its gap to the mean. It is estimated by regressing daily spread changes on the previous day's spread.
Why this project

A backtest that looks great is not evidence of a good strategy. If you try 56 settings and keep the best one, you mostly keep the luckiest one. Holding back the last part of the data until the end, and plotting train against test, makes that visible.

Use it

Open locally: download the folder and double-click index.html. It needs no install and no internet.

Host it free with GitHub Pages: in your repo go to Settings → Pages → Deploy from a branch → main / root → Save. The link appears after about a minute.

Use real data:

Go to finance.yahoo.com and search a ticker such as HDFCBANK.NS.
Open Historical Data, choose 5 or more years, and download the CSV.
Do the same for the second stock (for example ICICIBANK.NS).
On the page, press Upload CSV for stock A and stock B. The files need a Date column and a Close or Adj Close column, and at least 300 days in common.
Results

On the synthetic pair, whose spread mean-reverts by construction (Python script):

	Sharpe ratio
Best setting, on the data it was chosen from	1.86
Same setting, on unseen data	0.12

Across all 56 settings the correlation between train and test Sharpe was about -0.11, so a setting's training result said almost nothing about its result afterwards.

Real-data results (HDFC Bank vs ICICI Bank): add yours here, including if it failed.

Limitations
Profits are in log-spread units per 1 unit of capital in stock A. Margin, taxes, slippage and borrowing costs are ignored, apart from a flat trading cost.
Retail investors in India cannot easily hold short cash positions overnight. Real versions of this idea use futures.
Beta is estimated once on the training period. It can drift over time, and a rolling estimate would be better.
The tool uses daily closing prices and has no intraday data.
One pair over one period proves very little. Try several pairs and several time periods.
The browser version has no statistical cointegration (ADF) test. The Python script has one if statsmodels is installed.
Ideas to extend
Re-estimate beta on a rolling window.
Scan many pairs, for example all Nifty Bank stocks, and rank them by ADF p-value. Then check how many of the "good" pairs survive on test data.
Walk-forward testing: train on year 1, test on year 2, then slide the window forward.
Size positions by volatility.
Files
index.html               the interactive tool (single file, no dependencies)
pairs_trading.py         Python version with the ADF test and a PNG report
pairs_report_example.png example chart used above
License

MIT.
