# Farewise container baseline

Recorded: 2026-10-21T08:20:40.251184+00:00. Each stage used 15s of constant concurrent clients, plus request drain time.

These are local synthetic observations, not production capacity or a number of human users. Each client holds at most one request in flight; screenshot clients wait 250 ms after admission rejection. Throughput includes the measured drain period.

Docker 29.8.2, aarch64, 8 VM CPUs, 3.82 GiB VM memory. API, frontend, database and mock each have a one-CPU limit; the generator has two CPUs. API/frontend/database memory limits are 512 MiB each.

All calls went through the production Next.js proxy to the Go API. The network was internal-only. No real credentials, provider calls or observation data were used. The separate benchmark database volume was preserved.

Fixtures: 50 ms route response, 800 ms Gemini response, 2,001 paginated traffic links, two synthetic area polygons and a 98,658-byte valid PNG. Search embeddings/full-size map datasets are excluded from this matrix; the real search image was smoke-tested separately with the prepared public index.

SLO: at least 99% usable responses, less than 1% HTTP errors, and request p95 below 2,000 ms. A comparison is usable only when every product is available, priced, fresh and all four simulated providers are present. HTTP 200 with partial results is a business failure in this test.

The all-response percentile includes fast errors. When most uploads are rejected, that percentile can be small even though successful uploads are slow; the separate success percentile and usable fraction must be read alongside it. Observation-write stages save fares against an already captured session, rather than repeating route capture for every write. The isolated database accumulates synthetic rows between stages.

| Routing | Workload | Clients | Requests | Requests/s | Usable/s | Usable | HTTP errors | All p95 ms | Success p95 ms | SLO |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| approximate | comparison-cached | 1 | 24,670 | 1608.31 | 1608.31 | 100.0% | 0.0% | 0.7 | 0.7 | Pass |
| approximate | comparison-cached | 2 | 42,953 | 2803.19 | 2803.19 | 100.0% | 0.0% | 0.9 | 0.9 | Pass |
| approximate | comparison-cached | 5 | 55,907 | 3645.89 | 3645.89 | 100.0% | 0.0% | 1.9 | 1.9 | Pass |
| approximate | comparison-cached | 20 | 56,141 | 3663.28 | 3663.28 | 100.0% | 0.0% | 10.7 | 10.7 | Pass |
| approximate | comparison-cached | 50 | 50,361 | 3281.82 | 3281.82 | 100.0% | 0.0% | 47.0 | 47.0 | Pass |
| onemap | comparison-cached | 1 | 31 | 1.98 | 1.98 | 100.0% | 0.0% | 517.0 | 517.0 | Pass |
| onemap | comparison-cached | 2 | 32 | 1.98 | 1.98 | 100.0% | 0.0% | 1727.9 | 1727.9 | Pass |
| onemap | comparison-cached | 5 | 36 | 2.04 | 1.75 | 86.1% | 13.9% | 3010.1 | 2546.4 | Exceeded |
| onemap | comparison-cached | 20 | 109 | 6.16 | 1.07 | 17.4% | 82.6% | 3023.2 | 2735.8 | Exceeded |
| onemap | comparison-cached | 50 | 260 | 14.67 | 1.35 | 9.2% | 90.8% | 3059.6 | 2695.2 | Exceeded |
| onemap | comparison-fresh | 1 | 30 | 1.94 | 1.94 | 100.0% | 0.0% | 512.1 | 512.1 | Pass |
| onemap | comparison-fresh | 2 | 31 | 1.94 | 1.94 | 100.0% | 0.0% | 1267.4 | 1267.4 | Pass |
| onemap | comparison-fresh | 5 | 35 | 2.00 | 1.94 | 97.1% | 2.9% | 3039.0 | 3039.0 | Exceeded |
| onemap | comparison-fresh | 20 | 108 | 5.99 | 1.94 | 32.4% | 67.6% | 3035.8 | 3047.6 | Exceeded |
| onemap | comparison-fresh | 50 | 259 | 14.41 | 1.95 | 13.5% | 86.5% | 3045.1 | 3035.8 | Exceeded |
| onemap | observation-write | 1 | 9,057 | 588.60 | 588.60 | 100.0% | 0.0% | 1.9 | 1.9 | Pass |
| onemap | observation-write | 2 | 16,398 | 1065.11 | 1065.11 | 100.0% | 0.0% | 2.1 | 2.1 | Pass |
| onemap | observation-write | 5 | 20,008 | 1300.09 | 1300.09 | 100.0% | 0.0% | 5.4 | 5.4 | Pass |
| onemap | observation-write | 20 | 18,217 | 1183.09 | 1183.09 | 100.0% | 0.0% | 45.9 | 45.9 | Pass |
| onemap | observation-write | 50 | 17,490 | 1132.00 | 1132.00 | 100.0% | 0.0% | 72.4 | 72.4 | Pass |
| onemap | screenshots | 1 | 12 | 0.74 | 0.74 | 100.0% | 0.0% | 1367.7 | 1367.7 | Pass |
| onemap | screenshots | 2 | 16 | 0.98 | 0.98 | 100.0% | 0.0% | 2521.9 | 2521.9 | Exceeded |
| onemap | screenshots | 5 | 76 | 4.34 | 0.97 | 22.4% | 77.6% | 4421.3 | 4639.6 | Exceeded |
| onemap | screenshots | 20 | 930 | 51.70 | 0.95 | 1.8% | 98.1% | 21.5 | 5046.3 | Exceeded |
| onemap | screenshots | 50 | 2,657 | 147.70 | 0.95 | 0.6% | 99.3% | 27.3 | 4541.4 | Exceeded |

