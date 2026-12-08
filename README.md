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
Last successful scrape (UTC): 2026-12-08T22:02:03.352616+00:00

| Symbol | Latest minute date | Minute rows (run) | Latest daily date | Daily rows (run) |
| --- | --- | ---: | --- | ---: |
| ADRO.JK | 2026-12-08 | 1609 | 2026-12-08 | 22 |
| ANDI.JK | 2026-10-26 | 1124 | 2026-10-26 | 21 |
| ASII.JK | 2026-12-08 | 1574 | 2026-12-08 | 22 |
| BBCA.JK | 2026-12-08 | 1601 | 2026-12-08 | 22 |
| BBNI.JK | 2026-12-08 | 1569 | 2026-12-08 | 22 |
| BBRI.JK | 2026-12-08 | 1609 | 2026-12-08 | 22 |
| BMRI.JK | 2026-12-08 | 1607 | 2026-12-08 | 22 |
| BUMI.JK | 2026-10-26 | 1611 | 2026-10-26 | 21 |
| BUVA.JK | 2026-10-26 | 1601 | 2026-10-26 | 21 |
| EXCL.JK | 2026-12-08 | 1440 | 2026-12-08 | 22 |
| GGRM.JK | 2026-12-08 | 1182 | 2026-12-08 | 22 |
| HMSP.JK | 2026-12-08 | 1110 | 2026-12-08 | 22 |
| ICBP.JK | 2026-12-08 | 1364 | 2026-12-08 | 22 |
| INCO.JK | 2026-12-08 | 1533 | 2026-12-08 | 22 |
| INDF.JK | 2026-12-08 | 1469 | 2026-12-08 | 22 |
| ISAT.JK | 2026-12-08 | 1540 | 2026-12-08 | 22 |
| JSMR.JK | 2026-12-08 | 1158 | 2026-12-08 | 22 |
| KLBF.JK | 2026-12-08 | 1466 | 2026-12-08 | 22 |
| PGAS.JK | 2026-12-08 | 1513 | 2026-12-08 | 22 |
| PTBA.JK | 2026-12-08 | 1512 | 2026-12-08 | 22 |
| SEMA.JK | 2026-10-26 | 1516 | 2026-10-26 | 21 |
| TINS.JK | 2026-12-08 | 1569 | 2026-12-08 | 22 |
| TLKM.JK | 2026-12-08 | 1601 | 2026-12-08 | 22 |
| UNVR.JK | 2026-12-08 | 1509 | 2026-12-08 | 22 |
<!-- data-coverage:end -->

Dates in metadata are Jakarta dates on which Yahoo returned bars. They record days with data, not proof that every trading minute was returned. Daily bars refetch the last month to repair recent missed runs. Minute files use one file per IDX trading date, for example `data/minutes/BBCA.JK/2026-10-23.csv`; daily files keep all dates in `data/daily/BBCA.JK.csv`. Timestamps inside each CSV are UTC. The seven-day minute fetch is a recovery window, not a guarantee that Yahoo supplies every trading minute or seven full calendar days. The scraper fails if any configured symbol returns no bars at either interval, preventing a partial run from appearing successful.
