# Shared traffic collector and API scaling

The scalable mode runs one LTA traffic collector and a configurable number of identical APIs behind HAProxy. A separate disposable Redis service distributes complete public-road speed snapshots. Each API retains a local immutable copy, so comparisons perform traffic matching without a Redis or LTA request on their critical path.

```mermaid
flowchart TD
    Browser --> NextJS[Production Next.js proxy]
    NextJS --> HAProxy
    HAProxy --> API1[API replica 1]
    HAProxy --> API2[API replica 2 to N]
    LTA[LTA or simulated feed] --> Collector[One collector]
    Collector --> TrafficRedis[Dedicated traffic Redis]
    TrafficRedis --> API1
    TrafficRedis --> API2
    API1 --> Quotes[Existing quote Redis]
    API2 --> Quotes
    API1 --> DB[Shared PostgreSQL]
    API2 --> DB
```

## Try the isolated demonstration

Start Docker Desktop, then run:

```bash
python3 benchmarks/scale.py demo --build --duration 15s --clients 5,20
python3 benchmarks/scale.py stop
```

This builds the production frontend, APIs, collector and local upstream substitute. Its network is internal-only; no host ports, private environment files, real API keys or real observations are used. PostgreSQL uses a separate synthetic volume, preserved on stop. The demonstration takes several minutes because it waits for the original traffic snapshot expiry rather than changing production freshness rules.

The repeatable checks prove:

1. Two separate API processes consume the same snapshot version and timestamps.
2. The frontend/load balancer sends requests to both processes.
3. After one API stops and health checks converge, the surviving API serves comparisons.
4. Both APIs keep fresh local traffic during a Redis outage, and converge on a new version after recovery.
5. One-versus-two-replica benchmarks with the collector stopped cause zero additional LTA requests.
6. Both APIs stop applying expired data, return explicit OneMap baseline time, and recover after collection restarts.

Raw k6 summaries and integration evidence are written to ignored `benchmarks/results/shared-traffic/`. The [recorded measurement](benchmarks/shared-traffic.md) and accompanying aggregate JSON are suitable portfolio evidence. CI runs the same demonstration at a smaller load, including real expiry.

To inspect a running synthetic stack without running all failure probes:

```bash
python3 benchmarks/scale.py up --build --replicas 2
python3 benchmarks/scale.py status
python3 benchmarks/scale.py stop
```

## Run against your configured local integrations

Prepare the existing database and configure OneMap/LTA in private `backend/.env`, then:

```bash
bash scripts/scale.sh up 2
bash scripts/scale.sh status
bash scripts/scale.sh stop
```

Open **http://localhost:13800**. The gateway is also available at **http://localhost:18880**. These ports are loopback-only. The collector and traffic Redis have no host ports. This mode shares your existing observation database; the synthetic demonstration above is the appropriate place for failure injection and load tests. Use either the normal container configuration or the scaled configuration for the `farewise` project, rather than managing both configurations concurrently.

The collector receives only the LTA integration settings it needs; API containers explicitly clear `LTA_ACCOUNT_KEY`. API replicas use `FAREWISE_TRAFFIC_PROVIDER=shared` and `FAREWISE_TRAFFIC_REDIS_URL`. For ordinary development, `lta` preserves the existing embedded worker and `off` disables traffic. Direct process startup can run `go run ./cmd/traffic-collector` alongside APIs configured for shared mode.

## Freshness, consistency and resource bounds

The existing collector still validates paginated responses under its shared pacing, concurrency, retry and collection budgets. Only a complete valid collection is published. Metadata, compressed payload and absolute expiry are replaced atomically. Older publications cannot roll the shared store backwards. Failed refreshes preserve the previous snapshot until its original expiry.

Snapshots expire after at most five minutes from collection, or when their oldest retained observation reaches ten minutes, whichever comes first. Hits, polling, API restarts and failed collection never renew that expiry. The background collector starts refreshing before expiry, while readers check versions every two seconds. Replicas may briefly hold different versions during propagation; the check waits for convergence rather than claiming instantaneous consistency.

The snapshot envelope includes a schema version, SHA-256 content version, observed/fetched/expiry timestamps and road-link count. Readers validate timestamps, digest, duplicate IDs, coordinate/speed bounds and size limits: 150,000 links, 32 MiB uncompressed and 8 MiB compressed. Only public road data is shared. User routes and credentials never enter the snapshot store. Redis is non-persistent with a 128 MiB no-eviction budget and a 256 MiB container limit, separate from the quote cache.

`GET /api/traffic/status` exposes replica identity, snapshot version, timestamps, counts, freshness and synchronization health. `X-Farewise-Instance` identifies the API serving each response. Liveness remains healthy when traffic is missing, since comparisons can still use the explicitly labelled baseline.

HAProxy uses Docker DNS discovery for up to 16 replicas, round-robin distribution and active API health checks. Its configuration follows the [official DNS discovery guidance](https://www.haproxy.com/documentation/haproxy-configuration-tutorials/proxying-essentials/dns-resolution/). Replica count is configurable; the template's 16 slots are a local demonstration bound. The gateway performs no automatic retries, avoiding mutation replay. Health detection takes time and a request already assigned to a failing replica can fail; failover is measured after convergence.

## What this demonstrates

This demonstrates horizontal API scaling, separating collection from request serving, atomic shared state publication, bounded eventual consistency, freshness enforcement, graceful degradation and reproducible failure tests.

Each measured API replica gets one CPU and 512 MiB. Two replicas therefore have twice the aggregate API allocation; the frontend remains limited to one CPU. More replicas need not improve throughput when the frontend or another shared dependency is saturated. Measurements report actual results rather than promising linear speedups.

The collector, traffic Redis, gateway and database each remain single instances. This phase demonstrates API failover, rather than full-stack high availability. OneMap caches/limiters remain process-local; shared account-wide routing quota coordination and collector/store failover are separate future improvements. Fares remain simulated and no bookings or live ride-provider requests are introduced.

## Optional monitoring

Add `--monitoring` to the scale helper, for example `bash scripts/scale.sh up 2 --monitoring`. This applies `compose.monitoring.yaml`, enables the APIs' unpublished internal metrics port, discovers every replica directly, and provisions Grafana at <http://localhost:13001/d/farewise-api> and Prometheus at <http://localhost:19090>. Use the same flag when stopping. The [observability guide](observability.md) explains metrics and provides `python3 benchmarks/observability.py demo --build` for a separate synthetic verification project. The overlay also enables private Tempo storage and API-to-worker distributed tracing; see [setup, sampling and timing semantics](tracing.md). Alerting remains follow-up work.
