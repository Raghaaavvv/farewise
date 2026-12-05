# Shared traffic collector: measured replica demonstration

Measured on 21 October 2026 using the isolated `farewise-scale-benchmark` project. All upstreams, credentials and comparison data were synthetic. The production Next.js proxy, HAProxy, Go APIs, collector, PostgreSQL and Redis services ran in containers on an internal-only network. No real observations or provider services were accessed.

## Shared snapshots and failure behaviour

All six integration checks passed:

- Two API replicas share one fresh version; comparisons cause no LTA downloads.
- Surviving API serves comparisons through the production frontend and load balancer.
- Both APIs retain fresh local traffic through Redis outage.
- Collector recovery publishes a new complete version consumed by both APIs.
- Both APIs stop applying traffic at original expiry and return explicit OneMap baseline.
- Both APIs recover fresh traffic after collector restart.

The initial API processes were `E76ZSUOMTYHG` and `3PN6YPTJP3E2`. Both reported 2,001 links and snapshot version `41aafe83dabf7fe14977f20a3603317504f49f3f0c37ceab764bb22f65179057`. Their observed, fetched and expiry timestamps matched. The report records both replicas again after a new publication and after actual expiry.

The collector was deliberately stopped during every load stage. LTA requests remained at 22 before and after each stage: zero additional LTA downloads despite adding a second API. That cumulative count includes collector starts/restarts used by the outage tests; it is not a claim that all collections need one HTTP request. The synthetic feed contains 2,001 paginated road links.

## One API versus two APIs

Each stage ran 15 seconds with one in-flight comparison per client. A usable comparison required all products to be healthy simulated quotes **and** fresh traffic to be applied. Per-process counters confirm both APIs served requests.

| API replicas | Concurrent clients | Comparisons | Usable | Usable/s | p95 ms | LTA requests added |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 5 | 4,378 | 100.0% | 291.3 | 60.0 | 0 |
| 1 | 20 | 4,511 | 100.0% | 300.0 | 120.7 | 0 |
| 2 | 5 | 6,867 | 100.0% | 455.1 | 43.3 | 0 |
| 2 | 20 | 8,487 | 100.0% | 552.4 | 82.8 | 0 |

At 20 concurrent clients, the two-replica run delivered about 1.84 times the useful throughput, with p95 decreasing from 120.7 ms to 82.8 ms. All four stages met the existing target of at least 99% usable responses, less than 1% HTTP errors and p95 below two seconds.

Each API has a one-CPU / 512 MiB limit. Two replicas therefore have twice the aggregate API allocation; this is not a fixed-total-CPU comparison. The frontend and database each have one CPU, the collector has one CPU, and HAProxy has 0.25 CPU. Traffic Redis has a 128 MiB no-eviction budget within a 256 MiB container. The collector is stopped during measurement, so these numbers demonstrate request-serving scaling with a shared snapshot rather than savings in collection CPU.

At two replicas / 20 clients, process request counts were:

- `E76ZSUOMTYHG`: 4,244 comparisons.
- `5YFX6AJEM6QY`: 4,243 comparisons.

## Freshness and recovery evidence

No production TTL was shortened. After the original snapshot expiry, both replicas reported stale status and returned explicit OneMap baseline time. The collector was restarted, and both replicas recovered fresh traffic. The gateway also routed comparisons to the surviving API after a stopped replica was detected. Requests during the health-detection window can still fail; mutations are never automatically replayed.

The Redis outage check verified fresh local copies remained usable, while diagnostics separately reported synchronization failure. Recovery published a new complete version. A restarted API was able to load that same shared snapshot without starting an LTA collector.

## Verification and practical limits

- `bash scripts/check.sh` passed: nine Python setup tests, all backend race tests, Go static analysis, 57 frontend tests, TypeScript checks and a production Next.js build.
- Focused tests cover corrupt/incomplete/stale snapshots, fixed expiry, unchanged-version metadata reads, regression protection, partial collection failure, store failure and shutdown cancellation. A synthetic 143,787-link snapshot passed serialization, shared storage and decoding limits.
- Dedicated PostgreSQL persistence integration tests require `TEST_DATABASE_URL` and were skipped by the Go suite. Both real API containers initialized and shared the separate synthetic PostgreSQL database in this demonstration.
- End-to-end load tests use a 2,001-link feed and repeated exact routes. The full-sized feed check validates transport/decoding separately; it does not benchmark full-feed geometry matching or real LTA latency.
- These are short local closed-loop runs, not human-user counts, production capacity or proof of linear scaling. Mixed routes, longer runs and a fixed arrival-rate workload remain useful follow-up measurements.
- OneMap route caches and quota policies remain process-local. The collector, traffic Redis, gateway and PostgreSQL are single instances; this phase proves API replica scaling/failover, not full-stack high availability.

[The aggregate JSON](shared-traffic.json) contains snapshot versions/timestamps, replica identities, per-stage measurements, upstream counters, image IDs and environment/resource allocations. Git revision/dirty-state fields are null because the workspace is a source archive without Git metadata. Raw k6 summaries remain in ignored `benchmarks/results/shared-traffic/`.

## Reproduce

```bash
python3 benchmarks/scale.py demo --build --duration 15s --clients 5,20
python3 benchmarks/scale.py stop
```

See [the scaling guide](../scaling.md) for the architecture, ordinary configured runtime and configurable replica count.
