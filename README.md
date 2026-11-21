# Sharkmer benchmark evidence

This companion to [Sharkmer](https://github.com/caseywdunn/sharkmer) records
performance, compatibility and reproducibility checks. Browse the reports and
protocols under [benchmarks/benchmark_results](benchmarks/benchmark_results/).
The dates and source revisions in those records identify the builds they assess.

Download the complete [historical results archive](https://github.com/caseywdunn/sharkmer-benchmarks/releases/tag/legacy-2026-11)
to recover all 1,538 result files tracked at Sharkmer commit
`7bd1ac34b4203162f1acd43060a1f40e937409af`. Compare the downloaded
archive with the SHA-256 checksum listed on that release. Extract it from the
root of a separate working directory to restore the original
`benchmarks/benchmark_results/` paths used in the reports and scripts.

The same release includes a Git bundle restricted to the two historical
results directories, `benchmarks/benchmark_results/` and
`benchmarks/results/`. Clone the bundle to recover earlier revisions of the
results. Its commit map records the original Sharkmer commit IDs.

[Final v4 local integration](benchmarks/benchmark_results/v4-final-integration-20261117/)
records the ten-input comparison with v3.2.1 and the thread and hasher checks.

Future runs should record the Sharkmer source revision, commands, dependency
versions, input accessions and checksums, and the checks that passed or failed.
Keep reports, protocols and scripts here. Archive large outputs as release
assets and record their checksums with the report.
