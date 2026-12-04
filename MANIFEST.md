# Data manifest

Last run: **2026-12-04T03:29:00+00:00** · 101.7s · 1 errors, 12 warnings

| source | status | detail |
|---|---|---|
| `rbi_forward_book` | ok | n_months=167, parsed=163, last=2026-10, backfill_remaining=0, seconds=8.4 |
| `rbi_wss` | ok | n_weeks=894, last=2026-11-20, backfill_remaining=0, seconds=5.2 |
| `rbihub` | ok | 4 series, seconds=0.5 |
| `nsdl_fpi` | ok | n=11, last=2026-11, backfill_remaining=19, seconds=28.2 |
| `india_misc` | **FAILED** | FetchError: india_misc: no sub-feed produced any output |
| `market` | ok | 27 series, seconds=44.7 |
| `india_external` | ok | n=3, seconds=0.6 |
| `official_rates` | ok | n=3, seconds=4.4 |

## Errors

- **india_misc** — source failed: FetchError: india_misc: no sub-feed produced any output

## Warnings

- *india_misc* — NSE option chain unavailable this run (HTTP 403 for https://www.nseindia.com/api/option-chain-currency?symbol=USDINR) — IV history is append-only, a missed day is a permanent gap
- *india_misc* — WPI 2022-23 base file not found for any recent month (site is known to be flaky — retry next run)
- *india_misc* — WPI 2011-12 base (needed for the pre-Apr-2023 splice) not found in the last 5 months — series may be discontinued
- *market* — fx_INR stale: last obs 2026-11-23 is 11d old (limit 10d)
- *market* — DGS10 (US 10y CMT, daily) unavailable from FRED: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) | HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20)
- *market* — coverage gaps (8): DGS10, DGS2, DFII10, DFF, DTWEXBGS, BAMLEMCBPIOAS, TRESEGINM052N, RBINBIS — FRED-only series, no mirror exists; retried next run
- *rbi_forward_book* — 142 months given up on after 3 confirmed-absent probes: 2001-06, 2001-07, 2001-08, 2001-09, 2001-10, 2001-11, 2001-12, 2002-01...
- *nsdl_fpi* — 2021: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected
- *nsdl_fpi* — 2022: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected
- *nsdl_fpi* — 2023: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected
- *nsdl_fpi* — 2024: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected
- *nsdl_fpi* — 2025: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected

## Coverage gaps

FRED-only series unavailable this run (no mirror exists); retried next run:

`DGS10`, `DGS2`, `DFII10`, `DFF`, `DTWEXBGS`, `BAMLEMCBPIOAS`, `TRESEGINM052N`, `RBINBIS`

## Market coverage

| id | label | n | first | last |
|---|---|---|---|---|
| `fx_AUD` | AUD per USD | 14008 | 1971-01-04 | 2026-11-23 |
| `fx_BRL` | BRL per USD | 7998 | 1995-01-02 | 2026-11-23 |
| `fx_CAD` | CAD per USD | 14021 | 1971-01-04 | 2026-11-23 |
| `fx_CHF` | CHF per USD | 14015 | 1971-01-04 | 2026-11-23 |
| `fx_CNY` | CNY per USD | 11455 | 1981-01-02 | 2026-11-23 |
| `fx_DKK` | DKK per USD | 14014 | 1971-01-04 | 2026-11-23 |
| `fx_EUR` | EUR per USD | 6994 | 1999-01-04 | 2026-11-23 |
| `fx_GBP` | GBP per USD | 14015 | 1971-01-04 | 2026-11-23 |
| `fx_HKD` | HKD per USD | 11515 | 1981-01-02 | 2026-11-23 |
| `fx_INR` | INR per USD | 13507 | 1973-01-02 | 2026-11-23 |
| `fx_JPY` | JPY per USD | 14009 | 1971-01-04 | 2026-11-23 |
| `fx_KRW` | KRW per USD | 11401 | 1981-04-13 | 2026-11-23 |
| `fx_MXN` | MXN per USD | 8283 | 1993-11-08 | 2026-11-23 |
| `fx_MYR` | MYR per USD | 13993 | 1971-01-04 | 2026-11-23 |
| `fx_NOK` | NOK per USD | 14014 | 1971-01-04 | 2026-11-23 |
| `fx_NZD` | NZD per USD | 13999 | 1971-01-04 | 2026-11-23 |
| `fx_SEK` | SEK per USD | 14014 | 1971-01-04 | 2026-11-23 |
| `fx_SGD` | SGD per USD | 11514 | 1981-01-02 | 2026-11-23 |
| `fx_THB` | THB per USD | 11434 | 1981-01-02 | 2026-11-23 |
| `fx_TWD` | TWD per USD | 10528 | 1983-10-03 | 2026-11-23 |
| `fx_ZAR` | ZAR per USD | 11758 | 1980-01-02 | 2026-11-23 |
| `brent_daily` | Brent crude, daily | 9142 | 1987-05-20 | 2026-12-01 |
| `wti_daily` | WTI crude, daily | 9556 | 1986-01-02 | 2026-12-01 |
| `vix_daily` | VIX close, daily | 9329 | 1990-01-02 | 2026-12-02 |
| `gold_monthly` | Gold USD/oz, monthly | 2327 | 1833-01 | 2026-11 |
| `us_cpi_monthly` | US CPI, monthly | 1365 | 1913-01-01 | 2026-10-01 |
| `us_10y_monthly` | US 10y yield, monthly | 883 | 1953-04-01 | 2026-10-01 |
