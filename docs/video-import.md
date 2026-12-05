# Reviewed video import with durable workers

Normal Docker and `scripts/dev.sh` deployments use a **web–queue–worker** architecture. The API accepts an upload, commits a PostgreSQL job with its temporary input, and returns HTTP 202 with a job ID. Independent workers decode videos or ask Gemini to read selected images. The browser polls checkpoints and provides editable review cards. Workers never save observations.

```mermaid
flowchart LR
    C[Browser or chat helper] -->|Upload / job ID| A[Stateless API replicas]
    A --> Q[(PostgreSQL jobs and temporary media)]
    Q -->|Lease jobs| W[Independent import workers]
    W --> F[Local FFmpeg frame selection]
    W --> G[Gemini image extraction]
    W -->|Checkpoint result| Q
    C -->|Poll / recover| A
    C -->|Explicit reviewed save| O[Observation API]
    O --> D[(Immutable captures and confirmed fares)]
```

Gemini remains the image reader. The change moves model calls out of web requests; it does not replace the model. Two APIs and two workers are demonstrated, but their counts are independent. Workers compete for jobs, rather than all processing the same upload.

## Use the app

Start with `bash scripts/containers.sh up` and open **http://localhost:13000/observations**. Add `--monitoring` when wanted. Docker includes FFmpeg/ffprobe; native development needs them installed locally. The worker receives the existing private Gemini key/model configuration. The configured API has no Gemini key and never instantiates its client in queue mode.

1. Record routes yourself and hold settled fare lists for 3–5 seconds. Choose the recording and enter the **actual recording start in Singapore time**, independently of upload time or the phone's displayed clock.
2. **Find review frames** creates a decode job. No Gemini call occurs. Inspect the candidate frames; uncheck maps, keyboards and loading screens. Add missed views using the video player.
3. Choose at most twelve unread frames per batch and **Read selected frames with Gemini**. All selected frames are enqueued as uploads finish. Workers share the extraction limit. Completed siblings remain usable if another fails.
4. Review each provider, product, exact cents, promotion, addresses, timestamp, passengers and vehicle size. **Finalise and save** captures context and saves once. A failed save keeps its IDs, edits and successful capture; it does not call Gemini again.
5. After a refresh, use **Recover recent video imports** or **Recover recent screenshot imports**. Completed results are reused, accepted unfinished jobs continue, and already saved video products are hidden. Unsaved form corrections must be reviewed again after a reload.

**Stop waiting** stops browser polling, while accepted jobs continue. **Discard** cancels queued/running jobs, removes temporary media/results and cascades from a video to its frame jobs. Already confirmed fares remain. An upstream request already sent cannot be retracted. Until a worker notices cancellation, that call may finish; its late result cannot overwrite canceled state.

The four-screenshot pocket still controls which images are presented/submitted next in the browser. Its extra waiting files have not yet reached the server and are lost on reload. Accepted jobs are durable. These are separate queues with different responsibilities.

## Chat-assisted frame selection

The helper uses exactly the same API and queue. No private provider endpoints, automatic bookings or fare autosaves are involved.

```bash
# Writes candidate images privately; no Gemini call.
python3 scripts/import-video.py prepare /absolute/path/recording.mp4 --out exports/import-review

# After inspecting the images, read only selected zero-based indices.
python3 scripts/import-video.py read JOB_UUID --frames 0,2,4 \
  --recording-start '2026-12-04T18:30:00+08:00' --out exports/import-review

python3 scripts/import-video.py list
python3 scripts/import-video.py status JOB_UUID
python3 scripts/import-video.py wait JOB_UUID
python3 scripts/import-video.py retry JOB_UUID
python3 scripts/import-video.py discard JOB_UUID
```

Default API origin is `http://127.0.0.1:18080`; put `--base ORIGIN` before the action for another deployment. Printed IDs permit recovery after a lost response. `prepare --request-id UUID` replays the same upload safely. Matching content, parameters and source also deduplicate distinct request IDs during retention. Selected extraction drafts are saved as owner-only local JSON files, never printed to the terminal. The app can recover these jobs for review and finalisation. Helper output files are user-managed and **not** erased by server expiry; use an ignored private directory and delete them when finished.

## Queue and recovery contracts

- PostgreSQL stores queue state, media and results in one transaction. Redis remains a disposable quote cache. This avoids the dual-write failure of storing a job in a broker separately from its upload. Migration `003_import_jobs.sql` is forward-only.
- Claims serialize a short admission transaction and use `FOR UPDATE SKIP LOCKED`. Expensive work runs outside transactions. Global limits are **one decoder and four extraction jobs**, across all workers/API replicas, with at least 250 ms between extraction starts. These are app limits, not a statement of Google's approved quota. Workers default to two concurrent jobs each.
- A 90-second renewable lease fences every checkpoint. Renewals run every ten seconds; each processing attempt has a 65-second ceiling. A killed worker's lease expires and another worker can reclaim it. Graceful shutdown returns unfinished jobs without consuming an attempt.
- Transient/429 failures retry with bounded delay, up to three attempts. A shared database cooldown honors numeric Retry-After, with at least 60 seconds after 429 and a maximum one-hour delay. Permanent failures wait for explicit retry. Explicit retry resets the attempt budget on the same retained input.
- Processing is **at least once**. A crash after Gemini responds but before checkpoint commit can repeat a model call and incur another charge. Completed checkpoints are reused; lease fencing prevents stale workers from replacing them. Confirmed fares additionally have a unique `(import_job_id, import_fare_index)` constraint, alongside existing UUID/fingerprint save replay protection.
- Adding workers improves throughput only up to shared quota, CPU and database limits. It does not multiply Google's quota. OneMap search protection remains per process, so this change does not establish an account-wide OneMap allowance.

