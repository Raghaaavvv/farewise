# Container and load-test guide

This setup packages the existing application and measures it against controlled local HTTP services. Fare providers remain the four in-process demo adapters. The separate upstream service simulates OneMap, LTA, NEA and Gemini; the application's real parsers, request limits, deadlines and cancellation still run.

## Run the application in containers

Start Docker Desktop, then run from the repository root:

```bash
bash scripts/containers.sh up
```

Open **http://localhost:13000**. This starts production Next.js, the Go API, PostgreSQL and Redis. It uses the existing private database settings and observation volume. The ordinary development command remains available. Container ports 13000 and 18080 avoid the development servers' ports; the existing database stays on 55432.

For the optional embedding/FAISS service, first prepare the public index using the existing `bash scripts/search.sh setup`, then run:

```bash
bash scripts/containers.sh up --search
```

The prepared index, model and area datasets are mounted read-only. The search image loads the prepared model offline. Without `--search`, the Go process can still use the mounted place corpus for lexical matching. The source checkout and host dependencies are not needed inside runtime images.

```bash
bash scripts/containers.sh status
bash scripts/containers.sh logs
bash scripts/containers.sh stop
```

Stopping application containers leaves PostgreSQL running and preserves observations. Tokens come from ignored `backend/.env` at container creation; rerun `up` after that file changes. The host's token-renewal scheduler is not installed inside the image, and host-only token-file paths are not mounted. Next.js rewrites embed the internal API target during the image build; changing that target requires rebuilding the frontend.

## Measure the isolated system

The benchmark uses a different Compose project and database volume. It does not load `backend/.env` or `backend/db.env`, mount real observations, use API credentials, or publish host ports. Its runtime network is internal-only. Docker needs internet access to download build dependencies and images before the experiment starts.

```mermaid
flowchart LR
    K[k6 concurrent HTTP clients] --> W[Production Next.js proxy]
    W --> A[Go API: existing validation and limits]
    A --> P[PostgreSQL: synthetic observations]
    A --> R[Redis: disposable quote cache]
    A --> U[Local HTTP substitutes: OneMap, LTA, NEA, Gemini]
    A --> D[Four simulated fare adapters]
```

Run the full matrix and create a report:

```bash
python3 benchmarks/run.py run --build --duration 15s --clients 1,2,5,20,50
python3 benchmarks/run.py faults
python3 benchmarks/report.py
python3 benchmarks/run.py stop
```

Python uses only its standard library. k6 runs in its own container. Current Docker Compose is required for the `!reset` and `!override` isolation rules. `--build` rebuilds changed images; subsequent measurements can omit it. `stop` stops only the benchmark project and preserves its separate synthetic database volume. No helper deletes volumes.

The five workload paths are:

| Workload | What it measures |
| --- | --- |
| OneMap + cached comparisons | One-minute baseline-route LFU cache plus current traffic enrichment and reuse of the same demo quote batch |
| OneMap + fresh comparisons | Different precise coordinates per request force both route- and quote-cache misses |
| Approximate + cached comparisons | The HTTP/proxy/cache path without external routing |
| Screenshot drafts | Valid PNG upload, simulated Gemini extraction, actual address resolution and weather matching; no confirmed observation is saved |
| Observation writes | Unique synthetic fares saved to PostgreSQL against a session captured before measurement |

Each client makes one request at a time. There is no think time except a 250 ms wait after a screenshot admission rejection. These are concurrent requests, not human-user counts. The API, frontend, database and mock have one-CPU limits; k6 has two. API, frontend and database each have a 512 MiB memory limit. The mock receives a 128 MiB limit and Redis has a 64 MB eviction budget. The full-size public address/land-use datasets and the 143k-link live LTA feed are excluded from this matrix.

The test checks **usable results**, rather than accepting every HTTP 200 as success. It also records successful-response latency separately from fast rejections, upstream request counts, and coarse CPU/memory samples. SLO thresholds are at least 99% usable responses, less than 1% HTTP errors and p95 below two seconds. Exceeding a threshold is recorded as a measurement; a broken test setup stops the controller. Controlled 429/503/timeout tests run separately and verify recovery.

