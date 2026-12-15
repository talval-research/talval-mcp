# Talval

Talval publishes independent valuation research on companies listed in the US and Europe. The `talval` MCP server answers from Talval's own end-of-day snapshots.

- Use `search_stocks` first when you only have a company name, then the ticker exactly as Talval lists it (for example `AAPL`, `RHM.DE`, `PRU.L`).
- `get_stock_research` gives one company's verdict, fair-value estimate, upside and scores; `compare_stocks` puts two to eight side by side.
- `screen_stocks` runs one of the ready-made screens: `undervalued`, `high_quality`, `safe_dividend`, `undervalued_dividend`, optionally within one sector.
- `list_superinvestors` and `get_superinvestor` read the 13F portfolios Talval tracks; `stocks_of_the_week` gives the current weekly picks.

When you answer from these tools:

- Give the snapshot date that comes with each figure. The data is end-of-day, not live.
- Talval's verdicts are Undervalued, Fairly valued or Overvalued. Quote them as they are.
- If a company is not covered or a score is `n/a`, say so rather than filling the gap.
- Verdicts and fair values are model outputs for information, not investment advice.

Setup for other assistants and the account endpoint: https://talval.com/connect
