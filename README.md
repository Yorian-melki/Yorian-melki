## Yorian Melki

Finance student interested in quantitative trading and research.

- KEDGE Business School, International BBA (Finance), 2023 to 2027
- University of St. Gallen (HSG), exchange semester, autumn 2026
- Nanyang Technological University (NTU), Singapore, exchange year 2025-26

### Projects

| Project | What it does | Result |
|---|---|---|
| [orderbook](https://github.com/Yorian-melki/orderbook) | Limit order book and matching engine (C++17, standard library only): price-time priority, limit / market / cancel, partial fills | 14 tests, also run under AddressSanitizer and UBSan; 200,000 random operations checked against a reference model; median 82.5 ns per add and 130.4 ns per match (Apple M1, batched timing) |
| [wc2026-forecast-lab](https://github.com/Yorian-melki/wc2026-forecast-lab) | World Cup 2026 forecasts: Elo ratings, bivariate Poisson scorelines, Monte Carlo simulation of the 48-team tournament | 62% of 104 match results called before kick-off (33% by chance); validated out of sample on 3,580 matches (Brier 0.508 vs 0.529); benchmarked publicly against betting-market odds |
| BLACK ICE (private repository) | Test framework for equity anomalies: point-in-time data, look-ahead checks, Fama-French five-factor controls, Bonferroni correction | None of 13 anomalies survived as tradable alpha; only a variance risk premium held up |
| [leash-agentic-commerce](https://github.com/Yorian-melki/leash-agentic-commerce) | START Hack 2026 team project (Viseca case): a control layer that approves, declines or escalates purchases made by AI agents | Prototype: Next.js front end, FastAPI service, local LLM for rule extraction |
| [denner-deal-radar](https://github.com/Yorian-melki/denner-deal-radar) | Deal radar for St. Gallen: scrapes shop offers, scores each one, sends Telegram alerts | 28 active sources, runs on a schedule on GitHub Actions at no cost; [dashboard](https://yorian-melki.github.io/denner-deal-radar/) |

The orderbook and forecast-lab READMEs explain how each number was measured and list the limitations.
All projects are built with AI-assisted development.

### Tools

Python, SQL, DuckDB, Git, GitHub Actions

Languages: French (native), English (C1), Spanish (B2)

### Contact

[LinkedIn](https://www.linkedin.com/in/yorian-melki)
