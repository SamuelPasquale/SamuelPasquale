### Samuel Pasquale

I build software and automated strategies for futures trading. My work covers the full process, including research, backtesting, statistical validation, portfolio construction, prop account simulation, and execution / risk controls in NinjaTrader 8.

**Software**

- [futures-research-workbench](https://github.com/SamuelPasquale/futures-research-workbench): Open source application for backtesting and validating futures strategies, building portfolios, simulating prop firm accounts and generating tear sheets. It runs in the browser on your own computer. [Demo on synthetic data](https://samuelpasquale.github.io/demo/).
- [nt8-prop-tools](https://github.com/SamuelPasquale/nt8-prop-tools): Three tools for automated NinjaTrader 8 strategies: an account-level risk guard, an execution logger with a report comparing live trades to the backtest, and a watchdog for positions without a stop.

**Research notes**

- [The best of 32 backtests on noise](https://samuelpasquale.github.io/notes/best-of-n/): An evaluation of the best result from 32 variations of a strategy tested on random data, before and after correcting for the number of variations.
- [Where was the high?](https://samuelpasquale.github.io/notes/bar-extremes/): A formula for generating the high and low of synthetic price bars, which removes a false edge from backtests on simulated data.

**Testing process**

- **Costs:** Commissions and slippage are included in all results used to evaluate a strategy.
- **Trial count:** Every variation is logged, and the total is used to adjust the final statistics for overfitting.
- **Holdout data:** The most recent data is set aside and used once, after the strategy is finalized.
- **Validation:** The software is tested on random data with no edge, in order to confirm that it does not report one.

Additional work is available at [samuelpasquale.github.io](https://samuelpasquale.github.io/).
