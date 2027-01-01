# Data manifest

Last run: **2027-01-01T10:02:57+00:00** · 96.3s · 1 errors, 14 warnings

| source | status | detail |
|---|---|---|
| `rbi_forward_book` | ok | n_months=167, parsed=163, last=2026-10, backfill_remaining=0, seconds=6.4 |
| `rbi_wss` | **FAILED** | FetchError: WSS index unreachable: expected marker 'Foreign Exchange Reserves' absent in https://www.rbi.org.in/Scripts/WSSViewDetail.aspx?TYPE=Section&PARAM1=2 |
| `rbihub` | ok | 4 series, seconds=0.2 |
| `nsdl_fpi` | ok | n=11, last=2026-11, backfill_remaining=20, seconds=22.9 |
| `india_misc` | ok | seconds=7.4 |
| `market` | ok | 27 series, seconds=42.5 |
| `india_external` | ok | n=3, seconds=0.4 |
| `official_rates` | ok | n=3, seconds=8.2 |

## Errors

- **rbi_wss** — source failed: FetchError: WSS index unreachable: expected marker 'Foreign Exchange Reserves' absent in https://www.rbi.org.in/Scripts/WSSViewDetail.aspx?TYPE=Section&PARAM1=2

## Warnings

- *india_misc* — very few strikes carry open interest — post-Apr-2024 liquidity is thin; treat IV-derived factors with suspicion
- *india_misc* — WPI 2022-23 base file not found for any recent month (site is known to be flaky — retry next run)
- *india_misc* — WPI 2011-12 base (needed for the pre-Apr-2023 splice) not found in the last 5 months — series may be discontinued
- *market* — DGS10 (US 10y CMT, daily) unavailable from FRED: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20) | HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Read timed out. (read timeout=20)
- *market* — coverage gaps (8): DGS10, DGS2, DFII10, DFF, DTWEXBGS, BAMLEMCBPIOAS, TRESEGINM052N, RBINBIS — FRED-only series, no mirror exists; retried next run
- *rbi_forward_book* — 143 months given up on after 3 confirmed-absent probes: 2001-06, 2001-07, 2001-08, 2001-09, 2001-10, 2001-11, 2001-12, 2002-01...
- *rbihub* — sdmx-forward-premia-inter-bank stale: last obs 2026-09-30 (122d) — mirror lag, patch the tail from another route
- *nsdl_fpi* — 2022: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected
- *nsdl_fpi* — 2023: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected
- *nsdl_fpi* — 2024: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected
- *nsdl_fpi* — 2025: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected
- *nsdl_fpi* — 2026: postback refused (ConnectionError) — historical backfill needs a browser; the current year is unaffected
- *nsdl_fpi* — 2027: no monthly rows parsed (raw archived)
- *official_rates* — treasury HTTP 404 for https://home.treasury.gov/resource-center/data-chart-center/interest-rates/daily-treasury-rates.csv/2027/all?type=daily_treasury_yield_curve&field_tdr_date_value=2027&page&_format=csv

## Coverage gaps

FRED-only series unavailable this run (no mirror exists); retried next run:

`DGS10`, `DGS2`, `DFII10`, `DFF`, `DTWEXBGS`, `BAMLEMCBPIOAS`, `TRESEGINM052N`, `RBINBIS`

## Market coverage

| id | label | n | first | last |
|---|---|---|---|---|
| `fx_AUD` | AUD per USD | 14030 | 1971-01-04 | 2026-12-24 |
| `fx_BRL` | BRL per USD | 8020 | 1995-01-02 | 2026-12-24 |
| `fx_CAD` | CAD per USD | 14043 | 1971-01-04 | 2026-12-24 |
| `fx_CHF` | CHF per USD | 14037 | 1971-01-04 | 2026-12-24 |
| `fx_CNY` | CNY per USD | 11477 | 1981-01-02 | 2026-12-24 |
| `fx_DKK` | DKK per USD | 14036 | 1971-01-04 | 2026-12-24 |
| `fx_EUR` | EUR per USD | 7016 | 1999-01-04 | 2026-12-24 |
| `fx_GBP` | GBP per USD | 14037 | 1971-01-04 | 2026-12-24 |
| `fx_HKD` | HKD per USD | 11537 | 1981-01-02 | 2026-12-24 |
| `fx_INR` | INR per USD | 13529 | 1973-01-02 | 2026-12-24 |
| `fx_JPY` | JPY per USD | 14031 | 1971-01-04 | 2026-12-24 |
| `fx_KRW` | KRW per USD | 11423 | 1981-04-13 | 2026-12-24 |
| `fx_MXN` | MXN per USD | 8305 | 1993-11-08 | 2026-12-24 |
| `fx_MYR` | MYR per USD | 14015 | 1971-01-04 | 2026-12-24 |
| `fx_NOK` | NOK per USD | 14036 | 1971-01-04 | 2026-12-24 |
| `fx_NZD` | NZD per USD | 14021 | 1971-01-04 | 2026-12-24 |
| `fx_SEK` | SEK per USD | 14036 | 1971-01-04 | 2026-12-24 |
| `fx_SGD` | SGD per USD | 11536 | 1981-01-02 | 2026-12-24 |
| `fx_THB` | THB per USD | 11456 | 1981-01-02 | 2026-12-24 |
| `fx_TWD` | TWD per USD | 10550 | 1983-10-03 | 2026-12-24 |
| `fx_ZAR` | ZAR per USD | 11780 | 1980-01-02 | 2026-12-24 |
| `brent_daily` | Brent crude, daily | 10050 | 1987-05-20 | 2026-12-29 |
| `wti_daily` | WTI crude, daily | 10318 | 1986-01-02 | 2026-12-29 |
| `vix_daily` | VIX close, daily | 9348 | 1990-01-02 | 2026-12-30 |
| `gold_monthly` | Gold USD/oz, monthly | 2327 | 1833-01 | 2026-11 |
| `us_cpi_monthly` | US CPI, monthly | 1366 | 1913-01-01 | 2026-11-01 |
| `us_10y_monthly` | US 10y yield, monthly | 884 | 1953-04-01 | 2026-11-01 |
