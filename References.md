# References

Papers and projects the design draws on, and what sbt2 takes from each.

## Papers

| Reference | Used for |
|---|---|
| D. H. Bailey, M. López de Prado, "The Sharpe Ratio Efficient Frontier", *Journal of Risk* 15(2), 2012. [SSRN 1821643](https://papers.ssrn.com/abstract=1821643) | The probabilistic Sharpe ratio, in [[Results]] |
| D. H. Bailey, M. López de Prado, "The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality", *Journal of Portfolio Management* 40(5), 94–107, 2014. [SSRN 2460551](https://papers.ssrn.com/abstract=2460551) | The deflated Sharpe ratio of an optimisation's best candidate, in [[Results]] and [[Library]] |
| D. H. Bailey, J. Borwein, M. López de Prado, Q. J. Zhu, "The Probability of Backtest Overfitting", *Journal of Computational Finance* 20(4), 2017. [SSRN 2326253](https://papers.ssrn.com/abstract=2326253) | The probability of backtest overfitting by CSCV, in [[Results]] and [[Library]] |
| R. D. McLean, J. Pontiff, "Does Academic Research Destroy Stock Return Predictability?", *Journal of Finance* 71(1), 2016. [doi:10.1111/jofi.12365](https://doi.org/10.1111/jofi.12365) | Test dates after a paper's publication, in [[Paper extraction]] |
| E. Gençay, "What survives honest evaluation? Leakage-safe, search-aware assessment of LLM-driven trading strategy discovery", 2026. [arXiv:2608.27734](https://arxiv.org/abs/2608.27734) | Structural guards against look-ahead and uncounted search, in [[Paper extraction]] |
| M. Seo, J. Baek, S. Lee, S. J. Hwang, "Paper2Code: Automating Code Generation from Scientific Papers in Machine Learning", ICLR 2026. [arXiv:2504.17192](https://arxiv.org/abs/2504.17192) | The model for the codegen step, in [[Paper extraction]] |
| T. Akiba, S. Sano, T. Yanase, T. Ohta, M. Koyama, "Optuna: A Next-generation Hyperparameter Optimization Framework", KDD 2019. [arXiv:1907.10902](https://arxiv.org/abs/1907.10902) | The optimiser plug-in the ask-and-tell interface is shaped for, in [[Library]] |

## Projects

| Project | Licence | What sbt2 takes |
|---|---|---|
| [Optuna](https://optuna.readthedocs.io/en/stable/tutorial/20_recipes/009_ask_and_tell.html) | MIT | The ask-and-tell shape of the optimiser interface. Not a dependency. |
| [nieledran/backtesting-engine](https://github.com/nieledran/backtesting-engine) | MIT | The idea of an Optuna-driven walk-forward on nautilus, and its verdict heatmap across windows (M10). No code. |
| [esvhd/pypbo](https://github.com/esvhd/pypbo) | AGPL-3.0 | Nothing: its licence rules out depending on it or copying it, so the formulas are written from the papers. See [[Decisions]]. |
| [Jesse](https://docs.jesse.trade/docs/optimize/overfitting) | MIT | Nothing new: it splits into training, testing and validation periods but leaves the holdout to the user; sbt2's test lock enforces it. |
| [MinerU](https://github.com/opendatalab/MinerU), [Docling](https://github.com/docling-project/docling), [GROBID](https://github.com/kermitt2/grobid) | Apache-2.0 with extra terms (commercial licence above 100M MAU or $20M monthly revenue), MIT, Apache-2.0 | PDF parsers behind the `Parser` interface in [[Paper extraction]] |
| [LangExtract](https://github.com/google/langextract) | Apache-2.0 | Schema-driven extraction with source grounding, in [[Paper extraction]] |
| [PaperQA2](https://github.com/Future-House/paper-qa), [OpenScholar](https://allenai.org/blog/openscholar-nature) | Apache-2.0, Apache-2.0 | Finding candidate papers, in [[Paper extraction]] |
| [RD-Agent](https://rdagent.readthedocs.io/en/stable/scens/data_copilot_fin.html) | MIT | The closest existing pipeline (reports → factors → Qlib), in [[Paper extraction]] |
| [Papers With Backtest](https://paperswithbacktest.com) | – | Papers with existing code, for the extraction gold set |
