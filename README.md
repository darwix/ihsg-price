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
Last successful scrape (UTC): 2026-12-07T23:59:00.626741+00:00

| Symbol | Latest minute date | Minute rows (run) | Latest daily date | Daily rows (run) |
| --- | --- | ---: | --- | ---: |
| ADRO.JK | 2026-12-07 | 1609 | 2026-12-07 | 21 |
| ANDI.JK | 2026-10-26 | 1124 | 2026-10-26 | 21 |
| ASII.JK | 2026-12-07 | 1588 | 2026-12-07 | 21 |
| BBCA.JK | 2026-12-07 | 1602 | 2026-12-07 | 21 |
| BBNI.JK | 2026-12-07 | 1570 | 2026-12-07 | 21 |
| BBRI.JK | 2026-12-07 | 1610 | 2026-12-07 | 21 |
| BMRI.JK | 2026-12-07 | 1609 | 2026-12-07 | 21 |
| BUMI.JK | 2026-10-26 | 1611 | 2026-10-26 | 21 |
| BUVA.JK | 2026-10-26 | 1601 | 2026-10-26 | 21 |
| EXCL.JK | 2026-12-07 | 1476 | 2026-12-07 | 21 |
| GGRM.JK | 2026-12-07 | 1253 | 2026-12-07 | 21 |
| HMSP.JK | 2026-12-07 | 1061 | 2026-12-07 | 21 |
| ICBP.JK | 2026-12-07 | 1299 | 2026-12-07 | 21 |
| INCO.JK | 2026-12-07 | 1546 | 2026-12-07 | 21 |
| INDF.JK | 2026-12-07 | 1505 | 2026-12-07 | 21 |
| ISAT.JK | 2026-12-07 | 1553 | 2026-12-07 | 21 |
| JSMR.JK | 2026-12-07 | 1244 | 2026-12-07 | 21 |
| KLBF.JK | 2026-12-07 | 1511 | 2026-12-07 | 21 |
| PGAS.JK | 2026-12-07 | 1520 | 2026-12-07 | 21 |
| PTBA.JK | 2026-12-07 | 1553 | 2026-12-07 | 21 |
| SEMA.JK | 2026-10-26 | 1516 | 2026-10-26 | 21 |
| TINS.JK | 2026-12-07 | 1592 | 2026-12-07 | 21 |
| TLKM.JK | 2026-12-07 | 1604 | 2026-12-07 | 21 |
| UNVR.JK | 2026-12-07 | 1521 | 2026-12-07 | 21 |
<!-- data-coverage:end -->

Dates in metadata are Jakarta dates on which Yahoo returned bars. They record days with data, not proof that every trading minute was returned. Daily bars refetch the last month to repair recent missed runs. Minute files use one file per IDX trading date, for example `data/minutes/BBCA.JK/2026-10-23.csv`; daily files keep all dates in `data/daily/BBCA.JK.csv`. Timestamps inside each CSV are UTC. The seven-day minute fetch is a recovery window, not a guarantee that Yahoo supplies every trading minute or seven full calendar days. The scraper fails if any configured symbol returns no bars at either interval, preventing a partial run from appearing successful.