## Highest tested concurrency meeting this SLO

- approximate / comparison-cached: 50 tested clients; 3281.82 usable responses/s, p95 47.0 ms.
- onemap / comparison-cached: 2 tested clients; 1.98 usable responses/s, p95 1727.9 ms.
- onemap / comparison-fresh: 2 tested clients; 1.94 usable responses/s, p95 1267.4 ms.
- onemap / observation-write: 50 tested clients; 1132.00 usable responses/s, p95 72.4 ms.
- onemap / screenshots: 1 tested client; 0.74 usable responses/s, p95 1367.7 ms.

A passing largest stage is a tested lower bound, not a discovered maximum. Small successful sample counts make tail percentiles noisy. Longer repeated stages and an open arrival-rate test are needed before making capacity guarantees.

## Sampled resource peaks

CPU 100% is approximately one core. Samples are coarse Docker snapshots, not continuous maxima. The generator's allocation is 200%.

| Routing / workload / clients | API CPU | Frontend CPU | Database CPU | Generator CPU | API memory | Frontend memory |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| approximate / comparison-cached / 1 | 31.5% | 64.2% | 1.5% | 45.1% | 9.863MiB | 58.19MiB |
| approximate / comparison-cached / 2 | 51.4% | 89.9% | 1.5% | 77.8% | 9.531MiB | 59.57MiB |
| approximate / comparison-cached / 5 | 69.8% | 106.3% | 1.6% | 101.9% | 8.992MiB | 57.08MiB |
| approximate / comparison-cached / 20 | 69.8% | 104.5% | 1.6% | 100.4% | 9.703MiB | 58.61MiB |
| approximate / comparison-cached / 50 | 66.4% | 105.8% | 2.2% | 92.8% | 10.75MiB | 72.78MiB |
| onemap / comparison-cached / 1 | 2.8% | 11.0% | 3.2% | 2.7% | 11.16MiB | 51.09MiB |
| onemap / comparison-cached / 2 | 3.4% | 8.8% | 4.2% | 3.5% | 13.92MiB | 50.66MiB |
| onemap / comparison-cached / 5 | 3.6% | 7.9% | 2.3% | 1.1% | 11.37MiB | 51.03MiB |
| onemap / comparison-cached / 20 | 3.1% | 7.3% | 5.0% | 2.2% | 11.73MiB | 51.38MiB |
| onemap / comparison-cached / 50 | 4.9% | 8.5% | 2.9% | 1.6% | 14.61MiB | 53.2MiB |
| onemap / comparison-fresh / 1 | 4.2% | 6.6% | 2.8% | 2.2% | 14.28MiB | 52.85MiB |
| onemap / comparison-fresh / 2 | 5.6% | 1.3% | 3.6% | 1.3% | 11.9MiB | 53.15MiB |
| onemap / comparison-fresh / 5 | 6.0% | 0.9% | 1.8% | 2.0% | 9.148MiB | 53.7MiB |
| onemap / comparison-fresh / 20 | 4.6% | 1.3% | 2.9% | 2.2% | 10.82MiB | 53.43MiB |
| onemap / comparison-fresh / 50 | 4.8% | 5.4% | 5.0% | 3.3% | 16.29MiB | 56.68MiB |
| onemap / observation-write / 1 | 35.6% | 22.2% | 32.8% | 22.4% | 11.56MiB | 61.55MiB |
| onemap / observation-write / 2 | 59.0% | 44.0% | 63.0% | 40.9% | 12.82MiB | 61.91MiB |
| onemap / observation-write / 5 | 84.5% | 56.4% | 106.9% | 59.3% | 11.91MiB | 62.21MiB |
| onemap / observation-write / 20 | 82.7% | 63.9% | 108.3% | 58.5% | 12.49MiB | 62.52MiB |
| onemap / observation-write / 50 | 83.1% | 73.3% | 105.0% | 62.3% | 15.12MiB | 62.45MiB |
| onemap / screenshots / 1 | 1.2% | 6.3% | 2.4% | 1.8% | 8.461MiB | 62.18MiB |
| onemap / screenshots / 2 | 2.5% | 7.4% | 2.9% | 2.1% | 10.83MiB | 63.16MiB |
| onemap / screenshots / 5 | 1.7% | 15.9% | 4.3% | 2.9% | 9.586MiB | 66.99MiB |
| onemap / screenshots / 20 | 4.5% | 18.6% | 3.2% | 8.2% | 10.98MiB | 71.2MiB |
| onemap / screenshots / 50 | 5.9% | 29.0% | 2.9% | 16.2% | 9.516MiB | 79.73MiB |

## Controlled failure checks

7 checks passed; 0 failed. Cases exercise 429 cooldown, upstream 503, routing timeout/cancellation, Gemini failure and comparison recovery. These expected failures are separate from the load matrix.

## Reproduce

```bash
python3 benchmarks/run.py run --build --duration 15s --clients 1,2,5,20,50
python3 benchmarks/run.py faults
python3 benchmarks/report.py
python3 benchmarks/run.py stop
```

See the accompanying JSON for image IDs, source commit/dirty state, per-stage resources and upstream request counts. Raw k6 logs remain in ignored benchmarks/results/.