For a targeted experiment:

```bash
python3 benchmarks/run.py run --workload comparison-fresh --routing onemap --clients 1,2,5 --duration 30s
python3 benchmarks/report.py --duration 30s --output benchmarks/results/experiment.md
```

Valid workload arguments are `comparison-cached`, `comparison-fresh`, `screenshots`, and `observation-write`. Reports include only stages from the latest completed invocation. Source archives without Git metadata record null commit/dirty-state fields instead of inventing a revision; image IDs still identify the built artifacts. Raw files under ignored `benchmarks/results/` are overwritten when the same stage is rerun; copy them elsewhere before repeating a run if you want to keep them. The committed baseline is a separate aggregate, not a log of private fares.

## What the first baseline shows

See [the measured baseline](../docs/benchmarks/baseline.md) and [its environment/results JSON](../docs/benchmarks/baseline.json). The 15-second stages tested 1, 2, 5, 20 and 50 clients:

- Routed comparisons sustained about two usable responses per second at two clients. Five clients exceeded the SLO. The existing shared two-per-second OneMap pace, plus its three-second queue/request deadline, dominates this path. That baseline predates the route cache and shared driving lookups. Routing happened before the quote cache, so Redis could not remove that bottleneck.
- The cached approximate path passed at 50 clients, about 3,282 usable responses/second with 47 ms p95. Sampled frontend CPU approached its one-core allocation. This is a lightweight synthetic cache workload, not live-route capacity.
- Screenshot drafts passed the latency SLO at one client. Two clients returned correct results but exceeded two-second p95; higher levels produced busy responses and location-lookup contention. Four upload slots do not imply four independent upstream search budgets.
- Fare saves passed at 50 clients, about 1,132 saves/second with 72 ms p95. PostgreSQL approached its one-core allocation. This excludes capturing a new route/traffic snapshot for each fare.

These observations identify where to investigate next: reduce redundant routing/search requests within an approved cache policy, separate screenshot work from interactive lookup contention, and compare resource allocations. Increasing a limiter without checking the real upstream quota would invalidate the experiment's safety assumptions. Longer repeated runs, representative images/full-size datasets, and fixed arrival-rate tests are needed before claiming production capacity.

CI builds the isolated stack, smoke-tests all five paths at one client for five seconds, and verifies the controlled failures. That job checks container integration; the local 25-stage run supplies the capacity baseline.

## Route-cache follow-up

The routing cache defaults to LFU with a fixed one-minute expiry; hits do not extend freshness. Identical concurrent route misses share one lookup before pacing, with no batching delay. Nearby but distinct endpoints deliberately remain cache misses. The repeated-route workload is therefore a favourable reuse case, while the fresh-route workload retains the real limiter ceiling. Fault probes use distinct precise endpoints so a preceding cached success cannot conceal an injected upstream failure.

See [the route-cache follow-up measurement](../docs/benchmarks/route-cache.md).

## Shared collector and multiple API replicas

Run the separate isolated scaling experiment:

```bash
python3 benchmarks/scale.py demo --build --duration 15s --clients 5,20
python3 benchmarks/scale.py stop
```

It uses project `farewise-scale-benchmark`, its own synthetic database volume, a dedicated non-persistent traffic Redis, one collector, production Next.js and HAProxy. It checks two readers consuming identical versions, failover after health-check convergence, Redis loss/recovery, actual snapshot expiry, baseline fallback and collector recovery. One-versus-two-replica measurements run while the collector is stopped; the upstream LTA count must remain unchanged. Every measured comparison must apply fresh traffic as well as return all healthy simulated products. Per-replica counters confirm that both APIs actually receive measured requests.

The demo waits for the original five-minute expiry and does not shorten production freshness settings. Replica count for an ordinary synthetic startup is configurable with `python3 benchmarks/scale.py up --replicas 2`; the local load-balancer template supports 1–16 replicas. Detailed setup is in [the scaling guide](../docs/scaling.md), and the committed [shared-traffic measurement](../docs/benchmarks/shared-traffic.md) explains results and limits. Raw reports live under ignored `benchmarks/results/shared-traffic/`.
