# JPM-BAC-Pairs-Trading

I wanted to see if trading on the gap between the stock of JPM and the stock of BAC could be profitable. This strategy did not work, and lost 1.2% per year from 2023 to now. Although the stocks did move in the same direction almost every day (.926 correlation), I could not prove they were cointegrated (P = .54). In 2023 JPM pulled away from BAC. It did not work because the gap never ended up going back to its average, which is what I bet on. The gap grew wider instead.

I also tested BAC and PNC because the P-value of .02 passed the normal cutoff of .05. From 2023 to now it made positive returns at 2.8% per year but its biggest drop was about 10%. It is not proven because it made only 4 trades and the P-value on the new data was .1114 which does not pass the cutoff.

How to run: Open the notebook in Google Colab and click Run All. The prices come from Yahoo Finance so the numbers may change. 

Credit: Quantopian's Pair Trading Lecture, Algovibes' backtest video, Claude for help with the code and editing, Reuters https://www.investing.com/news/stock-market-news/bank-of-americas-unrealized-losses-on-securities-rose-to-1316-billion-3200899
