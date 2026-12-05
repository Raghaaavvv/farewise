# Route cache and shared lookup measurement

Measured on 21 October 2026 against the isolated synthetic Docker stack. These results use the final LFU cache with fixed one-minute expiry. The shared OneMap policy remains two calls per second and two in flight; no verified upstream allowance was changed.

Each stage runs 15 seconds through the production Next.js proxy, with one in-flight request per client. The API, proxy, database and simulated upstream each have a one-CPU limit. Routes have a synthetic 50 ms upstream response delay. No real API credentials, provider calls or observations were used. See [the original baseline](baseline.md) and [environment, image IDs and aggregate measurements](route-cache.json). Source revision fields are null because this workspace is a source archive without Git metadata.

## Repeated exact endpoints

Setup warms one route before measurement. Each stage restarts the API and clears only its disposable benchmark quote cache. The upstream counts below include that setup request. The measurement fits within one route-cache lifetime; it does not measure expiry refresh under sustained traffic or prove capacity for diverse routes.

| Concurrent clients | Comparisons | Usable | Usable/s | p95 ms | Upstream route requests |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 4,359 | 100.0% | 283.3 | 5.0 | 1 |
| 5 | 4,603 | 100.0% | 299.1 | 58.7 | 1 |
| 20 | 4,913 | 100.0% | 319.0 | 114.5 | 1 |
| 50 | 3,264 | 100.0% | 211.1 | 429.9 | 1 |

All four stages met the target: at least 99% usable responses, less than 1% HTTP errors and p95 below two seconds. At 50 clients, the old repeated-route baseline had 9.2% usable responses and about 3,060 ms p95; this run had 100% usable responses and about 430 ms p95. This is a favourable repeated-route experiment, not a guarantee for 50 human users. Cold concurrent deduplication is verified separately by a test in which ten callers share one lookup.

## Distinct precise endpoints

Every measured comparison changes its full-precision destination coordinate, forcing both route- and quote-cache misses. Tiny differences remain distinct by design; there is no coordinate rounding. The route-count total includes warm-up and upstream work begun before cancellation.

| Concurrent clients | Comparisons | Usable | Usable/s | p95 ms | Upstream route requests |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 30 | 100.0% | 1.94 | 508.9 | 31 |
| 2 | 32 | 100.0% | 1.92 | 1736.4 | 33 |
| 5 | 36 | 94.4% | 1.95 | 3011.2 | 35 |

One and two clients met the target. Five clients did not: 94.4% of comparisons were usable and p95 reached the three-second routing deadline. Distinct-route throughput stays around two usable responses per second under the existing limiter. Batching exact matches would not remove this ceiling when requests have distinct endpoints.

## Verification and limits

- Controlled upstream-failure checks: 7 passed, 0 failed. These cover 429 cooldown, 503 propagation, routing timeout and HTTP cancellation, Gemini failure and subsequent comparison recovery.
- All backend tests passed with the race detector; Go static checks and nine Python setup/renewal tests passed.
- Route tests cover LFU versus recency, byte/entry bounds, frequency reset, fixed one-minute expiry, exact directional keys, independent result copies, shared caller cancellation, HTTP cancellation and flight capacity.
- HTTP tests prove comparison and observation capture reuse a baseline while traffic enrichment runs for each request.
- PostgreSQL integration tests were skipped by the Go suite because `TEST_DATABASE_URL` was unset. The frontend test/build suite was not run; frontend source was unchanged. The benchmark used the production frontend container.
- The one-minute TTL and bounded LFU policy are tested, but these short single-route stages do not compare LFU hit rates against other eviction policies. Longer mixed-route, expiry-crossing and fixed arrival-rate tests remain useful follow-up work.

## Reproduce

```bash
python3 benchmarks/run.py run --build --workload comparison-cached --routing onemap --clients 1,5,20,50 --duration 15s
# Preserve results/metadata before the next invocation overwrites metadata.json.
python3 benchmarks/run.py run --workload comparison-fresh --routing onemap --clients 1,2,5 --duration 15s
python3 benchmarks/run.py faults
python3 benchmarks/run.py stop
```
