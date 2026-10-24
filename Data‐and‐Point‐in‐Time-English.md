# Data and point in time correctness

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time) · **English**

A value can agree with its source file but still be unavailable at a past decision time. parangsae separates archive integrity, stored-fact integrity, and research-time availability. This page describes code and public data contracts. It does not report a new examination of market data.

## Collection and storage boundaries

The working collector uses public Binance Vision archives. It handles eight Tier-1 datasets: UM, mark, index, and premium klines; funding rates; metrics; book depth; and spot klines. REST/WS modules do not establish a working real-time client. This path uses no API key or order route. [Collector scope](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [Ingestion and verification](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/run.rs)

The usual layout uses UTC daily partitions: `parquet/<dataset>/symbol=BTCUSDT/date=YYYY-MM-DD/part.parquet`. The application must select the correct physical path, dataset, and loaded baseline. The generated fold does not establish authority over that path. [Storage wrapper](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/store.rs) · [Generated fold boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## Three timestamps

| Type | Meaning | Limit |
| --- | --- | --- |
| `EventTs` | Time of the event | The event might not be observable immediately |
| `AvailableTs` | Declared time when a consumer may use the input | Causal cannot repair an incorrect declaration |
| `ReceivedTs` | Time at the receipt or collection boundary | A reconstructed archive might not contain the actual historical receipt time |
| `DecisionTime` | Time of the consumer's decision | UTC events and monotonic timeout clocks remain different |

`Observation::causal_at` creates a private `Causal` view only when `available <= decision`. `CausalWindow` controls decision eligibility, availability order, and capacity. This guarantee controls access under **declared clocks**. It does not prove the time of first historical publication. [Causal gate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Window](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/window.rs)

## Bar timestamps

A native one-minute bar becomes available at open + one minute. Native resampling requires complete, consecutive, UTC-aligned minute bars and valid clocks for all input rows. It does not invent a complete bar through interpolation of missing or delayed rows. A complete native bar closes at `end - 1ms` and becomes available at `end`. Some frozen SQL-derived bars close at `end - 1us`. These timestamp conventions are not equivalent. [Resampling](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/resample.rs) · [Reconstructed contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md)

## Economic time and knowledge time for funding

Funding affects the economic ledger at settlement, using the **position before the fill**. A rate feature can read the rate only after its effective availability. The tape reader uses `max(stored_available, settlement + 60 seconds)`. This study declares the 60-second lag as an assumption. It is not a measured historical network or publication delay. [Tape](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/tape.rs) · [Clock assumptions](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

There are two visibility paths.

- `funding_visible` gives the signal the **longest stored prefix** whose rows are all available before the decision. Funding-time order does not imply availability order.
- The new target engine uses `CashVisibility` for funding already recorded in the economic ledger. It removes unavailable cashflows from decision money. It uses the later availability of the rate and the **original funding-notional mark**. It also handles nonmonotonic availability. A carried mark keeps its original clock.

A signal can leak future information without reading a hidden rate directly. For example, sizing can use cash that the hidden rate already increased. Both the feature gate and the decision-money gate are necessary. [Funding prefix](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/signal.rs) · [Money projection](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/cash_view.rs)

## Duplicates and conflicts

The generated partition fold classifies equal canonical payloads under one key as Same. A different payload under that key is Clash. Economic equality excludes receipt provenance, but complete row and provenance copies remain intact. A conflict makes the trial Refused and preserves the original baseline. Only an accepted Write reaches the ordinary Parquet writer. Noop makes no physical write.

For Refused results, the application appends conflicts in encounter order. A log failure returns an error. There is no atomicity guarantee across multiple log lines, dates, or files. [Closed-fold behavior](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## What verify examines

Current verification compares stored canonical facts against materialized coverage and admitted archives. It distinguishes a never-ingested day in a partial month from deletion of an ingested partition. For klines, it rejects surplus and duplicate keys outside the admitted monthly/daily source union. For metrics and book depth, it compares normalized keys and complete canonical payloads with source archives. It rejects rows outside a daily archive's date before ingestion writes or verification comparison. [Verification implementation](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/run.rs) · [Coverage fix PR #3](https://github.com/KimSeogyu/parangsae/pull/3) · [Kline PR #12](https://github.com/KimSeogyu/parangsae/pull/12) · [Metrics/depth PR #21](https://github.com/KimSeogyu/parangsae/pull/21)

Success applies only to the selected local artifacts and admitted filenames and partitions. It does not certify excluded archives, unrelated disk partitions, complete source coverage, or first-publication time.

## Keep study contracts separate

| Contract | Scope |
| --- | --- |
| Wider v0.4 read path | Original coverage, exclusion, and source contract |
| H1/H2 reconstructed snapshot | New source choices and clock limits for one completed diagnostic |
| H4 amendment dated 2026-10-24 | Actual-fill, causal-money, and fixed-terminal contract for the new H4 study |
| C1 candidate | Unregistered design candidate; no dataset admission |

H1/H2 source acceptance does not automatically apply to H4, H5, or C1. Permission to carry a mark for two specified minutes is not general gap permission. Public contracts retain the missing settlement mark, archive ReceivedTs limits, and incomplete search history. The holdout remains closed from `2025-10-01 00:00 UTC`. Documentation and source checksums do not replace access or execution approval. [Read path](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/research-read-path.md) · [H1/H2 contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md) · [H4 amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [C1 status](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

Next: [Signals and strategy interfaces](https://github.com/KimSeogyu/parangsae/wiki/Signals%E2%80%90and%E2%80%90Strategies-English).
