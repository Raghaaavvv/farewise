# Distributed tracing and timing

Farewise uses OpenTelemetry spans to explain comparisons and asynchronous imports. Prometheus measures aggregate timings for all operations, while Tempo retains sampled traces for individual investigations. These are operational measurements, not fare or model-accuracy metrics.

## Run and view

```bash
bash scripts/containers.sh up --monitoring
# Or the existing shared-traffic/two-API runtime:
bash scripts/scale.sh up 2 --monitoring
```

Open **http://localhost:13001/d/farewise-tracing** for timing metrics. Choose **Search traces** to list comparisons/import attempts, then click **Open trace** to open its waterfall. **Open by trace ID** also accepts a response trace ID directly. These dashboards work with the existing read-only Viewer permissions; Explore access is not required. Compare a ride, or upload/recover an import. The API returns its random trace ID in `X-Farewise-Trace`. A sampled import trace contains the API root, `import.enqueue`, `import.queue_wait`, `import.process` and its decode/extraction/enrichment children—even when the worker runs in another container after the API response has ended.

The trusted-local monitoring overlay records all traces by default so a single comparison can be inspected. Set `FAREWISE_TRACING_SAMPLE_RATIO=0.1` before startup for ten-percent **root** sampling; children inherit the parent's sampling decision. Direct processes default to 0.1 when an endpoint is supplied. Existing private settings can hold these options; never put credentials in trace attributes.

```bash
# Keep Prometheus metrics, disable span export explicitly.
FAREWISE_TRACING_ENDPOINT='' bash scripts/containers.sh up --monitoring
```

Tempo's ingestion/query ports remain inside the Docker network. The Grafana viewer remains loopback-only. Standalone processes can set `FAREWISE_TRACING_ENDPOINT` to an explicitly reachable HTTP(S) origin. It must have no credentials, path, query or fragment; the exporter appends `/v1/traces`. The ordinary API never exposes a trace-storage or metrics endpoint.

## Span boundaries

| Span | Meaning |
| --- | --- |
| Fixed registered HTTP route | Go API handler time, including response writing; excludes browser, Next.js, gateway and outside network time |
| `routing.lookup` | Route-cache caller, including hit/miss/coalescing/capacity outcome |
| `onemap.route`, `.search`, `.reverse` | Logical adapter work, including limiter waits and parsing |
| `onemap.wait` | Local concurrency/pacing/cooldown wait |
| `onemap.request` | Actual HTTP request, response reading and validation |
| `comparison.pricing` | Context and weighted simulated pricing composition |
| `comparison.providers`, `provider.evaluate` | Simulated provider evaluation, including concurrency-slot waits |
| `weather.lookup`, `weather.fetch` | Lookup caller versus actual uncached feed fetch |
| `gemini.extract`, `gemini.request` | Extraction overall versus actual model HTTP/response work |
| `import.enqueue` | Persisting/reusing a durable job, with producer context |
| `import.queue_wait` | Each attempt's eligibility-to-claim interval, rendered on its original timeline |
| `import.process` | Worker execution through checkpoint acknowledgement |
| `import.decode`, `import.extract` | Local video decoding or screenshot draft construction |

HTTP server error status covers server failures, cancellation and panic; client-error HTTP codes remain visible as status attributes.

These spans nest and can overlap. **Do not add parent and child durations**, and do not add independent percentile values. A cache hit can have a lookup span with no actual upstream request. A coalesced caller joins another caller's shared work; its cache outcome records that fact, while the original flight retains its producer lineage. Public upstreams receive no trace headers, so their internal server processing is not visible. Independent background traffic collection is not attached to a comparison that simply reads a snapshot.

## Relevant metrics

