### Samuel Pasquale

I research systematic futures trading strategies, and I build the software I use to test them. Most of that work comes down to figuring out whether a good backtest is actually good or just lucky.

**Writing**

- [The best of 32 backtests on noise](https://samuelpasquale.github.io/notes/best-of-n/): I tested 32 versions of a strategy on random data, kept the best one, and then checked how good it still looked once I accounted for the other 31.
- [Where was the high?](https://samuelpasquale.github.io/notes/bar-extremes/): My first version of a random price generator made some strategies look profitable when they shouldn't have been. This explains what was wrong with it and the formula that fixed it.

**Software**

- [futures-research-workbench](https://github.com/SamuelPasquale/futures-research-workbench): A Python tool for backtesting futures strategies. It includes commissions and slippage, keeps a record of every version you try, checks for overfitting, and simulates how a strategy would do in a prop firm account. You can try the [demo](https://samuelpasquale.github.io/demo/), which runs on synthetic data.
- [nt8-prop-tools](https://github.com/SamuelPasquale/nt8-prop-tools): Three tools for running automated strategies in NinjaTrader 8. One enforces risk limits across the whole account, one logs every fill so you can compare it to the backtest, and one alerts you if a position is open without a stop.

**How I test things**

- **Costs:** I include commissions and slippage when I judge a strategy, because plenty of them only look good without those costs.
- **Number of tries:** I log every version I run. If you try enough of them, one will eventually look good by luck, so I need to know how many it took.
- **Held-out data:** I set aside the most recent part of the data and don't test on it until I have settled on a final version.
- **Checking the tools:** I also run my software on random data with no edge in it, so if it tells me there is one, I know something is wrong with the software.

There is more on my site at [samuelpasquale.github.io](https://samuelpasquale.github.io/).
