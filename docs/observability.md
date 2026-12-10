# Farewise API observability

The initial metrics phase added API request metrics, comparison quality, route-cache caller outcomes, Go process measurements, Prometheus and a provisioned Grafana dashboard. The current monitoring overlay also includes import-worker metrics, OpenTelemetry/Tempo traces and comparison/import stage timings; see [the tracing guide](tracing.md). Fares remain simulated. Alert rules, notifications, browser/proxy spans, collector freshness metrics and detailed database timings remain follow-up work.

## Open the isolated demonstration

Start Docker Desktop, then run from the project root:

```bash
python3 benchmarks/observability.py demo --build
```

The helper builds the real API/collector binaries, HAProxy, Prometheus and Grafana under the separate `farewise-observability-benchmark` Compose project. It uses two API replicas and local simulated upstreams, synthetic credentials, a separate synthetic PostgreSQL volume and generated public-shape fixtures. It never loads `backend/.env`, `backend/db.env`, personal images or real observations. The frontend is not built or needed for this API-level check. No observations are written by the workload.

Open:

- Grafana: <http://localhost:13001/d/farewise-api>
- Prometheus: <http://localhost:19090>

Both viewers bind only to host loopback. Grafana provides anonymous **Viewer** access to this local operational dashboard, with login/signup disabled and no default admin created. Provisioned configuration is read-only. Add authenticated access and review network exposure before changing these bindings. The synthetic application's default network is internal; only monitoring services additionally join a bridge needed for loopback viewer ports. APIs, collector, database and simulated upstreams have no internet-facing route through that bridge.

The script seeds the histograms, waits for a baseline scrape, then sends complete/partial comparisons, validation errors, concurrent identical routes and a forced upstream routing failure. It checks aggregate counter deltas, both directly scraped replicas, cache hits/coalescing, a usable histogram percentile, the provisioned dashboard and every panel's query. It also checks metrics are unavailable on the application port. Aggregate evidence is written to ignored `benchmarks/results/observability/report.json`.

See [the recorded verification](benchmarks/observability.md) for measured results. This is functional evidence, not a capacity benchmark or real provider accuracy measurement. The percentile window includes histogram warm-up. Scrapes occur every five seconds and graphs need multiple samples; short or idle windows can correctly show **No data**. Use the time picker to revisit the workload after it has finished.

Other commands:

```bash
python3 benchmarks/observability.py up --build
python3 benchmarks/observability.py status
python3 benchmarks/observability.py stop
```

Stopping preserves only this project's synthetic database and monitoring volumes. Nothing deletes or resets your notebook. Prometheus retains at most seven days or approximately 512 MB of time-series blocks; WAL/head data can temporarily exceed that block budget. The container has a 512 MiB memory limit. Grafana also has a 512 MiB memory limit. A monitoring outage does not sit on the comparison request path.

## Monitor the configured local application

The synthetic demo only monitors its own generated requests. Comparisons made in your regular app will not appear there. Stop the demo before switching the viewers to your configured application:

```bash
python3 benchmarks/observability.py stop
bash scripts/containers.sh up --monitoring
```

Use the regular app at <http://localhost:13000> and Grafana at <http://localhost:13001/d/farewise-api>. This monitors the configured API and uses separate monitoring volumes from the demo. `--search` can be combined with `--monitoring`. Use the same monitoring flag with `status` or `stop` to include the viewers. Allow roughly 5–10 seconds for scraping and dashboard refresh; rates and percentiles require multiple samples. Earlier comparisons made while metrics were disabled cannot be recovered.

Alternatively, use the existing scaled runtime with the optional overlay:

```bash
bash scripts/scale.sh up 2 --monitoring
bash scripts/scale.sh status 2 --monitoring
bash scripts/scale.sh stop 2 --monitoring
```

This configured runtime uses your existing notebook and upstream configuration. Run fault injection and synthetic loads only in the isolated demonstration. The application is at <http://localhost:13800>; monitoring viewers use the ports above. Stop the isolated stack before starting configured monitoring, because those viewer ports are intentionally the same. The normal scale command without `--monitoring` retains its existing behavior.

The overlay also works after `compose.app.yaml` for a single API. `compose.app.yaml` sets `FAREWISE_METRICS_ADDR=0.0.0.0:9091` internally without publishing that port, so normal API recreations keep collection enabled even when no viewer overlay is specified. Prometheus discovers every API address through Docker DNS instead of scraping HAProxy. Each process has its own registry; Prometheus adds `job` and target `instance` labels. Aggregate rates sum those process series; aggregate percentiles combine histogram buckets before calculating the quantile.

