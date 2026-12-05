# Durable importer verification · 5 December 2026

This is a synthetic reliability demonstration, not a live Gemini accuracy/cost benchmark or a sustained throughput result.

Run: `python3 benchmarks/imports.py demo --build`. Project `farewise-import-benchmark` uses its own database, internal fake upstreams, two API replicas behind HAProxy and two importer workers. No private environment files or real fare/video data are loaded. Both API instance identities served requests.

| Check | Observed result |
| --- | --- |
| Accept a generated nine-second video while workers are stopped | HTTP 202 in 0.007 seconds on this local run; persisted queued job |
| Restart both APIs before starting workers | Job survived and completed |
| Decode video | Nine sampled frames → three candidates at 2, 5 and 8 seconds; zero Gemini calls |
| Read one selected frame and replay its request | Same completed job/result; no second Gemini call |
| Read eight distinct uncached extraction jobs | Maximum four simultaneous fake Gemini requests across both workers |
| Kill the owning worker with SIGKILL during an extraction | Remaining worker reclaimed after the production 90-second lease; completed on attempt two |
| Malformed media | Failed job with a sanitized error |
| Observation table after the demonstration | Zero fares; workers never auto-confirm observations |

The seven-millisecond acceptance measurement applies only to this tiny local generated fixture and excludes processing; it is not a latency promise for 64 MiB uploads. A lost worker can repeat a model request before checkpointing, so processing is at least once.

Additional checks passed: backend race tests/static analysis; nine Python setup tests; 72 frontend tests, type checks and production build; schema-isolated PostgreSQL tests for queue deduplication, UTC/SGT-equivalent timestamp identity, admission limits, shared cooldown, retry bounds, lease fencing, source descriptors, cancellation/expiry and observation source uniqueness. Prometheus configuration validation and private worker metric checks passed.

A separate browser test recovered a completed import, rejected identical endpoints, accepted a corrected map pin, saved one fake SGD 37.50 fare with one finalisation, displayed it on the dashboard, and hid that saved product after refresh/recovery. This test used only the isolated synthetic database. The chat helper also prepared the same video without a model call and queued one explicitly selected image to fake Gemini, writing private review files without saving fares.

The configured app was checked separately using only a generated video: HTTP 202 → worker decode → three review frames, then explicit discard. No live Gemini request or fare write occurred. The configured API has no Gemini key, the worker has its configured key, both preserve the read-only renewed OneMap token mount, and all app services are healthy.

Detailed reproduction, limits and retention: [video import guide](../video-import.md).
