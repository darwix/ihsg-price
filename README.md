# ihsg-price

Fetch 1-minute and daily OHLCV bars for symbols in `config.yaml`. Minute bars go in date-partitioned files under `data/minutes/{symbol}/`; each ticker's daily bars go in one file, such as `data/daily/BBCA.JK.csv`.

## Run locally

```sh
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install .
ihsg-price
```

Use `ihsg-price --config config.yaml --minutes-output data/minutes --daily-output data/daily --metadata data/metadata.json` to set paths. The scraper records successful run time, per-ticker date coverage, and fetched row counts in `data/metadata.json`. GitHub Actions refreshes the coverage table below after each successful run and commits it with changed CSV files. Reruns replace matching `(symbol, timestamp)` rows.

Yahoo Finance limits 1-minute history to a short recent window. The scraper refetches seven days on every run and upserts by symbol and timestamp to repair recent missed runs. Yahoo's unofficial endpoint can change or throttle requests; this workflow is not a guaranteed data feed.

## Data coverage

<!-- data-coverage:start -->
Last successful scrape (UTC): 2026-12-15T07:54:28.728211+00:00

| Symbol | Latest minute date | Minute rows (run) | Latest daily date | Daily rows (run) |
| --- | --- | ---: | --- | ---: |
| ADRO.JK | 2026-12-15 | 1523 | 2026-12-15 | 22 |
| ANDI.JK | 2026-10-26 | 1124 | 2026-10-26 | 21 |
| ASII.JK | 2026-12-15 | 1505 | 2026-12-15 | 22 |
| BBCA.JK | 2026-12-15 | 1530 | 2026-12-15 | 22 |
| BBNI.JK | 2026-12-15 | 1514 | 2026-12-15 | 22 |
| BBRI.JK | 2026-12-15 | 1531 | 2026-12-15 | 22 |
| BMRI.JK | 2026-12-15 | 1530 | 2026-12-15 | 22 |
| BUMI.JK | 2026-10-26 | 1611 | 2026-10-26 | 21 |
| BUVA.JK | 2026-10-26 | 1601 | 2026-10-26 | 21 |
| EXCL.JK | 2026-12-15 | 1277 | 2026-12-15 | 22 |
| GGRM.JK | 2026-12-15 | 1058 | 2026-12-15 | 22 |
| HMSP.JK | 2026-12-15 | 1051 | 2026-12-15 | 22 |
| ICBP.JK | 2026-12-15 | 1132 | 2026-12-15 | 22 |
| INCO.JK | 2026-12-15 | 1368 | 2026-12-15 | 22 |
| INDF.JK | 2026-12-15 | 1274 | 2026-12-15 | 22 |
| ISAT.JK | 2026-12-15 | 1393 | 2026-12-15 | 22 |
| JSMR.JK | 2026-12-15 | 1106 | 2026-12-15 | 22 |
| KLBF.JK | 2026-12-15 | 1322 | 2026-12-15 | 22 |
| PGAS.JK | 2026-12-15 | 1456 | 2026-12-15 | 22 |
| PTBA.JK | 2026-12-15 | 1434 | 2026-12-15 | 22 |
| SEMA.JK | 2026-10-26 | 1516 | 2026-10-26 | 21 |
| TINS.JK | 2026-12-15 | 1485 | 2026-12-15 | 22 |
| TLKM.JK | 2026-12-15 | 1522 | 2026-12-15 | 22 |
| UNVR.JK | 2026-12-15 | 1473 | 2026-12-15 | 22 |
<!-- data-coverage:end -->

Dates in metadata are Jakarta dates on which Yahoo returned bars. They record days with data, not proof that every trading minute was returned. Daily bars refetch the last month to repair recent missed runs. Minute files use one file per IDX trading date, for example `data/minutes/BBCA.JK/2026-10-23.csv`; daily files keep all dates in `data/daily/BBCA.JK.csv`. Timestamps inside each CSV are UTC. The seven-day minute fetch is a recovery window, not a guarantee that Yahoo supplies every trading minute or seven full calendar days. The scraper fails if any configured symbol returns no bars at either interval, preventing a partial run from appearing successful.
