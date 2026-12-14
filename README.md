# NEM Forecast Scoreboard

A public, day-by-day record of OnChain Software's 24-hour-ahead NEM price forecasts, scored against AEMO's 12:30 pre-dispatch.

Live page: **https://onchain-software.github.io/nem-forecast-scoreboard/** (served by GitHub Pages from `main`).

## How it works

| When (AEST) | Step | What becomes public |
|---|---|---|
| Issue day I, by 13:00 | `run_daily.sh commit` | The SHA-256 hash of the forecast, plus an OpenTimestamps (Bitcoin) proof. The forecast itself stays private. |
| I+2, from 06:30 | `run_daily.sh score` | The forecast file, checked against the hash, and one scored row per region in `data/results.csv`. |

- **Scored window:** the 47 half-hours ending 13:30 on I through 12:30 on I+1. Every one starts after the 13:00 deadline, so none is under way when the forecast is locked in.
- **AEMO comparator:** the pre-dispatch run published about 12:31 on I (file labelled `…1300`), over the same half-hours. It is the first run after day-ahead bids close.
- **Actual price:** the mean of the six 5-minute dispatch prices in each half-hour, from the `Public_Prices` daily files. The window spans two market days, and the second day's file is published at 04:05 on I+2. That is why scoring runs on I+2.
- **Spike score:** the Brier score for "price above A$300/MWh". OCS gives a probability. AEMO's forecast counts as 1 if its price is above A$300 and 0 otherwise. Lower is better.
- **Spike ties (from 2026-11-30):** in the page's win count, a region-day where both spike scores are below 0.001 counts as a tie. On a calm day AEMO's yes/no forecast scores 0 and OCS's lowest probability (0.5 %) scores 0.000025. The scores themselves are unchanged.
- **Price error:** mean absolute error in A$/MWh. Lower is better.

The forecast may use any public data published before 12:45 on I, including AEMO's 12:30 pre-dispatch.

## Rules

1. Every day is published, including days AEMO wins.
2. If no hash is committed, the day is `missed`. If the forecast doesn't match its hash, it is `hash_mismatch`. If the hash is committed after 13:00, the day is `late` and left out of the totals.
3. A forecast hash is committed once and never replaced. A scored day is never re-scored. The script refuses both.
4. Scoring rules are fixed. Any change gets a dated note on the page and in this README.
5. Every model update is added to `data/model_log.csv` before the first issue day it applies to.

## Model updates

Every change to the forecasting model is logged in [`data/model_log.csv`](data/model_log.csv) (`from_issue_day,model,note`) before its first forecast is issued. The page lists the log and labels each scored row with the model that produced it. A model change never changes the scoring rules, and earlier rows are never re-scored.

| From issue day | Model | Change |
|---|---|---|
| 2026-12-15 | v3 | Model update |
| 2026-11-30 | v2 | Model update |
| 2026-11-24 | v1 | Launch model |

## Battery test (from 2026-12-07)

A second, separate record. A simulated 1 MW battery re-plans every 5 minutes and is paid the actual 5-minute dispatch price. One battery follows the OCS forecast (the mean of its forecast range). An identical one follows AEMO's latest 5-minute and 30-minute pre-dispatch. It does not change the day-ahead record above.

- `battery/ledger/YYYY-MM-DD/HHMM.sha256`: the head of a hash chain over every forecast and decision made so far, committed every 30 minutes with an OpenTimestamps proof. The commit time shows the records existed then.
- `data/battery_results_v2.csv`: one row per settled NEM day (04:00 to 04:00 AEST), region and battery size: `nem_day,region,duration_h,intervals,ocs_aud_per_mw,aemo_aud_per_mw,ocs_perfect_aud_per_mw,aemo_perfect_aud_per_mw,ocs_soc_start_mwh,ocs_soc_end_mwh,aemo_soc_start_mwh,aemo_soc_end_mwh,ledger_sha256`. A full day has 288 intervals. Settled rows are never changed.
- **Correction, 2026-12-09:** `data/battery_results.csv` (7 and 8 Dec only) is superseded and kept unaltered. Its `perfect_aud_per_mw` started every day empty, while the batteries carry charge across the 04:00 boundary, which overstated both batteries' share of perfect foresight on 8 Dec. In the v2 file each battery's perfect-foresight figure starts and ends the day at that battery's own state of charge. The batteries' own earnings are the same in both files.
- **Publishing gap, 2026-12-10:** ledger heads between 04:50 and 08:20 AEST were not published because the publisher was stopped by a time limit; the private ledger continued and later heads cover those decisions. Results for 9 Dec were published late at 08:50 AEST.
- Battery: 1, 2 or 4 hours of storage, 90% round-trip efficiency, no effect on prices. The `*_perfect_aud_per_mw` columns are the same battery with perfect foresight.

## Forecast file format

Write the forecast to `$OCS_FORECAST_DIR/YYYY-MM-DD.csv`, where the date is the issue day. Keep that folder private and outside this repo. The file must have exactly 235 rows: 5 regions × 47 half-hours.

```
region,interval_end,price_forecast,p_over_300
NSW1,2026-11-24 13:30,85.20,0.01
...
VIC1,2026-11-25 12:30,72.10,0.00
```

`interval_end` is in AEST. `p_over_300` is the probability, from 0 to 1, that the half-hour price exceeds A$300/MWh.

## Setup on the forecasting machine (PC1)

```bash
gh repo clone OnChain-Software/nem-forecast-scoreboard     # PC1 pushes over gh HTTPS
python3 -m venv ~/scoreboard_export/venv-ots && ~/scoreboard_export/venv-ots/bin/pip install opentimestamps-client
# crontab (PC1 runs in UTC; AEST = UTC+10):
#   45 2  * * *  OCS_FORECAST_DIR=/path/to/private OTS_VENV=$HOME/scoreboard_export/venv-ots /path/to/run_daily.sh commit
#   30 20 * * *  OCS_FORECAST_DIR=/path/to/private OTS_VENV=$HOME/scoreboard_export/venv-ots /path/to/run_daily.sh score
```

`scoreboard.py` uses only the Python standard library. NEMWeb's `Current/` folders keep about two weeks of files, so a missed scoring run can be re-run within that window. A missed forecast deadline can't be made up.

## Verify a forecast yourself

```bash
sha256sum forecasts/2026-11-24.csv     # compare with hashes/2026-11-24.sha256
ots verify hashes/2026-11-24.sha256.ots
git log --format='%H %cI' -- hashes/2026-11-24.sha256
```

## Tests

```bash
python3 -m unittest discover tests
```

Market data source: AEMO (NEMWeb). Not endorsed by AEMO.
