### Samuel Pasquale

I research systematic futures trading strategies and develop the software used to test them. My work includes backtesting, overfitting analysis, prop firm account simulation, and risk controls for automated trading in NinjaTrader 8.

**Writing**

- [The best of 32 backtests on noise](https://samuelpasquale.github.io/notes/best-of-n/): An evaluation of the best result from 32 variations of a strategy tested on random data, before and after correcting for the number of variations.
- [Where was the high?](https://samuelpasquale.github.io/notes/bar-extremes/): An error in how synthetic price bars are generated that creates a false edge in backtests, and the formula that corrects it.

**Software**

- [futures-research-workbench](https://github.com/SamuelPasquale/futures-research-workbench): Python tool for backtesting futures strategies, including commission and slippage modeling, a log of every variation tested, overfitting statistics, and a prop firm account simulator. [Demo on synthetic data](https://samuelpasquale.github.io/demo/).
- [nt8-prop-tools](https://github.com/SamuelPasquale/nt8-prop-tools): Three tools for automated NinjaTrader 8 strategies: an account-level risk guard, an execution logger with a report comparing live trades to the backtest, and a watchdog for positions without a stop.

**Testing process**

- **Costs:** Commissions and slippage are included in all results used to evaluate a strategy.
- **Trial count:** Every variation is logged, and the total is used to adjust the final statistics for overfitting.
- **Holdout data:** The most recent data is set aside and used once, after the strategy is finalized.
- **Validation:** The software is tested on random data with no edge, in order to confirm that it does not report one.

Additional work is available at [samuelpasquale.github.io](https://samuelpasquale.github.io/).
