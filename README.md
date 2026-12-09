# execbuys-insider-buys

Weekly CSV files of **confirmed open-market insider purchases** reported on SEC Form 4, published by [ExecBuys.com](https://execbuys.com/).

Facts from public SEC filings only. No buy signals, no recommendations, not investment advice.

Refreshed every week from SEC EDGAR. Coverage starts on 2025-12-29. Live daily view: https://execbuys.com/latest/ . Same files on Hugging Face: https://huggingface.co/datasets/Talebn1975/execbuys-insider-buys

## What this is

ExecBuys is a free tracker of insider purchases of company stock (SEC Form 4 and Form 4/A, transaction code P). This repository mirrors the weekly snapshot files that the site publishes under `https://execbuys.com/data/weekly/`. Each row links back to the filing on SEC.gov.

- Coverage starts on 2025-12-29.
- The site is rebuilt from SEC EDGAR about every 30 minutes; this repository is updated from the site's weekly files.
- Past weeks do not change unless a filing in that week is amended.

## Files

| Path | Contents |
|---|---|
| `data/YYYY-WW.csv` | One file per complete ISO week (Monday to Sunday), for example `data/2026-01.csv`. `YYYY` is the ISO year and `WW` the ISO week number. The week is decided by the date the SEC accepted the filing (Eastern Time). |

The last 90 days as one CSV or JSON file are on the site: [execbuys.com/datasets/](https://execbuys.com/datasets/) (`execbuys_open_market_90d.csv` and `execbuys_open_market_90d.json`).

## Columns

| Column | Meaning |
|---|---|
| `filing_date` | Date the SEC accepted the Form 4 (Eastern Time). Used for daily and weekly groupings. |
| `trade_date` | Transaction date reported on the form. |
| `ticker` | Ticker symbol as reported on the form (may be empty). |
| `issuer` | Company whose shares were bought. |
| `insider` | Reporting person(s); joint filings of the same trade list every owner, separated by semicolons. |
| `role` | Role(s) reported on the form, for example CEO, CFO, Director, 10% owner. |
| `shares` | Shares purchased. |
| `price` | Reported price per share in USD (empty when not reported). |
| `value_usd` | Shares times price in USD (empty when the price is not reported). |
| `plan_10b5_1` | Rule 10b5-1 box as reported: `checked`, `not_checked` or `not_reported`. |
| `sec_url` | Link to the filing on SEC.gov. |

## How rows are chosen

Per the [methodology](https://execbuys.com/methodology/):

- Only Form 4 / Form 4/A lines in the non-derivative table with transaction code **P** that acquire shares. Awards, option exercises, tax withholding, gifts, conversions and sales are left out.
- Code P covers open-market and private purchases, so the venue is read from the filing's footnotes. Only purchases confirmed as **open market** are included.
- Funds, closed-end funds, ETFs and investment trusts are excluded.
- A Form 4/A that matches an original replaces it; the original is not counted.
- Rows with a suspect price are excluded.
- The same trade reported in several filings, or by several owners of one buyer group, is counted once.

Limits: the history is short, venue labels are read from free text and can be wrong, and a Form 4 states what was bought, not why.

## License and attribution

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, share and reuse the files, including commercially, if you give credit.

Attribution line: **Source: ExecBuys.com (execbuys.com), from SEC EDGAR Form 4**

The underlying filings are U.S. public records on SEC.gov.

## Links

- Free data page and column definitions: https://execbuys.com/datasets/
- Methodology: https://execbuys.com/methodology/
- Statistics page (one dated sentence per figure): https://execbuys.com/insider-buying-statistics/
- Site: https://execbuys.com/
