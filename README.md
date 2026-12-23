# MISO Data Archive

Automated archiving workflows of MISO **Actual Load** and the
**Medium-Term Load Forecast (MTLF)**, both by Local Resource Zone (LRZ),
pulled directly from the **MISO Data Exchange API** and stored with MISO's
**native field names**.

Two independent jobs, run from the VS Code terminal (or any scheduler):

| Job | Endpoint | Publishes (Eastern) | Stored as |
|---|---|---|---|
| Actual load | `GET /lgi/v1/real-time/{date}/demand/actual` | ~2:00 AM ET, for the prior operating day | monthly partitions |
| MTLF | `GET /lgi/v1/forecast/{date}/load?init=…` | init run queryable ~7:00 AM ET the day after `init` | immutable per-`init` snapshots |

You need a MISO Data Exchange **API key** for the **Load, Generation & Interchange (LGI)** product. 
See [Getting an API key](#getting-an-api-key).

## Native fields

- **Actual load** rows: `market_date, resolution, interval_start, interval_end,
  hour_ending, localResourceZone, load` (MWh). One row per hour per LRZ
  (`geoResolution=localResourceZone`, `timeResolution=hourly`).
- **MTLF** rows: `init, forecast_date, resolution, interval_start,
  interval_end, hour_ending, region, localResourceZone, loadForecast` (MW).

All timestamps are as returned by MISO (Eastern Standard, UTC−05:00). The API
works in **fixed EST**, so the pipeline only ever sends plain `YYYY-MM-DD` strings
and never tz-aware timestamps (which could shift a day by an hour).

## Storage design

**Actual load** has one true value per hour per LRZ. It's stored as monthly
Parquet partitions (`data/actual_load/interval_month=YYYY-MM/data.parquet`),
deduplicated on the composite key `(interval_start, localResourceZone)`.

**MTLF** is a 7-day forecast, and this matters: a run created on init date `I`
forecasts target days `I+1 … I+7`, so the same future hour gets forecast
repeatedly across successive daily runs, and MISO has been known to
retroactively revise published values. To preserve every vintage exactly as
first captured:

- Each pull is **init-centric**: pick an init `I`, fetch its whole horizon
  (`GET /forecast/{I+1..I+7}/load?init=I`), and store the lot as one partition
  `data/mtlf/publish_date=I/data.parquet`.
- **Once a `publish_date` partition is written, it is never rewritten** — not
  by the daily pass, not by backfill. A later disagreeing fetch is logged, not
  applied.

The same "first write wins, don't overwrite logs" rule applies to actual load,
in case MISO revises a historical value. See `src/archive.py` and
`tests/test_archive.py` (which verifies the immutability guarantee).

## Setup

```bash
git clone <this repo>
cd miso-load-archive

python3 -m venv venv
source venv/bin/activate           # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env               # Windows: copy .env.example .env
# edit .env and set MISO_LGI_API_KEY=<your key>
```

Then confirm your key and connectivity before running a job:

```bash
python diagnose.py
```

It makes a couple of quick requests and prints the HTTP result and a few rows
for each endpoint (`DIAGNOSE OK` means you're set).

## API key

1. Create a MISO website account.
2. Create a MISO Data Exchange account (requires the website account).
3. Generate a key for the **Load, Generation & Interchange (LGI)** product.
4. Put the "Primary key" in `.env` as `MISO_LGI_API_KEY`.

Each lab member gets their own key and their own `.env` — 
`.env` is gitignored, so keys are never committed or shared through the repo.

## Running manually (VS Code terminal)

```bash
python run_actual_load.py            # incremental catch-up (default)
python run_mtlf.py                   # incremental catch-up (default)
```

Passes (same flags on both scripts):

```bash
python run_actual_load.py --no-backfill                    # incremental only (= default)
python run_actual_load.py --backfill                       # full history backfill
python run_actual_load.py --start 2026-06-10 --end 2026-07-21   # explicit range
```

- **Incremental (default / `--no-backfill`)** — fetches from the newest
  already-archived day up to the latest available day. Fast, idempotent, and
  the right choice for scheduled runs. On an empty archive it grabs just the
  latest day (run `--backfill` once to load history).
- **`--backfill`** — walks backward from the latest available day to the
  configured floor, filling every gap, and auto-stops once it hits a run of
  empty days (how it discovers how far back MISO's history actually goes).
  The first backfill can take a while — MTLF especially, since the API is
  per-day (one call per target day per init).
- **`--start/--end`** — an explicit inclusive range. For MTLF these are **init (publish) dates**; 
each becomes one immutable snapshot of its full horizon.

Adjusting timing: if MISO changes when data posts, edit the availability values
in `.env` (`ACTUAL_LOAD_AVAILABLE_HOUR`, `MTLF_INIT_AVAILABLE_HOUR`, …). The
"latest available day" each job targets is derived from those — no code change
needed.

## Automation

See [`scheduling/AUTOMATION.md`](scheduling/AUTOMATION.md) for macOS `launchd`,
Linux/macOS `cron`, and Windows Task Scheduler. On a Mac:

```bash
bash scheduling/install_launchd_jobs.sh
```

Because every run does the incremental catch-up, a missed day is recovered on
the next run regardless of scheduler.

## Project layout

```
config.py                  # settings + .env loading + availability rules
diagnose.py                # quick connectivity / auth / schema check
run_actual_load.py         # CLI entry point (actual load job)
run_mtlf.py                # CLI entry point (MTLF job)
src/
  miso_client.py           # direct Data Exchange API client (auth, pagination, retry)
  timeutils.py             # Eastern-clock availability + date ranges
  archive.py               # Parquet read/write, dedup, immutability
  actual_load_job.py       # incremental / backfill / range passes
  mtlf_job.py              # incremental / backfill / range passes
  cli.py                   # shared argument parsing + dispatch
scheduling/
  edu.lab.miso.actualload.plist
  edu.lab.miso.mtlf.plist
  install_launchd_jobs.sh
  AUTOMATION.md            # cron / Task Scheduler / launchd instructions
tests/
  test_archive.py          # immutability/dedup tests (no API key needed)
  test_parsing.py          # native JSON parsing + pagination tests (no network)
data/                      # created on first run (gitignored)
  actual_load/interval_month=YYYY-MM/data.parquet
  mtlf/publish_date=YYYY-MM-DD/data.parquet
logs/                      # created on first run (gitignored)
```

## Archive history

```python
import pandas as pd

actual = pd.read_parquet("data/actual_load")   # all months, one DataFrame
mtlf   = pd.read_parquet("data/mtlf")           # all init/publish vintages

# Every forecast ever published for one target hour, ordered by vintage:
mask = mtlf["interval_start"] == "2026-07-20T15:00:00"
mtlf[mask].sort_values("init")[["init", "localResourceZone", "loadForecast"]]
```

## Running tests

```bash
python tests/test_archive.py     # dedup + immutability (synthetic data)
python tests/test_parsing.py     # native parsing, pagination, error handling
```

Neither touches the network or needs an API key.

## Extending to other MISO datasets

The LGI API exposes more datasets (day-ahead demand, generation, interchange,
LMPs via the pricing product, etc.). To add one, follow the same shape:
a parser + endpoint method in `src/miso_client.py`, a storage function in
`src/archive.py` (composite-key dedup for point-in-time data, or immutable
publish-date partitions for anything with revision history like forecasts), and
a job module with `run_incremental` / `run_backfill` / `run_range`.
```