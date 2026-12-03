# Piggy

Piggy is a small browser tool that helps estimate the Czech § 10 tax base from securities and crypto trades. You import a list of buys and sells, and Piggy matches them with FIFO, converts foreign currencies with the GFŘ uniform annual rates, and checks which sales may be exempt.

Live version: https://artemmoloshtan.github.io/piggy

Piggy is a personal project. It is not tax advice and not filing software. Check the results with a tax adviser before you file.

## What it does

- Reads trades from a CSV or TSV file, or from rows pasted from a spreadsheet.
- Matches sales to purchases first in, first out (FIFO).
- Converts USD and EUR to CZK with the GFŘ uniform rates for 2011 to 2025. Purchases use the rate of the purchase year, sales the rate of the sale year.
- Marks sales that pass the 3-year holding test, or the 6-month test for securities bought before 2014.
- Applies the CZK 100,000 annual proceeds test, separately for securities and, from 2025, for crypto.
- Shows the yearly figures for lines 207, 208 and 209 of Annex 2, lists every sale and open position, and lists items to review.
- Exports CSV ledgers and a printable summary.

Your data stays in the browser. Nothing is uploaded.

## What it does not do

- It does not connect to brokers, exchanges or blockchains. You prepare the trade list yourself.
- It does not handle staking, mining, airdrops, gifts, lending, liquidity pools, derivatives or transfers between your own wallets. These need separate treatment.
- It cannot tell whether a token is an e-money token (EMT) or whether an asset is business property. You mark this in the data.
- It does not file anything. You enter the figures in MOJE daně yourself.

## Input format

The easiest start is the template (Download CSV template in the app). Column names can be in Czech or English, in any order. Semicolon, comma and tab separators are detected, and both `1 250,50` and `1250.50` are accepted.

Required columns:

| Czech | English | Example |
| --- | --- | --- |
| `Datum obchodu` | `Date` | `15.03.2023 14:30` |
| `Směr` | `Direction` | `Nákup` / `Buy`, `Prodej` / `Sell` |
| `Symbol` | `Ticker` | `AAPL` |
| `Cena` | `Price` | `135,00` |
| `Počet` | `Quantity` | `20` |
| `Měna` | `Currency` | `CZK`, `USD`, `EUR` |
| `Typ aktiva` | `Asset type` | `Akcie`, `ETF`, `Kryptoaktivum`, `EMT` |

Optional columns: `Objem` (total), `Poplatky` (fees), `Vyloučení z osvobození` (exemption restriction), `Obchodní majetek` (business asset), `ID transakce`, `Zdroj` (source), `Peněženka` (wallet), `Protihodnota` (counter asset), `Zdroj ocenění` (valuation source), `Poznámka` (note). Fill them when your statement has the information. They make the result easier to check.

Broker exports usually need their columns renamed to match the template.

A DEX swap is entered as two rows with the same time: a sale of the token you gave and a purchase of the token you received.

## Example data

The app includes a fictional example of 38 trades from 2020 to 2025 (also in `examples/piggy-template.csv`). It covers the time test, the amount test, a sale split between exempt and taxable lots, losses, open positions, crypto and a stablecoin swap. Prices are illustrative.

## Running it

Open `index.html` in a browser, or use the live version. There is no build step and there are no dependencies. On a phone you can add the page to the home screen to use it offline.

Tests:

```bash
node tests/tax-engine.test.js
node tests/audit-regressions.test.js
```

## Files

```
index.html            the whole app
sw.js                 offline cache
manifest.webmanifest  install settings
assets/icons/         icons
examples/             example trades
tests/                tests
docs/sample-report/   an example PDF summary
```

## Notes on the rules

- Losses from § 10 sales can only be offset within the same year and income type. They cannot be carried forward or set against employment income.
- Exempt income from a single sale above CZK 5,000,000 must be reported separately under § 38v. Piggy flags these.
- The CZK 40 million cap on exempt income applies from 2025. See the [Financial Administration's notes on 2026 changes](https://financnisprava.gov.cz/cs/financni-sprava/media-a-verejnost/tiskove-zpravy-gfr/tiskove-zpravy-2026/danove-novinky-pro-rok-2026).
- Piggy uses FIFO and states this in the summary. Make sure it matches how your records identify lots.

## License

MIT. See [LICENSE](LICENSE).