| Prometheus metric | Meaning |
| --- | --- |
| `farewise_http_request_duration_seconds` | Existing API handler histogram by fixed route/method/status |
| `farewise_operation_duration_seconds{operation,outcome}` | Stage/caller wall time; success/error/canceled/deadline |
| `farewise_import_queue_wait_seconds{kind}` | Per-attempt eligible wait; excludes scheduled backoff and the previous running lease |
| `farewise_import_turnaround_seconds{kind,outcome}` | Admission to successful/final-failed checkpoint, including waits/retries |
| `farewise_import_attempts_total{kind,outcome}` | Observed attempt outcomes: succeeded, retry, failed, lost_lease, released, checkpoint_error |
| `farewise_tracing_enabled` | Exporter configured for that process |
| `farewise_trace_spans_exported_total` | Spans handed successfully to the OTLP endpoint; not a guarantee of indefinite storage |
| `farewise_trace_export_failures_total` | Failed export batches; delivery is best-effort |

Histogram/counter events are per process: sum compatible buckets/rates across replicas before computing percentiles. Existing `farewise_import_jobs` and worker-heartbeat counts are shared database gauges and still aggregate with **max**, not sum. Metrics include unsampled operations. A killed process cannot emit its final duration/outcome, so attempt counters do not count every possible database transition.

Queue eligibility begins at admission for an initial attempt, at its scheduled retry availability for a retry, at lease expiry after a crash, or at release time after a graceful stop. This prevents counting earlier processing twice as queue wait. `import.process` includes draft enrichment and checkpoint work, so it normally exceeds `gemini.request`. Turnaround includes all queueing and prior attempts; transient/released attempts are not counted as terminal turnaround samples.

## Privacy, limits and failure behaviour

Spans contain only fixed operation/route patterns, bounded provider/cache/job-kind/outcome classifications, status/attempt integers and random trace/span IDs. No coordinates, endpoint names, user notes, observations/job IDs, hashes, image/video bytes, request URLs, raw errors or upstream bodies are recorded. HTTP reads only W3C `traceparent`; Baggage and TraceState are dropped. The SDK can merge ambient resource attributes, so the exporter filters resources again and retains only the explicitly configured service name.

Migration `004_import_tracing.sql` stores the original producer context on temporary jobs. This field is private, is excluded from fingerprints and public responses, survives retries/reclaims, and is cleared with media on discard/expiry. A duplicate enqueue keeps the original producer context instead of creating another extraction. Confirmed fares, immutable snapshots, money and revision semantics are unchanged.

Span export uses a nonblocking 512-span buffer, batches up to 64, a 250 ms flush interval, a two-second HTTP/export timeout, no exporter retries, and a three-second shutdown budget. It cannot block user work waiting for Tempo. Buffer saturation, outages, process death and shutdown can lose spans; tracing is not durable job state. Export failures are measured without logging raw exporter errors.

Pinned Tempo 3.1.1 runs monolithically without Kafka, with 24-hour retention, bounded ingestion/live memory/trace size and a private persistent volume. Retention is time-based rather than a hard disk-byte cap. This remains a trusted-local, single-user setup, using the existing Grafana access boundary.

## Verification and measurement

```bash
bash scripts/check.sh
bash scripts/test-db.sh
python3 benchmarks/tracing.py demo --build --samples 100
python3 benchmarks/tracing.py stop
```

The benchmark uses only generated media, synthetic credentials, fake upstreams and a separate database in `farewise-tracing-benchmark`. Loopback viewers use API 18930, Tempo 19330, Prometheus 19390 and Grafana 13301, avoiding configured-app ports. Four matched fresh-process trials compare tracing disabled/enabled on a warmed route with identical metrics and request counts. A 20 ms pause between requests stays outside the latency measurement and keeps the bounded trace store below its ingestion limit. The benchmark checks zero export failures before deliberately stopping Tempo. A separate uncached-route/import phase verifies full trace linkage, privacy sentinels, replay without a model call, all dashboard queries and continued comparison success during a Tempo outage. No observations are saved. Results are written under ignored `benchmarks/results/tracing/`; reviewed measurements are in [the evidence report](benchmarks/tracing.md).

References: [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/getting-started/), [context propagation](https://opentelemetry.io/docs/concepts/context-propagation/), [Tempo configuration](https://grafana.com/docs/tempo/latest/configuration/).
