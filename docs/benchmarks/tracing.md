# Distributed tracing measurements · 10 December 2026

Measured with `python3 benchmarks/tracing.py demo --build --samples 100` (then repeated with the same reviewed images and controlled pacing). The named project `farewise-tracing-benchmark` has two API replicas behind HAProxy, two importer workers, private Tempo and fake upstreams. No real credentials, screenshots, observations or live model calls were used. This is a small local reliability/timing experiment, not a sustained capacity or live-model benchmark.

## Timings

| Measurement | Median | p95 | Samples |
| --- | ---: | ---: | --- |
| Warm-cache comparison, tracing on | 3.729 ms | 5.323 ms | 200 requests |
| Different uncached routes | 359.803 ms | 361.096 ms | 4 requests |
| Eligible queue wait | 1650.917 ms | 3351.007 ms | 8 jobs |
| Worker processing | 1981.278 ms | 2376.111 ms | 8 jobs |
| Fake Gemini HTTP/response | 1203.251 ms | 1205.562 ms | 8 jobs |
| Import admission to checkpoint | 3754.516 ms | 5351.136 ms | 8 jobs |

The eight-image batch completed in **5.711 seconds**. Fake Gemini was deliberately configured to delay each response by 1.2 seconds. Worker time also includes address/weather enrichment and checkpointing. Queue wait measures each attempt's eligibility-to-claim interval. The import p95 values interpolate only eight samples and should not be treated as stable production percentiles. Parent and child span durations overlap; percentile values cannot be added.

## Tracing cost

Four matched fresh-process trials alternated off/on, with 100 requests per trial: **200 requests per state**. Each used the same warmed route, weather/quote caches, metrics and sequential workload. Requests had 20 ms spacing outside the latency measurement to avoid saturating the deliberately bounded trace store. Tracing on sampled/exported every span.

| State | Mean | Median | p95 |
| --- | ---: | ---: | ---: |
| Disabled | 4.097 ms | 3.650 ms | 5.991 ms |
| Enabled | 3.920 ms | 3.729 ms | 5.323 ms |

The observed mean difference was **-0.177 ms**. This run could not resolve a latency increase above local scheduling/network noise; the negative difference is **not evidence of a speed improvement or zero overhead**. These figures include the client, gateway and network; stage timings above come from server spans, while terminal turnaround uses database timestamps.

## Reliability and privacy evidence

- **13 inspected traces**: four comparisons, one video preparation, eight selected-image extractions.
- Async traces contain API producer and worker consumer services, with the consumer linked to the persisted producer context. Trace propagation does not inherit the submitting HTTP request's cancellation lifetime.
- Completed extraction replay reused its checkpoint and made no second model call.
- **Zero export failures before fault injection** in the final current API/worker instances; exporter metrics had a fresh Prometheus scrape. Exported-span counts are endpoint handoffs, not an indefinite storage guarantee.
- Comparison requests continued succeeding while Tempo was stopped, then Tempo recovered.
- All seven provisioned Prometheus panel queries were accepted, and queue/operation timing series were present.
- Browser verification confirmed Viewer-compatible trace search → Open trace → rendered waterfall. The trace dashboards remain noneditable/nonsavable; no Explore or Editor permissions were granted.
- Private sentinels, raw routes/coordinates, job IDs, request bodies, Baggage and TraceState were absent from inspected traces.
- A separate real-OTLP regression test injects private `OTEL_RESOURCE_ATTRIBUTES`/`OTEL_SERVICE_NAME`; the exporter removes them and emits only its configured service name.
- Schema-isolated PostgreSQL tests verify persisted context, dedup identity, original-context replay, discard purge, and fresh eligibility windows after lease expiry/graceful release. Stale releases cannot emit false success.
- No fare observations were written. Existing cents, immutable snapshots, revision checks and upstream quotas remain unchanged.

Independent review found and resolved ambient SDK resource leakage and double-counted recovery wait, and checked the checkpoint-error/lease-loss distinction. Backend race/static checks, full project checks and schema-isolated database tests passed. Local checks do not claim remote CI execution.

## Reproduce and inspect

```bash
python3 benchmarks/tracing.py demo --build --samples 100
# Test Grafana: http://localhost:13301/d/farewise-tracing
python3 benchmarks/tracing.py stop
```

The ignored raw report is `benchmarks/results/tracing/report.json`. Configured-app viewers use separate ports/volumes; the ordinary dashboard is **http://localhost:13001/d/farewise-tracing**. See [setup, metric meanings, retention and limitations](../tracing.md).
