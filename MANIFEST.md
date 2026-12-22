# Data manifest

Last run: **2026-12-22T09:24:22+00:00** · 119.1s · 2 errors, 12 warnings

| source | status | detail |
|---|---|---|
| `rbi_forward_book` | ok | n_months=167, parsed=163, last=2026-10, backfill_remaining=0, seconds=10.0 |
| `rbi_wss` | **FAILED** | FetchError: WSS index unreachable: HTTP 418 for https://www.rbi.org.in/Scripts/WSSViewDetail.aspx?TYPE=Section&PARAM1=2 |
| `rbihub` | ok | 4 series, seconds=1.9 |
| `nsdl_fpi` | ok | n=11, last=2026-11, backfill_remaining=19, seconds=13.5 |
| `india_misc` | **FAILED** | FetchError: india_misc: no sub-feed produced any output |
| `market` | ok | 27 series, seconds=43.3 |
| `india_external` | ok | n=3, seconds=1.6 |
| `official_rates` | ok | n=3, seconds=32.4 |

## Errors

- **india_misc** — source failed: FetchError: india_misc: no sub-feed produced any output
- **rbi_wss** — source failed: FetchError: WSS index unreachable: HTTP 418 for https://www.rbi.org.in/Scripts/WSSViewDetail.aspx?TYPE=Section&PARAM1=2

## Warnings

- *india_misc* — NSE option chain unavailable this run (HTTP 403 for https://www.nseindia.com/api/option-chain-currency?symbol=USDINR) — IV history is append-only, a missed day is a permanent gap
- *india_misc* — WPI 2022-23 base file not found for any recent month (site is known to be flaky — retry next run)
- *india_misc* — WPI 2011-12 base (needed for the pre-Apr-2023 splice) not found in the last 5 months — series may be discontinued
- *market* — DGS10 (US 10y CMT, daily) unavailable from FRED: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) | HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20)
- *market* — coverage gaps (8): DGS10, DGS2, DFII10, DFF, DTWEXBGS, BAMLEMCBPIOAS, TRESEGINM052N, RBINBIS — FRED-only series, no mirror exists; retried next run
- *rbi_forward_book* — 4 months unreachable this run (transport, not missing) — not counted against the retry cap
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
| `fx_AUD` | AUD per USD | 14026 | 1971-01-04 | 2026-12-18 |
| `fx_BRL` | BRL per USD | 8016 | 1995-01-02 | 2026-12-18 |
| `fx_CAD` | CAD per USD | 14039 | 1971-01-04 | 2026-12-18 |
| `fx_CHF` | CHF per USD | 14033 | 1971-01-04 | 2026-12-18 |
| `fx_CNY` | CNY per USD | 11473 | 1981-01-02 | 2026-12-18 |
| `fx_DKK` | DKK per USD | 14032 | 1971-01-04 | 2026-12-18 |
| `fx_EUR` | EUR per USD | 7012 | 1999-01-04 | 2026-12-18 |
| `fx_GBP` | GBP per USD | 14033 | 1971-01-04 | 2026-12-18 |
| `fx_HKD` | HKD per USD | 11533 | 1981-01-02 | 2026-12-18 |
| `fx_INR` | INR per USD | 13525 | 1973-01-02 | 2026-12-18 |
| `fx_JPY` | JPY per USD | 14027 | 1971-01-04 | 2026-12-18 |
| `fx_KRW` | KRW per USD | 11419 | 1981-04-13 | 2026-12-18 |
| `fx_MXN` | MXN per USD | 8301 | 1993-11-08 | 2026-12-18 |
| `fx_MYR` | MYR per USD | 14011 | 1971-01-04 | 2026-12-18 |
| `fx_NOK` | NOK per USD | 14032 | 1971-01-04 | 2026-12-18 |
| `fx_NZD` | NZD per USD | 14017 | 1971-01-04 | 2026-12-18 |
| `fx_SEK` | SEK per USD | 14032 | 1971-01-04 | 2026-12-18 |
| `fx_SGD` | SGD per USD | 11532 | 1981-01-02 | 2026-12-18 |
| `fx_THB` | THB per USD | 11452 | 1981-01-02 | 2026-12-18 |
| `fx_TWD` | TWD per USD | 10546 | 1983-10-03 | 2026-12-18 |
| `fx_ZAR` | ZAR per USD | 11776 | 1980-01-02 | 2026-12-18 |
| `brent_daily` | Brent crude, daily | 9152 | 1987-05-20 | 2026-12-15 |
| `wti_daily` | WTI crude, daily | 9566 | 1986-01-02 | 2026-12-15 |
| `vix_daily` | VIX close, daily | 9341 | 1990-01-02 | 2026-12-18 |
| `gold_monthly` | Gold USD/oz, monthly | 2327 | 1833-01 | 2026-11 |
| `us_cpi_monthly` | US CPI, monthly | 1366 | 1913-01-01 | 2026-11-01 |
| `us_10y_monthly` | US 10y yield, monthly | 884 | 1953-04-01 | 2026-11-01 |
