# Benchmarks

Use the [benchmark report in the repository](https://github.com/GoyGram/GoyGram/blob/main/benchmarks/README.md) for workload definitions, charts, versions and raw data. The report labels the release tested in each run. Historical numbers describe the release shown in the report, not GoyGram 1.0.0.

The workloads answer different questions:

- **Fresh MTProto:** open a new connection, negotiate a key, and verify the first reply. Compare the network/protocol interval separately from full process startup.
- **Established MTProto:** compare verified RPC throughput and tail latency on a live connection.
- **Bot API:** compare HTTP requests against a local endpoint with the same expected replies.
- **HTML, TL and crypto:** measure specific components. These times do not predict end-to-end Telegram responsiveness.

Start with the report’s [reproduction instructions](https://github.com/GoyGram/GoyGram/blob/main/benchmarks/README.md#reproduce). Keep the tested wheel, machine, fixture delay and failure counts with any numbers you quote. A loopback fixture does not measure public Telegram latency or rate limits.
