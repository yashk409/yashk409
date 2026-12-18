## Yash Katiyar

Quantitative developer and researcher. M.Sc. Financial Engineering, Nanyang Technological University (Jul 2025 – Oct 2026); B.Tech Computer Science, IIT Jammu. Four years of production software engineering at Amazon and Arcesium (D. E. Shaw Group) before moving into quant.

Most of what is here is research held to a standard: pre-registered configurations, walk-forward validation, results reported net of transaction costs, and multiple-testing correction applied to the search. Several of these studies conclude that the strategy does not work, and they say so with the number that killed it.

### Systems

| Repository | What it is |
|---|---|
| [nasdaq-itch-orderbook-engine](https://github.com/yashk409/nasdaq-itch-orderbook-engine) | Header-only C++20 full-depth limit-order-book reconstruction from NASDAQ TotalView-ITCH 5.0. 422M messages / 8,693 symbols at 7.79M msg/sec single-core; p50 80 ns, p99 704 ns per message; zero share-conservation breaks across the full day. |
| [market-making-sim](https://github.com/yashk409/market-making-sim) | Simulated market-making study. |

### Alpha research

| Repository | What it is |
|---|---|
| [alpha-india](https://github.com/yashk409/alpha-india) | A survivorship-free, point-in-time Indian equity panel built from raw NSE bhavcopies and XBRL filings (3,359 symbols, 5.09M rows, ~550 delisted names recovered), plus a sector-neutral composite tested on it. The Deflated Sharpe Ratio and Probability of Backtest Overfitting are both reported against the result. |
| [candlestick-cnn-crypto](https://github.com/yashk409/candlestick-cnn-crypto) | The Jiang–Kelly–Xiu chart-image CNN re-pointed at a point-in-time top-100 crypto universe. Two of four pre-registered configurations survive Bonferroni correction; survivorship bias measured directly at approximately zero. |
| [factorzoo-cost-aware-ml](https://github.com/yashk409/factorzoo-cost-aware-ml) | Cost-aware ML combination of 212 published anomalies on CRSP. Solved the transaction-cost problem the predecessors died of, then died of post-publication decay instead. |
| [factor-residual-statarb](https://github.com/yashk409/factor-residual-statarb) | Avellaneda–Lee / DLSA factor-residual statistical arbitrage replicated to a zero-cost ceiling on US large-caps. |
| [kalman-pairs-trading](https://github.com/yashk409/kalman-pairs-trading) | Pairs trading from a live simulated book to a falsified hypothesis, under point-in-time walk-forward. |

### Pricing and econometrics

| Repository | What it is |
|---|---|
| [exotic-option-pricing](https://github.com/yashk409/exotic-option-pricing) | Monte Carlo against Deep PPDE and PDGM on ten path-dependent contracts with known closed forms, with in–out parity verified to machine precision. |
| [sse-garch-time-series](https://github.com/yashk409/sse-garch-time-series) | GARCH-family volatility modelling on 17 years of Shanghai Composite returns. |
| [fn6901-quant-r-quarto](https://github.com/yashk409/fn6901-quant-r-quarto) | Order-flow and volume imbalance factors on SHFE steel rebar futures. |
