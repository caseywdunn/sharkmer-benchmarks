# Sharkmer v4 local integration, 2026-11-17

The final Linux checks passed all eleven local gates, including 625 Rust tests
per hasher, 225 Python tests, count and output compatibility, resource limits,
and publication recovery. The comparison with v3.2.1 used ten inputs and
preserved 287 sequence records. The geometric mean runtime was 0.739 times
the baseline. All per-input runtime and memory limits passed.

The independent thread and hasher matrix passed all 80 invocations across
both hashers and 1, 2, 4 and 8 threads. See the [gate results](verification.json),
[paired comparison audit](paired-v1-independent-verification.json) and
[matrix audit](matrix-independent.json) for the conditions and receipts.
These checks cover the recorded development build and tested inputs.
