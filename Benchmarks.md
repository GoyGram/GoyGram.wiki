# Benchmarks

Use the [benchmark report in the repository](https://github.com/GoyGram/GoyGram/blob/main/benchmarks/README.md) for workload definitions, charts, versions and raw data. The report labels the release tested in each run. Historical numbers describe the release shown in the report, not automatically the current release.

The workloads answer different questions:

- **Fresh MTProto:** open a new connection, negotiate a key, and verify the first reply. Compare the network/protocol interval separately from full process startup.
- **Established MTProto:** compare verified RPC throughput and tail latency on a live connection.
- **Bot API:** compare HTTP requests against a local endpoint with the same expected replies.
- **HTML, TL and crypto:** measure specific components. These times do not predict end-to-end Telegram responsiveness.

Start with the report’s [reproduction instructions](https://github.com/GoyGram/GoyGram/blob/main/benchmarks/README.md#reproduce). Keep the tested wheel, machine, fixture delay and failure counts with any numbers you quote. A loopback fixture does not measure public Telegram latency or rate limits.

## New in 2.0

[GoyGram 2.0.0: 129 scenario comparisons](https://github.com/GoyGram/GoyGram/blob/4327329b85d2e3814d50df5d6fc54cf6d589065f/benchmarks/native-v2/peers/COMPARISON.md). There are 112 paired observations and 17 cases without a numerical peer. The report separates SDK comparisons, standalone layer references and differing workflows. It is not a live Telegram test.
