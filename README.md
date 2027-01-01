### Samuel Pasquale

I build software and automated strategies for futures trading. My projects include an application for backtesting and validating strategies, a simulator for prop firm accounts, and risk management tools for the NinjaTrader platform.

**[Futures Research Workbench](https://github.com/SamuelPasquale/futures-research-workbench)**

The Futures Research Workbench is an open source application for backtesting and validating futures trading strategies. I designed it to run on a personal computer, where all data and strategies remain private. An [online demo](https://samuelpasquale.github.io/demo/) is available with simulated sample data.

[![The portfolio page of the workbench, with sample results](https://raw.githubusercontent.com/SamuelPasquale/futures-research-workbench/main/docs/ui_portfolio.png)](https://samuelpasquale.github.io/demo/)

- **Strategy testing:** A strategy can be assembled from menus, written in Python or uploaded as a file. The application runs it on years of historical data, deducts commissions and slippage, and records every trade.
- **Statistical validation:** The performance statistics are adjusted for the number of variations tested. The application also tests for lookahead bias, which occurs when a strategy uses information that would not have been available at the time.
- **Portfolio construction:** Several strategies can be combined and evaluated by total profit, maximum drawdown and correlation.
- **Prop firm account simulation:** The published rules of 29 accounts from six firms are included. The application estimates the probability of passing an evaluation, the probability of receiving a payout, and the amount remaining after fees.
- **Portfolio search:** For a selected account, the application finds the strategies and sizes with the highest average amount remaining after fees, and validates them on out-of-sample results.
- **Live results:** Actual trades are shown in a calendar and compared with the range of results expected from the backtest.
- **Performance reports:** Any backtest or portfolio can be saved as a report with results for each month and year.

**[NinjaTrader Safety Tools](https://github.com/SamuelPasquale/nt8-prop-tools)**

NinjaTrader is a trading platform that supports automated strategies. I developed three open source tools for using it with a prop firm account:

- **Risk guard:** Enforces one set of account limits across every strategy that uses it, including a daily loss limit.
- **Execution logger:** Records live trades and compares them with the backtest.
- **Position watchdog:** Sends an alert when a position is left without a stop order.

**How I test a strategy**

- **Costs:** Commissions and slippage are included in all results.
- **Variations tested:** Every variation is recorded, and the total is used to adjust the final statistics.
- **Out-of-sample data:** The most recent data is set aside and used once, after the strategy is complete.
- **Software checks:** The software is tested on random data to confirm that it does not report a profit where none exists.

More information is available at [samuelpasquale.github.io](https://samuelpasquale.github.io/).
