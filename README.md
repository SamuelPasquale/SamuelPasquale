### Samuel Pasquale

I build software and automated strategies for futures trading. My projects include an application for testing strategies, a simulator for prop firm accounts, and safety tools for the NinjaTrader platform.

**[Futures Research Workbench](https://github.com/SamuelPasquale/futures-research-workbench)**

The Futures Research Workbench is an open source application that tests futures trading strategies on historical market data. I designed it to run on a personal computer, where all data and strategies remain private. An [online demo](https://samuelpasquale.github.io/demo/) is available with simulated sample data.

[![The portfolio page of the workbench, with sample results](https://raw.githubusercontent.com/SamuelPasquale/futures-research-workbench/main/docs/ui_portfolio.png)](https://samuelpasquale.github.io/demo/)

- **Strategy testing:** A strategy can be built from menus, written in Python or uploaded as a file. The application follows its rules through years of historical prices, deducts trading costs, and records every trade.
- **Reliability checks:** It adjusts the statistics for the number of versions tested, because some will do well by chance. It also checks for errors that would allow a strategy to use future prices.
- **Portfolio construction:** Several strategies can be combined to show the total profit, the largest decline, and how closely they move together.
- **Prop firm account simulation:** The published rules of 29 accounts from six firms are included. The application estimates the chance of passing an evaluation, the chance of receiving a payout, and the amount remaining after fees.
- **Portfolio search:** For a selected account, the application finds the strategies and sizes with the highest average amount remaining after fees, and checks them on results that were not used in the search.
- **Live results:** Actual trades are shown in a calendar and compared with the range of results expected from the backtest.
- **Performance reports:** Any backtest or portfolio can be saved as a report with results for each month and year.

**[NinjaTrader Safety Tools](https://github.com/SamuelPasquale/nt8-prop-tools)**

NinjaTrader is a trading platform that can run automated strategies. I developed three open source tools for using it with a prop firm account:

- **Risk guard:** Applies one set of account limits to every strategy that uses it, including a daily loss limit.
- **Execution logger:** Records live trades and compares them with the backtest.
- **Position watchdog:** Sends an alert when a position is left without a stop order.

**How I test a strategy**

- **Costs:** Commissions and slippage, which is the difference between the expected and actual price, are included in all results.
- **Versions tested:** Every version is recorded, and the total is used to adjust the final statistics.
- **Final test:** The most recent data is set aside and used once, after the strategy is complete.
- **Software checks:** The software is tested on random data to confirm that it does not report a profit where none exists.

More information is available at [samuelpasquale.github.io](https://samuelpasquale.github.io/).
