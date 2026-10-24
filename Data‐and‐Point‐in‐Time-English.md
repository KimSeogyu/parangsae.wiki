# Data and point in time correctness

[한국어](https://github.com/KimSeogyu/parangsae/wiki/Data%E2%80%90and%E2%80%90Point%E2%80%90in%E2%80%90Time) · **English**

Point in time correctness asks whether a decision could use a value at that time. parangsae manages three boundaries: source archive integrity, stored-fact integrity, and research-time availability. This page explains how the code and public data contracts connect those boundaries.

## Collection and storage boundaries

The collector reads eight Tier-1 datasets from public Binance Vision archives. These comprise UM, mark, index, and premium klines; funding rates; metrics; book depth; and spot klines. The current archive path operates without an API key. Working REST/WS real-time clients and order routes remain outside this implementation. [Collector scope](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/README.md) · [Ingestion and verification](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/run.rs)

Storage normally uses UTC daily partitions: `parquet/<dataset>/symbol=BTCUSDT/date=YYYY-MM-DD/part.parquet`. The application selects the dataset and physical path, then passes the loaded baseline to the generated fold. Thus, the application owns path and baseline selection, while the fold owns the merge of the supplied data. [Storage wrapper](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/store.rs) · [Generated fold boundary](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## Event, availability, and receipt times

| Type | Meaning and use |
| --- | --- |
| `EventTs` | Time of the event. Observation can occur later. |
| `AvailableTs` | Declared time when a consumer may use the input. The data contract must support the declaration. |
| `ReceivedTs` | Time at the receipt or collection boundary. A reconstructed archive can differ from the actual historical receipt. |
| `DecisionTime` | Time of the consumer's decision. UTC event time and monotonic timeout clocks have separate roles. |

`Observation::causal_at` provides a private `Causal` view when `available <= decision`. `CausalWindow` controls decision eligibility, availability order, and capacity. These types restrict access under declared clocks. Historical first-publication times and the accuracy of availability declarations require separate source evidence. [Causal gate](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/causal.rs) · [Window](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/signals/src/window.rs)

## Bar timestamps

A native one-minute bar becomes available at open + one minute. Resampling combines consecutive, UTC-aligned minute bars and verifies the clocks and completeness of every input row. Missing or delayed rows prevent completion; the resampler does not fill them through interpolation. A complete native bar closes at `end - 1ms` and becomes available at `end`. Some frozen SQL-derived bars close at `end - 1us`, so comparisons must use the timestamp convention of each path. [Resampling](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/core/src/resample.rs) · [Reconstructed contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md)

## Economic time and knowledge time for funding

Funding enters the economic ledger at settlement, using the **position before the fill**. A rate feature reads that rate after its effective availability. The tape reader calculates this time as `max(stored_available, settlement + 60 seconds)`. The 60-second lag is a declared study assumption, distinct from a measured historical network or publication delay. [Tape](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/tape.rs) · [Clock assumptions](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md)

The implementation applies this distinction to both signals and money.

- `funding_visible` supplies the **longest stored prefix** whose rows are all available before the decision. This condition also applies when funding-time order differs from availability order.
- The new target engine uses `CashVisibility` to subtract unavailable funding cashflows from decision money. It uses the later availability of the rate and the **original funding-notional mark**. It handles nonmonotonic availability and preserves the original clock of a carried mark.

The two paths address different forms of leakage. The feature gate restricts direct use of a hidden rate. The decision-money gate prevents sizing from using cash that the hidden rate has already increased. [Funding prefix](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/signal.rs) · [Money projection](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/backtest/src/cash_view.rs)

## Duplicates and conflicts

The generated partition fold compares canonical payloads under each key to distinguish duplicates from conflicts. Equal payloads produce Same; different payloads produce Clash. Economic equality excludes receipt provenance, while complete row and provenance copies remain intact.

A conflicting trial ends as Refused and preserves the original baseline. Only an accepted Write reaches the ordinary Parquet writer; Noop completes without a physical write.

The application appends Refused conflicts in encounter order and returns an error if logging fails. Atomicity across multiple log lines, dates, or files remains a separate storage-layer concern. [Closed-fold behavior](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/spec/sgd/README.md)

## Stored-data verification

Collector verification compares stored canonical facts with materialized coverage and admitted archives. Coverage distinguishes a never-ingested day in a partial month from a partition deleted after ingestion. Kline verification rejects surplus and duplicate keys outside the admitted monthly/daily source union. Metrics and book depth verification compares normalized keys and complete canonical payloads with source archives. Rows outside a daily archive's date are rejected before ingestion writes or verification comparison. [Verification implementation](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/crates/collector/src/run.rs) · [Coverage fix PR #3](https://github.com/KimSeogyu/parangsae/pull/3) · [Kline PR #12](https://github.com/KimSeogyu/parangsae/pull/12) · [Metrics/depth PR #21](https://github.com/KimSeogyu/parangsae/pull/21)

The result applies to the selected local artifacts and admitted filenames and partitions. Excluded archives, unrelated disk partitions, complete source coverage, and first-publication times each require separate examination.

## Study-specific data contracts

| Contract | Scope |
| --- | --- |
| Wider v0.4 read path | Original coverage, exclusion, and source contract |
| H1/H2 reconstructed snapshot | New source choices and clock limits for one completed diagnostic |
| H4 amendment dated 2026-10-24 | Actual-fill, causal-money, and fixed-terminal contract for the new H4 study |
| C1 candidate | Unregistered design candidate; no dataset admission |

Each study uses data under its own source and use-time contract. H4, H5, and C1 require separate admission even for sources accepted by H1/H2. Permission to carry a mark for two specified minutes applies only to those intervals. Public contracts record the missing settlement mark, archive ReceivedTs limits, and incomplete search history. The holdout remains closed from `2025-10-01 00:00 UTC`. Access and execution require separate approval after documentation and source checksum review. [Read path](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/research-read-path.md) · [H1/H2 contract](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/docs/data/h1-h2-reconstructed-snapshot.md) · [H4 amendment](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/prereg/2026-10-24-h4-causal-execution-amendment.md) · [C1 status](https://github.com/KimSeogyu/parangsae/blob/2f7b2afeefc0a2d121a0b4589324e364fb0e9dc8/research/candidates/positive-funding-carry.md)

Next: [Signals and strategy interfaces](https://github.com/KimSeogyu/parangsae/wiki/Signals%E2%80%90and%E2%80%90Strategies-English).
