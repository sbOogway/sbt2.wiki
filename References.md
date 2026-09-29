# References

Papers and projects the design draws on, and what sbt2 takes from each.

## Papers

| Reference | Used for |
|---|---|
| D. H. Bailey, M. López de Prado, "The Sharpe Ratio Efficient Frontier", *Journal of Risk* 15(2), 2012. [SSRN 1821643](https://papers.ssrn.com/abstract=1821643) | The probabilistic Sharpe ratio, in [[Results]] |
| D. H. Bailey, M. López de Prado, "The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality", *Journal of Portfolio Management* 40(5), 94–107, 2014. [SSRN 2460551](https://papers.ssrn.com/abstract=2460551) | The deflated Sharpe ratio of an optimisation's best candidate, in [[Results]] and [[Library]] |
| D. H. Bailey, J. Borwein, M. López de Prado, Q. J. Zhu, "The Probability of Backtest Overfitting", *Journal of Computational Finance* 20(4), 2017. [SSRN 2326253](https://papers.ssrn.com/abstract=2326253) | The probability of backtest overfitting by CSCV, in [[Results]] and [[Library]] |
| T. Akiba, S. Sano, T. Yanase, T. Ohta, M. Koyama, "Optuna: A Next-generation Hyperparameter Optimization Framework", KDD 2019. [arXiv:1907.10902](https://arxiv.org/abs/1907.10902) | The optimiser plug-in the ask-and-tell interface is shaped for, in [[Library]] |

## Projects

| Project | Licence | What sbt2 takes |
|---|---|---|
| [Optuna](https://optuna.readthedocs.io/en/stable/tutorial/20_recipes/009_ask_and_tell.html) | MIT | The ask-and-tell shape of the optimiser interface. Not a dependency. |
| [nieledran/backtesting-engine](https://github.com/nieledran/backtesting-engine) | MIT | The idea of an Optuna-driven walk-forward on nautilus, and its verdict heatmap across windows (M10). No code. |
| [esvhd/pypbo](https://github.com/esvhd/pypbo) | AGPL-3.0 | Nothing: its licence rules out depending on it or copying it, so the formulas are written from the papers. See [[Decisions]]. |
| [Jesse](https://docs.jesse.trade/docs/optimize/overfitting) | MIT | Nothing new: it splits into training, testing and validation periods but leaves the holdout to the user; sbt2's test lock enforces it. |
