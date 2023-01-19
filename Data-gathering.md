# pandas-datareader

[Pandas-datareader](https://pandas-datareader.readthedocs.io/en/latest/) is used for data gathering. It contains several data readers, for example for Yahoo Finance, for MOEX and NASDAQ. Scripts and historical data for S&P 500 and NASDAQ can be found in the repository.

`get_stock_data` function connects to Yahoo Finance and gathers historical data for the chosen ticker.

`get_stock_data_optimal` function loads already gathered data and adds the rows only missing from the last date — this way it works more fast and optimal, however less stable then `get_stock_data`.

# Crypto

At first, predicting cryptocurrency was also included in the project. Later, due to complexity, it was removed out of scope. However, scripts and crypto data obtained through the quite useful Historic_Crypto module can be found in the project files.