For direct process development, optionally set:

```text
FAREWISE_METRICS_ADDR=127.0.0.1:9091
```

For direct process startup without that setting, the metrics listener and instrumentation are disabled. The server binds synchronously so an occupied/invalid enabled address fails startup with a sanitized error. The separate listener has bounded reads, writes and scrape concurrency, and shuts down with the process. Neither `/metrics` nor `/api/metrics` is registered on the ordinary API/Next.js/gateway path. The management listener serves no application endpoints.

## Metric meanings

| Metric | Meaning |
| --- | --- |
| `farewise_http_requests_total` | Handler completions by fixed registered route, bounded method and response code |
| `farewise_http_request_duration_seconds` | Handler duration histogram, including waits and writes; excludes browser, Next.js, gateway and network time outside the API |
| `farewise_http_requests_in_flight` | Current API handlers; excludes metrics scrapes |
| `farewise_http_canceled_requests_total` | Handlers finishing with a canceled or expired parent request context |
| `farewise_comparisons_total` | Provider-stage calculation outcomes: complete, partial, unavailable |
| `farewise_route_cache_lookups_total` | Route caller outcomes: hit, miss, coalesced, capacity |
| `process_*`, `go_*` | Standard process/Go collectors, including RSS, CPU seconds and goroutines |

HTTP completions are not proof that a client received the response. In particular, a handler returning on cancellation without writing headers has the HTTP library's default 200 status in instrumentation; the cancellation counter distinguishes that case. Panics propagate to the existing HTTP server handling, while the active-request gauge is released. The standard HTTP completion/duration wrappers do not treat an unwound panic as a completed response.

Comparison quality is recorded only when `/api/compare` reaches provider evaluation. Validation and routing failures appear in HTTP metrics instead. **Complete** requires all four primary simulated products for the selected vehicle size to have available status, a valid SGD fare and expiry after collection time. **Partial** means at least one primary has a usable available/partial fare but the full condition is unmet. **Unavailable** means none does. Premium siblings cannot substitute for a missing primary. This is calculation quality, not calibrated fare accuracy or proof of delivery. Observation capture references do not increment this comparison counter.

Route cache measurements count callers, not upstream HTTP requests. A coalesced caller joins an in-progress lookup. Misses include attempts that fail or cancel; capacity means the bounded flight admission rejected the caller. Approximate mode does not call this route cache. Hits never change route retention or traffic enrichment behavior.

The dashboard shows reachable scrape targets, a visible comparison-request counter since API restart, comparison throughput by replica, p95 latency, HTTP server errors, primary-result quality, cache outcomes, per-replica traffic/latency, active work, RSS, CPU usage in cores and goroutines. Reachability is not readiness or full availability; DNS-removed replicas disappear from discovery, so a decreasing replica count does not itself diagnose the cause. CPU/RSS are process measurements, not total container resource usage.

## Privacy and verification

Metrics have only fixed route patterns (including `{id}` placeholders), bounded method/status values, bounded outcome categories and standard operational runtime labels. Unknown paths share `unmatched`; unknown methods share the Go client's bounded label. Coordinates, labels, query strings, user notes, observation IDs, tokens, image content, raw upstream messages, route keys and request IDs never become metric attributes. Scraping does not invoke upstream APIs or read observations.

Relevant checks:

```bash
# From backend/
go test -race ./internal/observability ./internal/api ./internal/routing

# From the project root
bash scripts/check.sh
python3 benchmarks/observability.py demo --build
```

CI runs the same isolated monitoring demonstration and stops only its own project afterward. The Prometheus configuration is also checked with `promtool`; Grafana provisions its data source/dashboard from read-only files. Images are pinned by version and digest. The Prometheus Go client is pinned to a Go-1.25-compatible release so the existing container toolchain remains supported.

References: [Prometheus Go client](https://pkg.go.dev/github.com/prometheus/client_golang/prometheus/promhttp), [Prometheus DNS discovery](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#dns_sd_config), [Grafana file provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/).

## Distributed tracing and operation timings

The monitoring overlay now includes private Tempo and Grafana trace exploration. Comparisons and asynchronous imports have correlated operational spans; operation/queue/turnaround histograms remain independent of trace sampling. See [tracing setup, privacy and metric semantics](tracing.md) and [measured synthetic results](benchmarks/tracing.md).
