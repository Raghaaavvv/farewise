# API observability verification

Verified on **28 October 2026** with `python3 benchmarks/observability.py demo --build` and a subsequent repeat of the same demonstration. This is a functional integration check, not a throughput/capacity benchmark.

The isolated `farewise-observability-benchmark` project ran two real API processes, HAProxy, the collector, synthetic upstreams, a separate PostgreSQL database, disposable Redis, Prometheus and Grafana. The Go API image retained its Go 1.25 toolchain. No real API key, image, observation record or database setting was loaded. The workload writes no observations.

| Check | Result |
| --- | --- |
| Current API targets discovered and scraped directly | 2 |
| Measured comparison HTTP handler completions | 19 |
| Complete provider-stage comparisons | 12 |
| Partial provider-stage comparisons | 4 |
| Unavailable provider-stage comparisons | 0 |
| Validation errors (HTTP 400) | 2 |
| Forced routing server error (HTTP 5xx) | 1 |
| Route-cache hits during measured workload | 12 |
| Coalesced route lookup callers | 3 |
| Provisioned Grafana panel queries validated | 12 |
| Metrics exposed on normal application/gateway port | No |

The demonstration checks exact counter deltas after a post-warm-up scrape from both replicas. Assertions exclude old target addresses and pre-process-start samples retained in Prometheus lookback after container/service restarts. A finite, positive p95 was obtained from the scraped histogram. The percentile uses a five-minute window including warm-up and any other traffic within that window, so it is not a benchmark claim for the 19-request workload alone. Current dashboard stat panels query instant values and do not carry forward the last non-null historical percentile into an idle window.

The browser rendered the provisioned read-only dashboard with both targets and per-replica graphs. Go race tests cover privacy-safe route labels, unknown paths/methods, canceled and panicking handlers, separate registries, startup/shutdown, classifier semantics and route-cache observers. Go static analysis, nine Python tests, 63 frontend tests and TypeScript checks passed. The existing Next.js 16.4.0 security reminder prevented the overall production-build command from completing successfully despite successful compilation and page generation; this observability change does not alter frontend code or dependencies.

This phase covers API-level HTTP behavior, comparison quality, route caching and Go process resources. Browser/Next.js/gateway spans, traffic freshness metrics, detailed upstream waits, alerts and distributed tracing remain follow-up work. See [the operating guide](../observability.md) for commands, scope, metric meanings, privacy boundaries and limitations. Raw aggregate output remains in ignored `benchmarks/results/observability/report.json`.
