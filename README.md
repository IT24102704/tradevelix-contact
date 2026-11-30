# TradeVelix — Research agent information

This is the public technical contact repository for TradeVelix Fundamental AI, an independent economic research software project maintained by [IT24102704](https://github.com/IT24102704).

- Agent: `TradeVelix/0.8`
- Purpose: read-only collection of published aggregate CPI, GDP and unemployment statistics for economic research.
- Access: bounded requests, provider rate-limit compliance, attribution and applicable data licences. No fabricated observations or claim of publisher endorsement.

For data access, corrections, rate limiting or takedown enquiries, [open a public contact ticket](https://github.com/IT24102704/tradevelix-contact/issues/new). Please do not include confidential or personal information. A GitHub account is required.

[Public information website](https://it24102704.github.io/tradevelix-contact/) · [ONS bot guidance](https://developer.ons.gov.uk/bots/)

The source code of the research application is not hosted in this public repository. This page is technical information, not a commercial storefront.

## Development milestone — 30 November 2026

- Economic data: 85/85 defined slots verified in one owner-run live in-memory SQLite acceptance check; all five datasets passed, zero duplicate replay inserts.
- Eight major currencies covered: USD, EUR, GBP, JPY, CHF, CAD, AUD, NZD.
- Earlier local historical backfills: 438 older observations verified.
- Last confirmed full backend native suite: 343 passed; newer tests pending.
- Global calendar: 2/8 live verified. Global news: 4/8 live verified.
- Currency strength, trend, AI research and backtesting components remain experimental. Forecast accuracy, commercial permissions, hosted storage and production acceptance remain pending.

See the website for the dated development roadmap. These figures are milestone evidence, not live market data or a production-readiness claim.
