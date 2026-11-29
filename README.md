# XAUUSD Tick Data 2024 — Free Gold Tick-by-Tick Historical Dataset (Full Leap Year, CSV)

**Complete tick-by-tick historical data for spot gold (XAU/USD) for the full 2024 calendar year** — **56,217,145 real ticks** (January 1 → December 31, all 366 days of the leap year) with UTC millisecond timestamps, bid & ask prices and volumes, extracted from **Dukascopy Bank SA's public data feed**. Free to download, pandas-ready, backtesting-ready — no signup, no paid API, no scraping required.

If you need high-resolution gold data for backtesting, quantitative research, machine learning, spread analysis or MetaTrader 5 — this repository gives you the whole of 2024 in 53 convenient weekly CSV.gz files, plus daily OHLCV aggregates, per-week statistics, verification tooling and ready-made import scripts.

![XAUUSD 2024 daily close](charts/XAUUSD_2024_daily_close.png)

> **Looking for other years?** The companion repositories
> **[Touhid-HZ/xauusd-tick-data-2023](https://github.com/Touhid-HZ/xauusd-tick-data-2023)**
> (complete 2023 — banking-scare year + December all-time high),
> **[Touhid-HZ/xauusd-tick-data-2025](https://github.com/Touhid-HZ/xauusd-tick-data-2025)**
> (complete 2025, 71.4M ticks) and
> **[Touhid-HZ/xauusd-tick-data-2026](https://github.com/Touhid-HZ/xauusd-tick-data-2026)**
> (auto-updated every week) extend the series — same schema, same pipeline.

---

## Dataset at a glance

| | |
|---|---|
| **Instrument** | XAUUSD — Spot Gold vs US Dollar (OTC) |
| **Data type** | Tick-by-tick quotes (every price update, not bars) |
| **Coverage** | 2024-01-01 → 2024-12-31 (UTC) — complete calendar year, final |
| **Total ticks** | **56,217,145** |
| **Days with data** | 313 (261 weekdays + 52 Sundays) |
| **Price range** | $1,984.30 – $2,790.16 per troy ounce (mid price) |
| **2024 performance** | Gold rallied **~+41%** — from $1,984.30 (2024-02) to $2,790.16 (2024-10); the year closed +27.2% (open → close) |
| **Timestamps** | UTC (GMT), millisecond precision, sorted |
| **Columns** | `timestamp, ask, bid, ask_volume, bid_volume` |
| **Package size** | ~424.1 MB compressed (53 weekly `.csv.gz` files, 2.8–12.5 MB each) |
| **Source** | Dukascopy Bank SA public data feed (bi5, decoded) |
| **License** | MIT (code & packaging); see disclaimer below |
| **Bonus** | Daily OHLCV file, per-week stats JSON, machine-readable `DATA_STATUS.json`, chart |

## Why this dataset?

- **True tick data, not 1-minute bars.** Bars hide intra-second moves, spread behaviour and quote dynamics. This is the raw feed — 56.2 million rows for 2024 alone, the same resolution professional backtesters use.
- **A complete, final calendar year — including the leap day.** Every trading session of 2024, January 1 through December 31 (313 days with ticks). 2024 was gold's breakout year: the rally from $1,984.30 (2024-02) to $2,790.16 (2024-10) amid geopolitical tension, record central-bank buying and the Fed's first rate cuts since 2020 — an ideal period for regime studies, walk-forward tests and ML training sets.
- **Bid AND ask with volumes.** Model realistic fills, slippage and spread costs — impossible with close-only data.
- **Millisecond UTC timestamps**, sorted, raw feed preserved (no interpolation, no deduplication), verified programmatically row by row (see [Data quality](#data-quality--verification)).
- **Human & machine friendly.** Weekly gzip CSVs that load in one `pandas.read_csv` line; `DATA_STATUS.json` + `llms.txt` give AI agents and pipelines an instant overview.
- **Reproducible.** All downloader/converter scripts are included, plus the exact `dukascopy-node` command used to build the dataset.
- **Companion repositories for 2025 and 2026.** Combine all three for a continuous multi-year tick history with an identical schema.

## Repository structure

```text
xauusd-tick-data-2024/
├── README.md                        ← you are here
├── DATA_STATUS.json                 ← machine-readable coverage/totals/inventory
├── data_dictionary.md               ← full schema documentation
├── llms.txt                         ← compact summary for AI agents
├── LICENSE                          ← MIT
├── CITATION.cff                     ← citation metadata
├── CONTRIBUTING.md                  ← how to report issues / rebuild
├── charts/
│   └── XAUUSD_2024_daily_close.png  ← 2024 daily close overview chart
├── data/
│   ├── tick/
│   │   ├── XAUUSD_2024_w01.csv.gz   ← week 1: 2024-01-01 .. 2024-01-07
│   │   ├── ...                      ← one file per 7 days
│   │   ├── XAUUSD_2024_w53.csv.gz   ← final (2-day) week: 2024-12-30 .. 2024-12-31
│   │   └── XAUUSD_2024_wNN.meta.json← per-week stats sidecars
│   └── daily/
│       └── XAUUSD_2024_daily_ohlcv.csv  ← 2024 daily OHLCV (mid price)
└── scripts/
    ├── download_ticks.py            ← pure-Python downloader (bi5 → weekly gz)
    ├── download_weeks_node.py       ← bulk downloader via dukascopy-node
    ├── build_daily_ohlcv.py         ← rebuild daily OHLCV + DATA_STATUS.json
    ├── make_chart.py                ← re-render the overview chart
    ├── verify_data.py               ← integrity checker (all files, all rows)
    ├── examples/
    │   ├── load_and_resample.py     ← pandas quickstart: ticks → 1-min candles
    │   └── convert_to_parquet.py    ← CSV.gz → fast Parquet dataset
    └── metatrader/
        ├── ImportXAUUSDTicks.mq5    ← MT5 custom-symbol tick importer
        ├── prepare_csv.py           ← merge weeks into one MT5-ready CSV
        └── README.md                ← step-by-step MetaTrader guide
```

## Data schema

Every weekly file has the identical header:

```csv
timestamp,ask,bid,ask_volume,bid_volume
2024-01-01 23:00:00.312,2064.562,2062.598,0.000220,0.000220
2024-01-01 23:00:01.170,2064.805,2062.875,0.000450,0.000450
2024-01-01 23:00:01.321,2064.716,2062.875,0.000270,0.000450
```

| Column | Meaning | Notes |
|---|---|---|
| `timestamp` | Quote time, **UTC**, `YYYY-MM-DD HH:MM:SS.mmm` | millisecond precision, sorted ascending |
| `ask` | Best ask, USD per troy ounce | 3 decimals; `ask ≥ bid` on every row |
| `bid` | Best bid, USD per troy ounce | 3 decimals |
| `ask_volume` | Ask-side volume, **millions of units** | Dukascopy convention: `0.000360` = 360 units |
| `bid_volume` | Bid-side volume, **millions of units** | indicative feed activity, not exchange contracts |

Full details, sidecar formats and provenance: [data_dictionary.md](data_dictionary.md).

## Quick start (Python / pandas)

```python
import pandas as pd

# one week of 2024
df = pd.read_csv(
    "data/tick/XAUUSD_2024_w05.csv.gz",
    parse_dates=["timestamp"],
    date_format="%Y-%m-%d %H:%M:%S.%f",
)
print(len(df), df.head())

# spread & mid price
df["spread"] = df["ask"] - df["bid"]
df["mid"]    = (df["ask"] + df["bid"]) / 2

# resample ticks to 1-minute OHLC candles
ohlc = df.set_index("timestamp")["mid"].resample("1min").ohlc()
```

Streaming the whole year without loading 56.2M rows at once:

```python
import glob, pandas as pd

for path in sorted(glob.glob("data/tick/XAUUSD_2024_w*.csv.gz")):
    for chunk in pd.read_csv(path, chunksize=2_000_000):
        ...  # process chunk
```

More examples: [scripts/examples/](scripts/examples/) — including a
Parquet converter that loads ~5× faster than CSV.

## Getting the data

| Method | Command / link |
|---|---|
| Clone everything (~424.1 MB of data) | `git clone https://github.com/Touhid-HZ/xauusd-tick-data-2024.git` |
| Single zip, one click (no git) | [Releases](../../releases) → `XAUUSD_tick_data_2024-01-01_2024-12-31.zip` |
| Individual weeks | `wget https://raw.githubusercontent.com/Touhid-HZ/xauusd-tick-data-2024/main/data/tick/XAUUSD_2024_w01.csv.gz` |
| Daily OHLCV only (small) | `data/daily/XAUUSD_2024_daily_ohlcv.csv` |

## Import into MetaTrader 5

The included MQL5 script builds a **custom symbol** (e.g. `XAUUSD_T2024`) and
streams the ticks in via `CustomTicksAdd`, so you can chart 2024 gold or
run the Strategy Tester in *"Every tick based on real ticks"* mode.

```bash
python scripts/metatrader/prepare_csv.py   # merge weeks -> one plain CSV
# copy it to <MT5 data folder>\MQL5\Files\, then run ImportXAUUSDTicks.mq5
```

Full guide: [scripts/metatrader/README.md](scripts/metatrader/README.md).

## Statistics — XAUUSD tick data by month (2024)

| Month | Days | Ticks | High ($) | Low ($) | Avg spread ($) |
|---|---:|---:|---:|---:|---:|
| 2024-01 | 27 | 3,059,497 | 2,078.99 | 2,001.90 | 0.33 |
| 2024-02 | 25 | 2,126,396 | 2,065.49 | 1,984.30 | 0.33 |
| 2024-03 | 25 | 2,733,576 | 2,247.45 | 2,039.09 | 0.34 |
| 2024-04 | 26 | 5,252,627 | 2,431.57 | 2,228.57 | 0.38 |
| 2024-05 | 27 | 5,054,706 | 2,450.14 | 2,277.36 | 0.39 |
| 2024-06 | 25 | 4,639,089 | 2,387.80 | 2,286.84 | 0.39 |
| 2024-07 | 27 | 5,651,582 | 2,483.74 | 2,318.60 | 0.39 |
| 2024-08 | 26 | 5,987,622 | 2,531.76 | 2,364.30 | 0.40 |
| 2024-09 | 26 | 5,121,630 | 2,685.59 | 2,471.88 | 0.40 |
| 2024-10 | 27 | 5,562,067 | 2,790.16 | 2,603.17 | 0.39 |
| 2024-11 | 25 | 5,938,280 | 2,762.27 | 2,536.87 | 0.39 |
| 2024-12 | 27 | 5,090,073 | 2,725.93 | 2,582.89 | 0.47 |
| **Total** | **313** | **56,217,145** | **2,790.16** | **1,984.30** | — |

Extra facts computed from the data:

- Gold's 2024 rally: from **$1,984.30 (2024-02) to $2,790.16 (2024-10)** — a **~+41%** move, with the year closing **+27.2%** (first open → last close).
- Busiest month: **2024-08** with 5,987,622 ticks.
- Busiest trading day: **2024-08-05** with 422,406 ticks — the day of the global early-August volatility shock.
- Busiest week: **w32** with 1,652,613 ticks — the largest weekly file (12.5 MB).
- Average density: ~179,607 ticks per trading day (≈ 2.1 ticks per second, around the clock).
- Zero-tick weekdays in 2024: **2024-03-29** (Good Friday). January 1 traded only late in the day (from ~23:00 UTC); December 31 closed at ~21:58 UTC.
- Average bid-ask spread across the year: **$0.39** per ounce.
- Daily OHLCV aggregates: [data/daily/XAUUSD_2024_daily_ohlcv.csv](data/daily/XAUUSD_2024_daily_ohlcv.csv).

## Data quality & verification

- **Cross-validated against dukascopy-node**: a full trading day (2024-01-02,
  137,108 ticks) was decoded independently by this repo's pure-Python
  bi5 decoder and by the popular
  [dukascopy-node](https://github.com/LeoEichler/dukascopy-node) exporter —
  **137,108 / 137,108 rows identical** (timestamps, prices, volumes).
- **Full-file integrity check** (`scripts/verify_data.py`): all 53 files,
  all 56,217,145 rows — schema, monotonic timestamps, `ask ≥ bid`,
  price bounds, non-negative volumes, row counts vs sidecars: **0 problems**.
- **No gaps**: every weekday except the holidays listed above has ticks;
  Sundays resume at the regular ~22:00 UTC spot-gold open.
- Raw feed is preserved as-is: no interpolation, no deduplication, no
  gap-filling. Identical millisecond timestamps can and do occur — that is
  genuine feed behaviour, not duplication.

## How the data was built (fully reproducible)

1. Hourly `.bi5` tick archives are fetched from Dukascopy's public feed
   (`https://datafeed.dukascopy.com/datafeed/XAUUSD/...`).
2. Each `.bi5` is LZMA-decompressed into 20-byte big-endian records
   (`ms_offset, ask×1000, bid×1000, ask_vol_m, bid_vol_m`).
3. Rows are re-timestamped to UTC ISO format, grouped into 7-day chunks and
   written as gzip CSVs with stats sidecars.

The equivalent one-liner for a single range (what this repo automates):

```bash
npx dukascopy-node -i xauusd -from 2024-01-01 -to 2024-02-01 -t tick -f csv -v
```

Run `python scripts/download_weeks_node.py --from 2024-01-01 --to 2025-01-01` to
reproduce the full year, or `python scripts/download_ticks.py` for the
dependency-light pure-Python path.

## A final, immutable dataset

2024 is a closed calendar year — **this repository will not change**. The data
files here are final, and `DATA_STATUS.json` documents the exact coverage and
totals. A [GitHub Action](.github/workflows/validate-data.yml) can re-run the
integrity checker on demand from the Actions tab.

For 2025 (complete, 71.4M ticks) and 2026 (auto-updated every Monday), see the
companion repositories below.

## FAQ

**Is this really free XAUUSD tick data?**
Yes — the repository (data + scripts) is usable under the MIT license for research, education and personal use. The underlying quotes originate from Dukascopy Bank SA's public feed; see the disclaimer below.

**What exactly is tick data?**
One row per quote update of the market — every change of best bid/ask. Compared to 1-minute bars (≈ 100k rows/year) this dataset has **56.2 million rows for 2024**, capturing every intra-second move, spread widening and microstructure detail.

**Which period is covered?**
The complete calendar year **2024** — January 1 through December 31 (a leap year, 366 days), 56,217,145 ticks, 313 trading days, 53 weekly files (w53 holds the final two days, Dec 30-31). The dataset is final and will not change. For other years, see the companion repos [xauusd-tick-data-2023](https://github.com/Touhid-HZ/xauusd-tick-data-2023), [xauusd-tick-data-2025](https://github.com/Touhid-HZ/xauusd-tick-data-2025) and [xauusd-tick-data-2026](https://github.com/Touhid-HZ/xauusd-tick-data-2026).

**What timezone are the timestamps in?**
UTC (GMT), including milliseconds. The daily OHLCV file uses UTC dates too (the trading day ends at ~22:00 UTC when spot gold pauses for the daily break).

**Is this the same gold price as TradingView / my broker shows?**
Close but not identical. This is Dukascopy's OTC spot gold feed. Broker feeds and COMEX futures (GC) can differ by a few dollars/cents and in tick timing. For gold-strategy backtesting on XAUUSD CFDs, an OTC spot feed like this is the right reference.

**How do I convert ticks to 1-minute or 1-hour OHLC bars?**
See the quick start above (`resample("1min").ohlc()`) or `scripts/examples/load_and_resample.py`. Prebuilt daily bars are included.

**Can I use it with MetaTrader 4/5?**
Yes for MT5 — the included `ImportXAUUSDTicks.mq5` creates a custom symbol with real ticks (guide: `scripts/metatrader/README.md`). MT4 has no tick-import API; convert to bars instead.

**How big is the download? Which file should I get?**
Each weekly `.csv.gz` is 2.8–12.5 MB (~424.1 MB for the whole year). Grab only the weeks you need, or the single full-year zip from the [Releases](../../releases) page.

**Why do some ticks share the same timestamp?**
Genuine feed behaviour: several quote updates can land in the same millisecond. Nothing was deduplicated — raw feed is preserved.

**What about volumes — are they real traded volume?**
They are Dukascopy's indicative per-side volumes (millions of units), typical for OTC feeds — activity/liquidity proxies, not exchange-traded contract volumes.

**How was the data verified?**
Row-by-row cross-validation against dukascopy-node plus a full integrity sweep of every file and every row — see [Data quality](#data-quality--verification).

## XAUUSD tick data — alternatives comparison

| Source | Resolution | Bid+Ask | Volumes | Format | Effort |
|---|---|---|---|---|---|
| **This repo** | tick (ms) | yes | yes | CSV.gz, Parquet-convertible, MT5 | clone & read |
| Dukascopy (manual) | tick (ms) | yes | yes | bi5 binary (needs decoding) | high |
| dukascopy-node (CLI) | tick (ms) | yes | yes | CSV (one big file, raw epochs) | medium |
| HistData.com | 1 minute | bid only | no | CSV/ZIP per month | medium |
| Yahoo Finance / stooq | 1 day | close only | partial | CSV | trivial |
| TradingView export | 1 second+ | no | no | CSV, manual | medium |
| Paid vendors (TickData, etc.) | tick | yes | yes | various | paid |

## Related repositories

- **[xauusd-tick-data-2023](https://github.com/Touhid-HZ/xauusd-tick-data-2023)** — the same dataset for 2023: the March banking scare, the October reversal and the December all-time high, complete and immutable.
- **[xauusd-tick-data-2025](https://github.com/Touhid-HZ/xauusd-tick-data-2025)** — the same dataset for 2025 (71,403,972 ticks), complete and immutable.
- **[xauusd-tick-data-2026](https://github.com/Touhid-HZ/xauusd-tick-data-2026)** — the same dataset for 2026 (78.9M+ ticks so far), auto-updated every week via GitHub Actions.

## Attribution & disclaimer

- **Data source:** Dukascopy Bank SA — public historical data feed
  (`datafeed.dukascopy.com`). This repository is an independent, reproducible
  packaging of that public feed, cross-validated with
  [dukascopy-node](https://github.com/LeoEichler/dukascopy-node).
- The dataset is provided **as-is** for research, education and personal use,
  without any warranty of accuracy or fitness for trading decisions.
- Nothing here is investment advice. Trading gold (XAUUSD) involves
  substantial risk.

> ⭐ **Enjoying this dataset? Give this repository a star!**
> Free, verified, tick-by-tick gold data takes hours to fetch, decode and validate —
> and it's all here for nothing. One click from you helps other traders and
> researchers discover it in GitHub search, and it keeps the series alive. Thank you!

## License

Code, packaging and documentation: **[MIT](LICENSE)**.
Market data belongs to its original source and is redistributed here in good
faith from a publicly accessible feed for research purposes.

---

**Found this useful?** ⭐ Star the repo — it helps other people searching for
*free XAUUSD tick data*, *gold historical data download*, *XAUUSD 2024 data*
and *gold backtesting data* find it too. Issues and PRs are welcome!
