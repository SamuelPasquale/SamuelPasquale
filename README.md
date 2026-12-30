### Samuel Pasquale

I build software and automated strategies for futures trading. My work covers the full process, including research, backtesting, statistical validation, portfolio construction, prop account simulation, and execution / risk controls in NinjaTrader 8.

**[Futures research workbench](https://github.com/SamuelPasquale/futures-research-workbench)**

Open source application for backtesting and validating futures trading strategies, individually or combined into a portfolio. It runs in the browser on your own computer, and there is an [online demo](https://samuelpasquale.github.io/demo/) with sample results.

[![The portfolio page of the workbench, with sample results](https://raw.githubusercontent.com/SamuelPasquale/futures-research-workbench/main/docs/ui_portfolio.png)](https://samuelpasquale.github.io/demo/)

- **Backtest a strategy:** Load your own price data and strategy file, set the parameters and costs, and review the trades, equity curve and drawdown.
- **Validate the result:** Test for lookahead, keep a holdout period separate, and correct the statistics for the number of variations tested.
- **Build a portfolio:** Set the size of each strategy and compare the Sharpe ratio, drawdown, correlations and contribution of each one.
- **Simulate prop accounts:** Run a strategy or portfolio through the evaluation and funded stages, using rules that you enter.
- **Generate tear sheets:** Create a report for any strategy or portfolio as a single HTML file.

**[NinjaTrader safety tools](https://github.com/SamuelPasquale/nt8-prop-tools)**

Three tools for running automated NinjaTrader 8 strategies on a prop firm account: an account-level risk guard, an execution logger with a report comparing live trades to the backtest, and a watchdog for positions without a stop.

**Testing process**

- **Costs:** Commissions and slippage are included in all results used to evaluate a strategy.
- **Trial count:** Every variation is logged, and the total is used to adjust the final statistics for overfitting.
- **Holdout data:** The most recent data is set aside and used once, after the strategy is finalized.
- **Validation:** The software is tested on random data with no edge, to confirm that it does not report one.

Additional work is available at [samuelpasquale.github.io](https://samuelpasquale.github.io/).