Scale workers independently, for example:

```bash
FAREWISE_IMPORT_WORKERS=2 bash scripts/containers.sh up
FAREWISE_IMPORT_WORKERS=2 bash scripts/scale.sh up 2 --monitoring
```

The regular monitoring overlay scrapes each worker's private port 8083. Grafana dashboard `/d/farewise-imports` shows queued/running/results/failures and recent worker heartbeats. These are **global shared gauges**: queries use `max`, never a sum across worker replicas. There are no private route/job IDs in metric labels. Counts are retained states, not cumulative completion counters.

## Bounds and privacy

The server retains temporary video/image inputs and worker results for **24 hours from admission**; frame jobs inherit the video's expiry. Reads and claims reject expired jobs immediately. Workers sweep expired payloads/results every 30 seconds while running; with all workers stopped, inaccessible bytes remain until cleanup resumes. Minimal expired/canceled tombstones are removed seven days after expiry. Explicit discard removes active payloads/results immediately. Confirmed observations keep their existing persistence. PostgreSQL backups/WAL can retain earlier media beyond logical deletion; existing backup policy applies. There is no new encryption or authentication layer: this remains a trusted-local, single-user app.

Admission is capped at **128 retained active jobs and 1 GiB reserved temporary data**. A video reserves 192 MiB until completion; an image reserves 8 MiB. Completed jobs account for actual payload/result size. Canceled/expired data releases capacity. Full queues reject additional uploads without evicting another import. PostgreSQL binary/JSON storage is a bounded prototype choice; large multi-user deployments should move media to object storage with explicit lifecycle rules and quota policies.

Video limits remain MP4/MOV/WebM, 64 MiB, five minutes, 4096 pixels per side and nine million pixels. FFmpeg samples one frame per second, scales within 1280 × 1600, and caps 301 decoded frames, 48 MiB pipe output and 40 settled candidates. Decoding has its own 45-second deadline and private 0700/0600 temporary files, removed on normal/error/cancellation exits. SIGKILL cannot execute cleanup; container deletion clears its writable layer. No video is sent directly to Gemini. Screenshot inputs remain PNG/JPEG up to 6 MiB and 20 million pixels.

Filenames, coordinates, recognized text, hashes, raw bodies and images never enter logs/metrics. Queue errors are bounded sanitized summaries. Form edits/files in the browser retain the existing one-minute app-navigation cache; durable raw inputs/results are separate. LocalStorage/IndexedDB are not used for media.

## Accuracy and research boundaries

Visual stability is a heuristic, not fare recognition or local OCR. It can miss brief views and retain irrelevant screens. Inspect candidates and use manual selection. Each product fans out into a separate draft; repeated identical readings collapse only within consecutive named routes. Changed prices/promotions and returns after another route remain distinct. Missing endpoints never inherit an earlier route. Ranges/“from” prices stay null rather than becoming an exact observation.

Recording start plus approximate frame offset overrides image clocks **before** weather enrichment. Sampling contributes up to one second of uncertainty. Historical rainfall may be available; historical LTA traffic is not reconstructed. Immutable captures, alignment and training eligibility remain unchanged. No measured token saving or live Gemini recognition-accuracy claim is made.

## Verification

```bash
bash scripts/check.sh
bash scripts/test-db.sh
# Two APIs, two workers, fake Gemini and a separate synthetic database;
# includes actual worker SIGKILL and 90-second lease recovery.
python3 benchmarks/imports.py demo --build
python3 benchmarks/imports.py stop
# Legacy direct-mode decoder verification remains available.
python3 benchmarks/video.py demo --build
python3 benchmarks/video.py stop
```

The queue demo uses project `farewise-import-benchmark`, synthetic fixtures and no private environment files. The internal API/upstreams have no outbound internet route; a loopback gateway exposes port 18910. Its ignored report is `benchmarks/results/imports/report.json`. It verifies 202 acceptance with workers stopped, API restart durability, zero model calls during decoding, completed-result replay without another call, global extraction limits and worker-crash recovery. It writes no fare observations. PostgreSQL schema-isolated tests cover deduplication, conflicts, shared cooldown, lease fencing, retry limits, cancellation, expiry, admission and duplicate-source saves. Without `FAREWISE_IMPORT_QUEUE`, direct API mode remains for focused tests/legacy local setups; normal scripts enable the durable queue.

Measured local reliability evidence: [durable importer verification](benchmarks/durable-imports.md).
