# Farewise

[![CI](https://github.com/Raghaaavvv/farewise/actions/workflows/ci.yml/badge.svg)](https://github.com/Raghaaavvv/farewise/actions/workflows/ci.yml)

**A Singapore ride comparison prototype built with Go, Next.js and TypeScript.**

Farewise also supports personal fare research: manually log real observations or review drafts extracted from screenshots and selected video frames. PostgreSQL preserves confirmed fares and immutable trip snapshots, while independently scalable workers process recoverable imports.

Farewise started with a familiar problem: after landing at the airport, finding a ride home meant switching between Grab, Gojek, CDG Zig and Ryde to compare their prices. The intended app brings comparable ride options into one screen so a user can choose based on fare, pickup time and vehicle capacity.

The current prototype demonstrates the complete frontend-to-backend comparison flow using simulated providers. **Every fare, pickup estimate and availability result is invented. No provider servers are contacted, and the app cannot book rides.** A working comparison interface does not yet mean that live fare access has been solved.

![Farewise OneMap destination picker](docs/images/map-picker.png)

[View the iPhone map picker](docs/images/map-picker-iphone.png) · [View the LTA traffic estimate](docs/images/traffic-iphone.png) · [View the observation dashboard](docs/images/observations.png)

## Observation logger: get started

Install and start [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/), then from the project folder run:

```bash
bash scripts/db.sh up
bash scripts/dev.sh
```

The quickest path is to compare a trip on **http://localhost:3000**, then click **Log a real fare for this trip**. Farewise captures the selected trip and current route/traffic conditions and opens the logger with that snapshot loaded. Check the same trip in a provider app, then enter the provider, its exact product name and displayed price. The save time defaults to the current Singapore time; use **Set another time** if you checked the fare earlier. Weather, promotions, fees and notes are optional under **More details**. You can still start at **http://localhost:3000/observations** to capture a different trip manually. Farewise does not read prices from ride-provider apps; comparison fares remain simulated.

`db.sh up` creates owner-only, ignored `backend/db.env` with a generated local password, starts a PostgreSQL 17 container, binds it only to `127.0.0.1:55432`, waits for health, and preserves data in Docker's named `farewise_observation-data` volume. The backend automatically applies embedded, checksummed migrations under an advisory lock. Go 1.25+ is required by the pinned pgx driver. `dev.sh` starts the existing database when local database settings exist, starts an import worker with PostgreSQL queue mode, loads private backend settings and checks OneMap renewal if you installed it. Native video preparation also needs FFmpeg/ffprobe; the Docker images include them. Restart after changing Go code or runtime configuration.

## What works today

- Compare four configured demo providers: Grab, Gojek, CDG Zig and Ryde.
- Receive multiple products from one provider, with standard, premium, pool and taxi categories; filter categories without making another request.
- Display exact fares or min/max ranges, preserve useful partial data, and show each product's expiry independently.
- Search OneMap for either endpoint by building, road or postal code; select a result with its full coordinates.
- Use device GPS for pickup, or choose either endpoint on the map. Swap endpoints without losing their independent coordinate snapshots.
- Fetch Singapore driving distance and baseline travel time from OneMap when configured; otherwise explicitly show approximate distance with no invented driving time. Fares remain simulated in both modes.
- Optionally adjust driving time using fresh LTA Traffic Speed Bands, with route coverage, a heuristic time range, observation timestamps and explicit baseline fallbacks.
- Run a standalone traffic collector and multiple load-balanced API replicas consuming versioned Redis snapshots, with local reads and explicit stale-data fallback.
- Select one to six passengers and standard or six-seater vehicles. More than four passengers automatically selects a six-seater.
- Sort results by the lowest fare or soonest pickup.
- Explore everyday, busy-hour, rainy-day and provider-failure scenarios.
- See loading states, validation errors, retry controls, quote details and expiration notices.
- Keep healthy results visible when one provider is unavailable or times out.
- Protect each demo provider with a token bucket, a 30-second success cache, shared in-progress lookups and bounded retries.
- Reuse exact driving routes for up to one minute in a bounded in-memory LFU cache, sharing simultaneous identical lookups before OneMap pacing.
- Optionally share short-lived simulated quote batches between Go processes through Redis.
- Explain a versioned, untrained distance/time baseline and contextual weights for pickup land use, Singapore time/day, public holidays, configured CBD/nightlife vicinities and fresh nearby rainfall.
- Evaluate candidate weights offline against a named real provider/product, with a chronological session-based holdout.
- Bound provider evaluations across simultaneous comparisons, validate API responses at runtime, and emit structured provider logs.
- Optionally scrape each API replica with Prometheus and view API latency, comparison quality, routing cache outcomes and Go process resources in a provisioned Grafana dashboard.
- Trace comparison stages and queued imports across API/worker processes in private Tempo/Grafana, with queue-wait, processing, upstream and turnaround measurements.
- Use a responsive interface on desktop or iPhone.
- Capture immutable trip/traffic snapshots, enter real provider quotes or paid fares manually, correct observations with revision checks, inspect provider/weekday/time coverage, and export a CSV for research.
- Start a fare observation from the compared trip in one click, with optional detail fields and a save-time timestamp.
- Queue up to twenty screenshots in memory; four fill a pocket and process automatically into editable drafts, with one-step reviewed saves and per-image feedback.
- Import a short route-checking video with local frame selection, explicit recording time, selected-frame Gemini extraction and independent reviewed saves. See [video import](docs/video-import.md).
- Recover accepted screenshot/video imports after browser refresh or API restart through a durable PostgreSQL queue, renewable worker leases and retained results; every fare still requires review before saving.
- Scale import workers independently from APIs while enforcing shared extraction concurrency, pacing, retries and quota cooldowns; monitor queue states and worker heartbeats in Grafana.
- Reload atomically renewed OneMap tokens in running configured containers through a read-only token-directory mount.
- Match NEA rainfall to each reviewed fare's observation time at pickup and drop-off, with station distance, timestamps and explicit unknown values.

Prices are deterministic for the same route, vehicle and effective pricing context (time/day, applied weights and usable rainfall). Refreshing within the cache window reuses complete successful product batches and their original timestamps; cache entries expire after at most 30 seconds, or sooner when any product expires. Demo product lifetimes intentionally vary from 40 to 120 seconds. The rainy-day Gojek demo omits its pickup ETA to exercise partial data. All vehicles, tiers and service labels are illustrative, rather than verified provider products.

## Languages, frameworks and tools

| Technology | Role in the project |
| --- | --- |
| **Go** | Backend domain models, HTTP API, comparison service, concurrency and tests |
| **PostgreSQL 17 + pgx v5** | Immutable observation snapshots, revision-checked fares and a transactional import queue with temporary media, leased jobs and recoverable results |
| **Redis 8 + go-redis v9** | Disposable quote cache; optional separate traffic store for atomic, compressed, expiring public-road snapshots |
| **Docker Compose + HAProxy** | Packaged frontend/API/database, independently scalable API/import workers, traffic collector and isolated synthetic test stacks |
| **Go `net/http`** | Method-based routing, request decoding, response handling and server lifecycle; no external Go web framework |
| **Next.js 16.4** | React App Router frontend and a same-origin proxy to the Go API |
| **React** | Components, form state, asynchronous comparison state and interactive results |
| **TypeScript** | Typed requests, responses, locations, quotes and UI state |
| **HTML, CSS and SVG** | Semantic controls, responsive layouts, icons and a sourced journey-distance summary |
| **Leaflet 1.9.4** | Lazily loaded interactive OneMap pickup and destination picker with pan/zoom, draggable pins, keyboard selection and visible attribution |
| **Python 3** | Local OneMap setup/renewal helpers and optional CPU place embeddings; not a fare model |
| **FastEmbed + FAISS HNSW** | Optional local semantic place-name fallback, using public map records and OneMap address verification |
| **Gemini REST API** | Optional screenshot understanding into validated JSON drafts, with up to four concurrent calls to one configurable model |
| **FFmpeg / ffprobe** | Bounded local video decoding and candidate-frame selection before selected images are sent for extraction |
| **Prometheus + Grafana** | Private API/worker metrics, direct replica discovery and provisioned API/import dashboards |
| **OpenTelemetry + Tempo** | Sampled comparison and API-to-worker import traces via OTLP/HTTP, private trace storage and Viewer-compatible Grafana waterfalls |
| **NEA rainfall via data.gov.sg** | Historical five-minute station readings matched to reviewed coordinates and quote timestamps |
| **macOS Keychain + launchd** | Optional automatic OneMap token renewal without saving the account password in the repository |
| **OneMap REST API** | Token-backed place search and optional Singapore driving-route distance, baseline duration and backend-only encoded route geometry |
| **LTA DataMall API** | Optional paginated Traffic Speed Bands snapshots, cached in memory and matched to the chosen route |
| **pnpm** | Frontend dependency management and reproducible lockfile-based installs |
| **Prettier** | Frontend source formatting |
| **Go `testing` / `httptest` / miniredis** | Unit, fake HTTP-server and shared-cache tests |
| **GitHub Actions** | Automatic Go checks, TypeScript checks and production frontend builds |
| **VS Code** | Workspace, recommended extensions, run tasks and a Go debugging configuration |

Observation storage uses optional local PostgreSQL. There is no account/login system or live ride-provider integration. Next.js forwards requests; comparison logic and observation validation/storage live in Go. This single-user prototype is intended for a trusted local machine; add authentication and access controls before exposing observation endpoints publicly.

## Architecture and request pipeline

```mermaid
flowchart TD
    A[User selects a trip and clicks Compare rides] --> B[React form state]
    B --> C[TypeScript API client: POST /api/compare]
    C --> D[Next.js same-origin API proxy]
    D --> E[Go HTTP handler: decode and validate]
    E --> F[Validate independently selected endpoint coordinates]
    F --> Y{Routing configuration}
    Y -->|OneMap enabled| RCache[In-memory LFU route cache: up to one minute]
    RCache -->|Miss| RFlight[Share identical in-progress driving lookups]
    RFlight --> Z[One driving-route request: distance and duration]
    RCache -->|Hit| LT
    Y -->|Offline demo| AA[Labelled Haversine approximation]
    Z -->|Success| LT{Fresh LTA snapshot available?}
    LT -->|Yes| LM[Match directional road links; replace time over covered portions]
    LT -->|No| LB[Explicit OneMap baseline fallback]
    LM --> G[Comparison service]
    LB --> G
    LW[Embedded LTA worker or standalone collector] --> LC[Bounded local traffic snapshot]
    LW --> TS[Optional shared traffic Redis]
    TS --> SR[Background version reader in each API replica]
    SR --> LC
    LC -.-> LT
    Z -->|Failure| AB[Return routing error without estimating fares]
    AA --> G
    G --> H[Bounded workers and shared provider semaphore]
    H --> U[Independent protection wrapper for each provider]
    U --> V[In-memory success cache and in-progress lookup]
    V -->|Local miss, Redis enabled| RC[Redis shared quote cache]
    V -->|Local miss, Redis disabled| W[Token bucket and cooldown before every attempt]
    RC -->|Hit| M
    RC -->|Miss or unavailable| W
    W --> I[Grab demo instance]
    W --> J[Gojek demo instance]
    W --> K[CDG Zig demo instance]
    W --> L[Ryde demo instance]
    V -->|Local hit| M
    W --> X[Transient HTTP error: bounded retries and Retry-After]
    X --> W
    I --> M[Collect products within comparison deadline]
    J --> M
    K --> M
    L --> M
    M --> N[Normalize quotes and sort available fares]
    N --> O[JSON response through Next.js]
    O --> P[React renders cards or errors]
    Q[Click Use current location] --> R[Browser requests permission and obtains coordinates]
    R --> S[POST /api/locations/current]
    S --> T[Go validates coordinates without saving them]
    T --> B
    AC[Choose either endpoint on map] --> AD[Lazy-load Leaflet and public OneMap tiles]
    AD --> AE[Tap or drag a pin, then confirm]
    AE --> AF[POST /api/locations/map validates map coordinates]
    AF --> B
    AS[Type a place name] --> AT[GET /api/locations/search via Go]
    AT --> AU[OneMap search with backend-only token]
    AU --> AV[Select result and validate coordinates]
    AV --> B
```

The service starts at most four workers per comparison and uses a shared semaphore to permit at most four simultaneous `Provider.Estimate` evaluations across all comparisons on that service instance. A five-second total comparison budget includes worker queueing, semaphore waits, cooldowns, retries and adapter execution. A canceled queue does not start more provider calls; completed healthy products remain in the result.

Provider calls run directly in the workers: a permit is released only when the adapter actually exits. There is no detached goroutine that merely hides a continuing request after timeout. Adapters must honor their context internally; Go cannot forcibly terminate an arbitrary implementation that ignores it. Demo latency uses a timer selected against `ctx.Done()`, and tests exercise actual HTTP request cancellation with `http.NewRequestWithContext`, including cancellation observed by the fake server. `WithMaxConcurrentProviders(n)` configures the service limit; limits are local to that instance/process.

### How buttons reach the backend

| UI action | What happens |
| --- | --- |
| Initial page load | Fetches `GET /api/locations` for routing/search capabilities; waits for both endpoints before comparing |
| **Compare rides** | Prevents the normal form submission, captures the current trip, sends JSON, displays loading placeholders, then replaces results |
| **Log a real fare for this trip** | Captures a fresh observation session for the compared route and opens the price-entry form with its snapshot loaded |
| **Use current location** | Calls browser geolocation after the click; sends latitude, longitude and accuracy to `POST /api/locations/current`; selects the returned location and asks the user to compare again |
| Search an address | Debounces text entry, calls the Go search proxy, shows OneMap matches, then validates the selected place through `POST /api/locations/map` |
| **Choose on map** | Opens a OneMap basemap for pickup or drop-off; tap a point or choose the center, adjust the pin, then confirm through `POST /api/locations/map`; no GPS prompt or routing request occurs; an unlabeled pin can request a nearby address |
| **Cancel location lookup** | Aborts the backend request if started, ignores late browser callbacks, and restores manual selection; it cannot dismiss the browser's own permission prompt |
| **Refresh comparison** or **Retry** | Calls the same comparison function with current form values; successful quotes are reused during the 30-second backend cache window |
| Change route, passengers, ride type or scenario | Updates local state; previous results remain visible with a notice until comparison is requested again |
| Change sort order | Reorders the existing response in the browser; does not make another provider request |
| Change vehicle category | Filters already-returned products; does not make another provider request |
| Open quote details | Displays a dialog using fields already returned by the backend |

`AbortController` cancels superseded browser requests. The UI only processes a completion if its controller has not been aborted, preventing a previous trip's response from replacing a newer comparison. Canceling a browser request does not guarantee that an upstream request has already been stopped.

The browser requests relative `/api/...` URLs. Next.js rewrites them to the Go server, avoiding the need for a separate browser-facing API origin during development.

## Software engineering skills demonstrated

### Domain modeling and object-oriented concepts in Go

Go uses **structs, methods and interfaces** rather than Java-style classes and inheritance. This project demonstrates encapsulation, abstraction, polymorphism and composition using those Go mechanisms.

| Model | Relevant fields and responsibility |
| --- | --- |
| `Location` | ID, name, description, latitude and longitude |
| `Request` | Pickup/destination IDs, passenger count, vehicle type and demo scenario |
| `Coordinates` | Optional device latitude, longitude and accuracy; missing coordinate fields are distinct from valid zero values |
| `Trip` | Resolved locations, passenger count, vehicle type, scenario, distance in km, and a sourced route summary |
| `routing.Route` | Distance in meters, nullable journey duration in seconds, source (`approximate` / `onemap`) and traffic-awareness flag |
| `routing.Router` | Injectable driving-route interface independent of ride-fare providers |
| `Quote` | Provider and product identity, category, status, currency, optional fare range and ETA, source, fetched/expiry timestamps and capacity |
| `FareRange` | `MinFare` and `MaxFare` in integer cents; equal bounds are a point fare, different bounds are a range |
| `Comparison` | Trip, collection of quotes, demo notice, collection time and expiry |
| `Service` | Encapsulates the injected providers and their timeout; coordinates comparison |
| `DemoProvider` | Holds a provider's demo configuration and implements estimation behavior |
| `ProtectedProvider` | Wraps any `Provider` with a private cache, token bucket, cooldown, in-progress lookup sharing and retry policy |
| `ProviderPolicy` | Configures request budgets, cache bounds and retry attempts for one provider |
| `ProviderHTTPError` | Carries an HTTP status and `Retry-After` from an adapter to the retry layer |

Prices use **integer cents** to avoid binary floating-point arithmetic for money. Optional fares and ETAs use pointers in Go and nullable fields in TypeScript. A missing fare is `null`; an explicitly supplied zero-price fare remains distinct and valid. Prices and ETAs must fit JavaScript's safe-integer range.

### Provider abstraction and dependency injection

```go
type Provider interface {
    ID() string
    Name() string
    Estimate(context.Context, Trip) ([]Quote, error)
}
```

The current application creates **four differently configured instances of one `DemoProvider` type**. They implement this interface and return batches of the shared `Quote` shape. Grab adds an illustrative premium tier, Zig adds an illustrative taxi range, and Ryde adds a pool tier for one or two passengers in a standard vehicle. These examples simulate fetching details; they do not fetch real app data.

A stable `(providerId, productId)` pair identifies each product. `ProductType` is a broad category, not a unique ID. A batch may contain healthy products alongside partial products, and a nonempty batch with an error preserves usable entries rather than automatically retrying the whole request. Malformed metadata and duplicate product IDs are discarded; an invalid fare or ETA can be removed while preserving the other useful field. If nothing usable remains, the provider gets an unavailable entry. `available` means fare and ETA are present, `partial` means one is missing, `unavailable` means neither can be used, and `expired` means that product's lifetime has elapsed.

`FetchedAt` is when a quote was obtained, and `ExpiresAt` is its individual validity limit. The comparison retains `collectedAt` as the oldest priced product's fetched time and `expiresAt` as the earliest expiry among priced products, including a product that expired while another adapter was running. That overall refresh hint does not invalidate longer-lived siblings: the UI checks every quote independently and removes expired quotes from recommendations. Neither cache hits nor another comparison extend a product's lifetime.

These contracts also fit a future historical-data model: `source: "model"`, product-specific ranges, and an explicit prediction lifetime. `isEstimateRange` describes unequal bounds; it does not claim a statistically calibrated confidence interval. The current untrained baseline already records pricing/config versions and feature provenance; fitting and calibration remain future work.

`main.go` wraps each demo instance using `NewProtectedProvider(provider, policy)` before injecting the wrapped list into `NewService(providers, timeout)`. Both the wrapper and underlying adapter implement `Provider`: this is the **decorator pattern through composition**. The service knows the interface rather than depending on the concrete implementation. Tests can therefore substitute a slow fake or a test-only HTTP adapter. A future permitted integration can implement the same interface with provider-specific authentication, requests and response normalization.

This uses composition and an adapter-style boundary. It does not currently contain four independently reverse-engineered provider classes.

### Separation of concerns and asynchronous programming

- **HTTP layer:** routes, JSON decoding, payload limits, validation failures and response encoding.
- **Domain layer:** location, request, trip and quote models.
- **Comparison service:** concurrency, deadlines, partial failures and result ordering.
- **Provider layer:** estimation behavior behind a shared interface.
- **Provider protection layer:** request budgets, memory cache, duplicate suppression and retry orchestration independent of fare calculations.
- **Frontend API client:** typed transport functions and error propagation.
- **UI layer:** interaction, loading states, sorting, dialogs and responsive presentation.

Other skills exercised include REST API design, JSON serialization, React hooks, dependency injection, race-aware concurrent programming, request cancellation, Git workflows and continuous integration.

### Runtime validation at the frontend boundary

`src/lib/contracts.ts` parses unknown JSON into narrowly validated UI types before state is updated. No success response is accepted merely through a TypeScript assertion. The parser checks all consumed fields, sourced route distance/duration and consistency with kilometers, nullable fares/ETAs, safe integer cents, finite coordinate ranges, recognized categories/statuses/sources, duplicate provider-product IDs, status consistency and RFC 3339 timestamp ordering. Additive unknown fields are ignored; required values are not coerced. Place-search and coordinate-location responses are validated too.

A malformed HTTP 200 produces an actionable invalid-response error. Malformed error bodies and non-JSON responses produce the existing unavailable-service message. The client never renders an arbitrary error object. UI helpers filter categories, handle expired products and sort ranges by their lower bound; a lowest-fare badge appears only when a product's entire range is strictly below every other fresh price in the selected category. Overlapping ranges, ties and the all-category view have no winner badge.

### Structured observability

The executable configures `slog` with a JSON handler on stderr. `provider.attempt` records each actual underlying attempt, `provider.lookup` records cache hit/miss/coalescing and total lookup latency, and `provider.result` records normalized results and invalid product counts. Fields include provider ID, duration in milliseconds, outcome, product count, error category and HTTP status when available. Logging dependencies can be injected with `WithProviderLogger` and `WithServiceLogger` for tests.

Logs omit coordinates, route IDs, cache fingerprints, credentials and arbitrary adapter error text or response bodies. Failure categories distinguish cancellation, deadlines, capacity rejection, HTTP errors and other adapter failures. Prometheus metrics, OpenTelemetry traces, private Tempo storage and provisioned Grafana dashboards complement these logs. Alerting remains future work.

## Coordinates and the Haversine calculation

**Haversine calculates distance between two known coordinate pairs. It does not retrieve a location or read coordinates from another app.**

Both endpoints are coordinate-based. The browser obtains coordinates from a selected OneMap search result, a map pin or permitted device GPS. Go validates the points before using them in a trip. The backend converts degrees to radians and calculates the great-circle distance between pickup and destination using a spherical Earth radius of 6,371 km:

```text
a = sin²(Δlatitude / 2)
    + cos(latitude1) × cos(latitude2) × sin²(Δlongitude / 2)

distance = 2 × 6371 × atan2(√a, √(1 − a))
```

In the default offline mode, the prototype multiplies that distance by **1.25** and rounds it to one decimal place as an illustrative road-distance approximation. This factor is invented. It does not account for real roads, traffic, closures, terminal pickup arrangements or the provider's route.

Device acquisition, OneMap place search and optional road routing are implemented:

- **Device geolocation:** obtains the user's coordinates with permission.
- **Place search / geocoding:** OneMap resolves a typed building, road or postal code to coordinates; a selected result is labelled with its returned name and address.
- **Reverse geocoding:** converts coordinates into an address or place description.
- **Routing:** calculates a traversable road route and driving distance.

The journey summary shows numeric distance and duration with source attribution; it is not a navigation map. The driving route is resolved once per comparison before provider fan-out, using a recent cached baseline or a shared lookup when possible. Its returned meters are divided by 1,000 without backend rounding, so every provider receives the same road distance. Display rounding does not change fare inputs. Journey duration is separate from the simulated pickup ETA. OneMap’s documented driving response does not establish live traffic awareness or guarantee the shortest route, so `trafficAware` is false.

Each endpoint has its own selected coordinate snapshot. The source IDs are `current-location` for GPS and `map-location` for a map pin or search result. Their coordinate payloads and optional place labels travel with the endpoint when swapping. Capturing one never overwrites the other. GPS remains an optional pickup action; map and search work for both endpoints. Identical coordinate pairs are rejected even when source IDs differ.

With OneMap enabled, a route-cache miss sends both endpoint coordinates to OneMap; an identical cached route avoids another upstream call. Unlabeled map-pin confirmation can send that point to OneMap for a nearby address label; GPS validation and already-labeled search selections do not make an address lookup. Comparison coordinates are not written to disk or included in logs. The in-memory route cache temporarily retains route geometry for traffic matching, keyed by hashed full-precision endpoint pairs. Quote caches retain hashed trip fingerprints and quote results without raw coordinates. The interface discloses OneMap sharing before comparison. Request bodies are not placed in URL queries by the browser, but the backend-to-OneMap request follows OneMap’s documented query-parameter format.

The OneMap client has its own three-second context budget (including pacing and queueing), at most two in-flight calls and a two-calls-per-second pace per process, shared by search, map-pin address lookup and routing on this server. HTTP 429 establishes a shared `Retry-After` cooldown; later calls wait or cancel. There are no automatic routing retries. Before entering that limiter, a process-local route cache reuses successful baseline routes for up to one minute (`FAREWISE_ROUTE_CACHE_TTL=1m`, allowed range `0s`–`1m`). LFU eviction retains frequently used routes; equal-frequency entries evict the least recently used. The cache holds at most 256 entries and an 8 MiB accounted route-data budget. Expiry is fixed from successful fetch completion; hits never extend it and refreshed entries start with a new frequency count. Errors and traffic-enriched results are not cached. Oversized routes can be shared while in progress but are not retained.

Identical in-progress driving lookups share one upstream request immediately, without waiting to assemble batches. Keys preserve full coordinate precision and trip direction; labels, passenger counts and simulated scenarios do not change the route key. Different nearby points remain different routes. Up to 64 distinct lookups may be active or queued; matching callers can still join when that limit is reached. Each caller can cancel independently; the shared request is canceled when no callers remain, and has its own three-second queue/request deadline. Setting the TTL to `0s` disables completed-result reuse while retaining in-progress sharing. LTA enrichment runs independently on every comparison or observation capture, using the current snapshot against a copy of the cached baseline and geometry.

This route cache is separate from Redis: existing Redis entries hold simulated fare quotes, which are checked after routing and cannot reconstruct route geometry. Geometry remains backend-only in memory and is not written to Redis. Neither the route cache, shared lookups nor OneMap limits coordinate multiple backend instances. The existing five-second provider budget begins after routing succeeds. Routing failures return 422 (unsupported/unroutable locations), 503 (token/quota), 504 (timeout) or 502 (upstream/response failures), without falling back to an approximation. Logs record routing source, latency, success and route-cache hit/miss/coalesced/capacity outcomes without coordinates, cache keys, request URLs, tokens or upstream bodies.

The [OneMap API terms](https://www.onemap.gov.sg/legal/apitermsofservice.html), linked [Open Data Licence](https://www.onemap.gov.sg/legal/opendatalicence.html), and [driving-route documentation](https://www.onemap.gov.sg/apidocs/routing/#walkdrivecycle) were reviewed on 21 October 2026. No explicit routing-cache retention period was found on those pages. The one-minute maximum is this application's conservative reuse policy, not a provider-promised lifetime; check for later or account-specific conditions before changing it.

## Error handling and reliability

| Situation | Current behavior |
| --- | --- |
| Malformed JSON, extra fields or multiple JSON objects | HTTP 400 with an error message |
| Unknown location or identical pickup/destination | Validation failure; HTTP 400 |
| Invalid passenger count or incompatible vehicle capacity | Validation failure; the UI also selects a six-seater for more than four passengers |
| Unknown demo scenario | HTTP 400 |
| Missing or invalid coordinates, negative accuracy, or an unknown endpoint ID | HTTP 400; both endpoints require their coordinate payloads |
| Location permission denied, lookup unavailable or timed out | Actionable message; the previous endpoint is preserved and manual selection remains available |
| Location requested from an insecure origin or unsupported browser | No device lookup is started; the UI explains the manual fallback |
| Provider returns several products or a partial response | Healthy products and useful partial fields are preserved; a whole-provider unavailable entry is used only when no valid product remains |
| Product has an invalid range or negative ETA | That field is removed; a usable sibling field can remain as partial data |
| Provider times out or is canceled | Context-aware adapter exits, its semaphore permit is released, and queued canceled calls do not start |
| API returns an error | Frontend displays the message and a retry control |
| API response cannot be parsed as JSON | Frontend displays a service-unavailable message |
| Successful HTTP response violates the runtime contract | Frontend shows an invalid-response error before updating UI state |
| Network failure | The frontend catches the rejected request and displays an error |
| Old request completes after a new request starts | Aborted request completions are ignored by the UI |
| Trip changes after comparison | Results remain associated with the previous submitted trip and an update notice appears |
| One product expires | Its card is marked expired and excluded from recommendations; later-expiring products remain usable |

The backend limits comparison bodies to 4 KB, applies server read/write timeouts, sends `Cache-Control: no-store`, and supports graceful shutdown. HTTP `no-store` prevents browser/proxy caching; it does not disable the explicit internal provider cache. Unavailable results are sorted after available prices. The outbound per-provider limits do not provide inbound abuse protection, authentication or production monitoring.

## Automated tests and continuous integration

The Go tests cover:

| Test | What it checks |
| --- | --- |
| `TestComparePartialFailureAndOrdering` | A failing Ryde adapter leaves all four providers represented, healthy products stay sorted, and the missing fare remains null |
| `TestInvalidTrips` | Rejects identical locations, five passengers in a standard vehicle, unknown locations, unexpected fields and multiple JSON objects |
| `TestTimeoutKeepsOtherProviderResult` | A timed-out provider does not discard a healthy provider's quote |
| `TestHaversineDistance` | Identical points give zero distance, one degree along the equator gives approximately 111.195 km, and distance is symmetric |
| `TestCurrentLocationValidation` | Preserves valid coordinates, accepts zero values, and rejects missing, out-of-range or non-finite values and negative accuracy |
| `TestDeviceLocationComparisonAndSwap` | Device coordinates survive validation and route swapping; conflicting IDs, missing coordinates and identical points are rejected |
| `TestCurrentLocationEndpoint` | The coordinate endpoint validates JSON, returns the device point without saving it, and sets no-store |
| `TestOneMapSearchContract` / `TestOneMapSearchRejectsInvalidInputAndHonors429Cooldown` | Search authenticates with the backend token, parses bounded place results and respects the shared 429 cooldown |
| `TestSearchEndpointAndSelectedPlace` | The Go proxy rejects invalid queries and preserves a selected place name through coordinate validation |
| `TestCompareUsesActualDeviceCoordinates` | A full HTTP comparison uses the supplied coordinates and returns all four demo results |
| `TestHTTP429HonorsRetryAfterThenCachesSuccess` | A real local `httptest` server returns 429 with `Retry-After: 1`, then 200; the second request occurs at least one second later, and a repeated trip makes no third request |
| `TestHTTP429LongRetryAfterIsNotCappedToBackoff` | Integer and HTTP-date cooldowns outlast a short caller deadline, without an early retry |
| `TestHTTP429DeadlineAndCooldownProtectOtherTrips` | A 429 on the final allowed attempt still prevents another route from contacting that provider during cooldown |
| `TestHTTPRetryBudgetAndPermanentErrors` | 503 retries wait for exponential backoff and stop after three attempts; 401 is attempted once; errors are not cached |
| `TestTokenBucketBurstRefillAndProviderIsolation` / `TestEachRetryConsumesAToken` | Burst/refill behavior, cancellation, independent buckets and retries consuming tokens |
| `TestCacheKeysTTLAndCopies` / `TestCacheCapacityAndInvalidResults` | Route direction, precise coordinates, passengers, vehicle and scenario distinguish keys; expiry, LRU bounds and defensive quote copies work; invalid results are not cached |
| `TestConcurrentComparisonsCoalesceAndWaiterCanCancel` / `TestFlightCapacityAndLeaderCancellation` | Concurrent identical trips use one adapter call; cancellation and queue capacity work without keeping failed flights |
| `TestCachedComparisonKeepsOriginalFreshness` / `TestFreshThenCachedComparisonHasIdenticalExpiry` | Cached results keep their collection time and cannot extend the display expiry, including the very first refresh |
| `TestHTTPProviderCancellationReachesServer` | Parent cancellation and service deadline both cancel a real HTTP request; the fake server observes cancellation and the semaphore permit is freed |
| `TestConcurrencyLimitAcrossComparisons` / `TestCanceledQueueDoesNotStartMoreProviders` | Twelve providers across two simultaneous comparisons never exceed the configured global limit; canceled queued jobs do not call adapters |
| `TestMultipleProductsPartialDataAndErrors` / `TestQuoteNormalizationPreservesSiblings` | Multi-product responses, partial fields, partial errors, range normalization and malformed siblings do not discard healthy products |
| `TestBundleCacheHonorsShortestProductTTLAndCopies` | Whole-batch cache expires no later than the shortest product lifetime and copies nested fare/ETA values |
| `TestRedisCacheSharedAcrossProviderInstances` / `TestRedisCacheHonorsShortestQuoteExpiry` / `TestRedisCacheDoesNotStorePartialQuotes` / `TestRedisOutageFallsBackToProvider` | Separate wrappers reuse one Redis entry with unchanged timestamps, shortest-product expiry is enforced, partial results stay uncached, and Redis failure leaves demo comparisons available |
| `TestRouteCachePrecisionDirectionExpiryAndCopies` / `TestRouteCacheLFUAndByteBounds` | Exact directional keys, fixed one-minute expiry, LFU with recency ties, memory bounds and independent geometry/duration copies |
| `TestSharedRoutesKeepOtherCallersAliveWhenFirstCancels` / `TestSharedRouteLastCancellationReachesHTTPServer` / `TestSharedRouteCapacityStillAllowsMatchingCallers` | Ten identical callers share one route, cancellation reaches HTTP only when the last caller leaves, and distinct lookups remain bounded |
| `TestCachedBaselineIsEnrichedAgainForEveryRequest` / `TestComparisonAndObservationCaptureReuseRoute` | Comparison and observation capture reuse the baseline while each request receives independent traffic enrichment |
| `TestOneMapDrivingRouteContract` / `TestOneMapInvalidResponsesAndErrors` | Driving query/authentication and response parsing, missing fields, no route, malformed JSON, token and server failures |
| `TestOneMapCancellationReachesHTTPServer` / `TestOneMapDeadlineWhileReadingResponse` | Canceling a real outbound request is observed by the local fake server and frees the routing permit; deadlines while reading a streamed body remain timeouts |
| `TestOneMap429AppliesSharedCooldown` / `TestOneMapPacingAndCancellationBeforeRequest` / `TestOneMapConcurrencyLimitAndCanceledQueue` | Quota cooldown and request pacing block subsequent calls while respecting caller cancellation |
| `TestRoadDistanceFlowsToEveryProvider` / `TestRoutingFailureDoesNotUseApproximateFare` | A single route feeds all four providers; routing errors prevent fare evaluation instead of hiding failures behind demo distance |
| `TestInvalidTripsAndLocationCaptureDoNotCallRouter` | Validation failures and coordinate capture do not make external routing requests |
| `TestMapLocationEndpointAndComparison` / `TestInvalidMapLocationBodies` / `TestMapPointValidationAndSwap` | Confirmed map-source metadata, full coordinate precision, bounds/JSON validation, comparison use and swap behavior |
| `TestStructuredProviderLogs` | Logs contain latency, outcome and cache fields without adapter secrets or route data |

The Python setup and renewal tests reject malformed/expired authentication responses, prevent token injection into the shell-sourced environment file, preserve unrelated settings, check renewal timing and verify owner-only file permissions. Run `python3 -m unittest discover -s scripts/tests`; no real credentials or API calls are used.

Run all local checks:

```sh
bash scripts/check.sh
```

This runs the local Python token-setup tests, Go tests with the race detector, `go vet`, frontend location/API unit tests, TypeScript checks and a production Next.js build. GitHub Actions runs the equivalent checks on pushes and pull requests. The Go workflow checks both the supported minimum version and the current development version.

The frontend tests cover synthetic geolocation and coordinate requests, token-backed search response validation, runtime response validation (including malformed successful responses), category filtering, product identity, missing ETAs, range display, overlapping ranges, per-product expiry, independent endpoint capture/swapping, map bounds/precision/provenance, map-confirmation cancellation and routing/traffic contract validation, exact-cent observation parsing, Singapore timestamps, immutable snapshot provenance, quality flags and malformed-save rejection. Screenshot tests additionally check concurrent independent requests, nullable range prices, timestamp provenance and rainfall consistency. Run them with `pnpm test` from `frontend/`. They do not read anyone's real location or display a real permission prompt.

TypeScript checking and a production build are static/build checks. Domain helpers and API boundaries have behavioral unit tests, but a repeatable full browser suite remains a future improvement. Category filtering, multiple products, partial ETA display and product expiry were also checked in the local browser, along with a 390-pixel iPhone layout with no horizontal overflow. The current screenshots show the interactive destination picker and a comparison using real OneMap route distance/time with simulated fares. The map dialog and journey summary are checked at a 390-pixel iPhone width without horizontal overflow.


## API observability

The optional [observability guide](docs/observability.md) describes separate internal metrics endpoints, direct replica discovery in Prometheus and read-only Grafana dashboards. Direct process startup leaves API metrics disabled unless `FAREWISE_METRICS_ADDR` is configured; tracing is enabled separately by `FAREWISE_TRACING_ENDPOINT`. The configured Docker API keeps its internal metrics listener enabled across recreations, with no metrics host port; add `--monitoring` to start the viewers and private Tempo on the application network. Coverage includes HTTP timings/statuses, primary comparison quality, route-cache outcomes, process resources and comparison/import stage timings. Traffic freshness metrics and alerts remain follow-up work.

```bash
# Reproducible two-replica check with isolated synthetic services/data:
python3 benchmarks/observability.py demo --build
# Grafana http://localhost:13001/d/farewise-api · Prometheus http://localhost:19090
python3 benchmarks/observability.py stop

# Monitor the regular app at http://localhost:13000:
bash scripts/containers.sh up --monitoring

# Or monitor your configured scaled runtime at http://localhost:13800:
bash scripts/scale.sh up 2 --monitoring
```

The synthetic check exercises complete/partial results, validation errors, a routing failure, cache reuse and shared lookups. It verifies both scrape targets, exact workload counter deltas and all provisioned panel queries. The observability CI job runs that same check. This is functional evidence, not production capacity or fare accuracy evidence.

### Distributed tracing and pipeline timing

With either configured `--monitoring` command above, open **http://localhost:13001/d/farewise-tracing**. Choose **Search traces**, then **Open trace** for a waterfall, or use **Open by trace ID** with the `X-Farewise-Trace` response header. The provisioned search/detail dashboards work with read-only Viewer permissions.

OpenTelemetry spans cover Go API handlers, route-cache lookups, OneMap waits/requests, pricing, simulated provider evaluation and weather/model operations. Imports persist their producer context atomically with the PostgreSQL job, so enqueue, eligible queue wait and worker processing appear in one trace even after the submitting HTTP response has ended. Migration `004_import_tracing.sql` keeps this context internal, preserves it on replay/retry/reclaim, and clears it on discard/expiry.

Prometheus also records operation duration, per-attempt eligible queue wait, admission-to-terminal-checkpoint turnaround and observed attempt outcomes, including unsampled work. Queue wait excludes scheduled backoff and earlier processing; process death cannot emit a final attempt sample. Parent/child durations overlap and percentile values must not be added. Event histogram buckets aggregate across replicas with **sum**; shared database queue gauges still use **max**.

The local monitoring overlay samples all root traces by default; direct processes with an endpoint default to 10%. Children inherit their parent's sampling decision. Set `FAREWISE_TRACING_SAMPLE_RATIO=0.1` before startup for 10% root sampling, or set `FAREWISE_TRACING_ENDPOINT=''` to disable export while retaining metrics. Tempo ports stay private and trace retention is 24 hours, with bounded ingestion/memory/trace size rather than a hard disk-byte cap. Export uses a nonblocking bounded buffer and short timeouts; Tempo outages can lose spans but do not fail comparisons or imports.

Span fields use fixed operation/route patterns and bounded classifications. Coordinates, addresses, notes, media, job/observation IDs, raw errors, URLs and upstream bodies are excluded; Baggage/TraceState and ambient SDK resource metadata are filtered. Browser, Next.js, HAProxy and independent traffic collection have no linked server spans, and public upstreams receive no trace headers.

```bash
# Isolated two-API/two-worker tracing and failure verification:
python3 benchmarks/tracing.py demo --build --samples 100
# Synthetic Grafana: http://localhost:13301/d/farewise-tracing
python3 benchmarks/tracing.py stop
```

The [recorded synthetic verification](docs/benchmarks/tracing.md) inspected 13 comparison/import traces, checked cross-process lineage, checkpoint replay, privacy filtering and dashboard queries, and confirmed comparisons continued during a Tempo outage. Matched tracing-off/on trials did not resolve a latency increase above local noise; they do not establish zero overhead or a speed improvement. See [the tracing guide](docs/tracing.md) for setup, span/metric meanings, retention and measurement limits.

## Current limitations and remaining work

Farewise deliberately remains a **local research prototype**. The comparison experience is complete, but the provider results are deterministic simulations rather than live fares. No provider apps, private endpoints, credentials or booking systems are accessed.

- **Permitted live data:** Production comparison would require documented or partner-approved passenger-fare access for each provider, plus provider-approved caching, account/currency/region scoping and product mapping. The existing provider interface, per-product expiry and range/partial-result contracts are designed to support that work without changing the user-facing model.
- **Evidence-based estimates:** The versioned weighted baseline is intentionally untrained. It records feature provenance and supports offline chronological evaluation against manually collected observations, but it makes no accuracy or “cheapest ride” claim. A future estimator needs sufficient lawful data, a held-out evaluation and calibrated uncertainty.
- **Production readiness:** The app is single-user and local-first. Containers, load balancing, API/import metrics, distributed tracing and dashboards are implemented. Authentication, authorization, secure public deployment, account-wide external API budgets and alerts remain follow-up work.

### Engineering challenges addressed

| Challenge | Implemented approach and remaining boundary |
| --- | --- |
| Repeated route requests exhausting a paced upstream | Bounded one-minute LFU cache and shared identical lookups before OneMap pacing; full-precision endpoints and direction stay distinct. Unique routes remain limited by upstream pacing. |
| Slow or failing providers losing healthy results | Bounded concurrency, context cancellation, token buckets, typed retries/cooldowns and per-product validation/expiry preserve usable siblings. Provider protection remains process-local. |
| Long media/model requests coupled to API uptime | Upload and job state commit together in PostgreSQL; HTTP 202 releases the API request and independent workers checkpoint results. Renewable fenced leases permit recovery after worker loss. |
| Duplicate work and saves after retries or crashes | Request fingerprints, retained completed results and a unique import-product source constraint protect replay. Processing is at least once: a crash before checkpointing can repeat a model call. |
| Confusing captured conditions with historical evidence | Immutable snapshots preserve original versions/provenance; recording start plus frame offset defines video observation time. Historical rainfall does not reconstruct historical traffic. |
| Seeing failures across replicas without exposing private inputs | Separate metrics listeners, direct Prometheus discovery and provisioned Grafana dashboards expose bounded outcomes and worker health without route/job IDs or recognized text in labels. |
| Following work after the API response ends | Persisted W3C producer context links enqueue, eligible queue wait and independent worker attempts. Bounded, best-effort export keeps trace-store outages outside the user-work success path. |
| Token renewal leaving containers with an obsolete file | Atomic owner-only token publication and a read-only directory mount allow subsequent renewals to reach running APIs/workers. Existing containers need one recreation to acquire the mount. |

The [route-cache measurements](docs/benchmarks/route-cache.md) and [durable importer verification](docs/benchmarks/durable-imports.md) document synthetic performance and recovery evidence, including their limits.

## Run locally

Install **Go 1.25+**, **Node.js 20.9+** (a supported LTS version is recommended), and **pnpm 11.25.0**.

```sh
git clone https://github.com/Raghaaavvv/farewise.git
cd farewise/frontend
pnpm install --frozen-lockfile
cd ..
bash scripts/dev.sh
```

Open **http://localhost:3000**. The script starts both servers; Ctrl+C stops them. Frontend changes reload automatically. Restart the script after editing Go code. The helper script can use the project-local runtimes on the original development machine; those runtimes are not committed and are not required when ordinary system tools are installed.

To run each component independently:

```sh
# Terminal 1, in backend/
go run ./cmd/server

# Terminal 2, in frontend/
pnpm dev
```

Open `Farewise.code-workspace` in VS Code, or open the project folder. Use **Terminal → Run Task → Start Farewise**. The Go debug configuration additionally requires the Go extension, Go on PATH and its Delve debugger. Format the frontend with `pnpm format` from `frontend/`.

Official installation references: [Go](https://go.dev/doc/install), [Node.js](https://nodejs.org/en/download), [pnpm](https://pnpm.io/installation), [Next.js](https://nextjs.org/docs/app/getting-started/installation).

### Containers and a measured scalability baseline

Start the application in containers with `bash scripts/containers.sh up`, then open **http://localhost:13000**. This packages production Next.js, Go, PostgreSQL and Redis; `up --search` adds the prepared local FAISS service. The ordinary development workflow remains available.

For isolated load tests, run:

```bash
python3 benchmarks/run.py run --build --duration 15s --clients 1,2,5,20,50
python3 benchmarks/run.py faults
python3 benchmarks/report.py
python3 benchmarks/run.py stop
```

The benchmark uses its own database, synthetic screenshots and a private network with local substitutes for OneMap, LTA, NEA and Gemini. It does not load real API keys or observation data. Tests exercise existing request limits and count incomplete HTTP 200 responses as failures.

The first local baseline found roughly **two routed comparisons/second**, bounded by the configured OneMap pacing policy. The cached approximate path passed at **50 concurrent clients, about 3,282 responses/second and 47 ms p95**, with a one-CPU frontend and API. These are separate, short synthetic workloads, not production-user capacity. See the [container/test guide](benchmarks/README.md) and [full measured report](docs/benchmarks/baseline.md) for screenshot/database results, resource limits and limitations. CI also builds the containers and runs smoke/failure checks.

### Try it on iPhone

Connect the Mac and iPhone to the same trusted Wi-Fi network. Start both servers using `bash scripts/dev.sh --hostname 0.0.0.0`, then open `http://YOUR-MAC-LAN-IP:3000` in Safari. Stop any already-running instance first. Safari's **Share → Add to Home Screen** can create an app shortcut.

This exposes the development frontend to the local network. The Go API can remain on loopback because Next.js proxies API requests. Default startup binds to loopback. Offline operation and a service worker are not implemented.

### Configuration

| Setting | Default | Purpose |
| --- | --- | --- |
| `FAREWISE_ADDR` | `127.0.0.1:8080` | Go API listening address |
| `DATABASE_URL` | unset | Backend-only PostgreSQL connection string. `dev.sh` loads generated `backend/db.env`; unset disables the observation API without affecting comparison |
| `FAREWISE_METRICS_ADDR` | unset | Optional separate metrics listener; direct development `127.0.0.1:9091`, monitoring overlay uses an unpublished internal port |
| `FAREWISE_TRACING_ENDPOINT` | unset directly; `http://tempo:4318` in monitoring overlay | Explicit reachable OTLP HTTP(S) origin without credentials/path/query/fragment; empty disables span export |
| `FAREWISE_TRACING_SAMPLE_RATIO` | `0.1` directly; `1` in monitoring overlay | Root sampling fraction from 0 to 1 when export is enabled; children inherit parent sampling |
| `FAREWISE_PRICING_CONFIG` | embedded defaults | Optional versioned pricing JSON with rates, basis-point weights, multiplier cap and approximate vicinity definitions; restart/rebuild as documented |
| `FAREWISE_REDIS_URL` | unset | Optional backend-only Redis URL for shared simulated quote caching; unset keeps the in-memory cache only |
| `API_BASE_URL` | `http://127.0.0.1:8080` | Next.js server-side API proxy target; set before startup |
| `FAREWISE_SIMULATED_UPSTREAM_URL` | unset | Test-only local HTTP substitutes for OneMap/LTA/NEA/Gemini; benchmark Compose sets this and uses synthetic credentials |
| `FAREWISE_ROUTING_PROVIDER` | `approximate` | `approximate` uses offline demo distance; `onemap` requests Singapore driving routes |
| `ONEMAP_TOKEN` | unset | Backend-only OneMap access token, required in `onemap` mode |
| `FAREWISE_ONEMAP_TOKEN_FILE` | unset | Optional private token file reread for each OneMap call; development and configured Docker startup scripts wire this after renewal setup |
| `FAREWISE_PLACE_INDEX` | `data/place-search/current/places.json` when present | Optional public place corpus for prefix, source-alias and fuzzy candidate retrieval |
| `FAREWISE_PLACE_SEARCH_URL` | unset; `dev.sh` sets `http://127.0.0.1:8091` for a prepared index | Optional local-only embedding/FAISS service, consulted after lexical search produces no verified match |
| `FAREWISE_TRAFFIC_PROVIDER` | `off` in template | `lta` keeps the embedded collector; `shared` reads Redis snapshots without downloading LTA; both require OneMap. If absent, a configured LTA key enables embedded traffic |
| `FAREWISE_TRAFFIC_REDIS_URL` | unset | Separate backend-only Redis URL required by the standalone collector and shared API readers |
| `FAREWISE_COLLECTOR_ADDR` | `127.0.0.1:8082` | Standalone collector health server; container mode binds internally |
| `LTA_ACCOUNT_KEY` | unset | DataMall **API** account key sent in the `AccountKey` header; separate from OneMap and any SDK key |
| `GEMINI_API_KEY` | unset | Backend-only key enabling screenshot import; manual logging works without it |
| `GEMINI_MODEL` | `gemini-3.1-flash-lite` | Configurable image-input model; no automatic paid-model fallback |
| `FAREWISE_IMPORT_QUEUE` | unset for direct API startup; `postgres` in normal scripts | Durable upload/job handling; requires PostgreSQL and a running import worker |
| `FAREWISE_IMPORT_WORKERS` | `1` in container helpers | Import worker replicas, independent of API replica count |
| `FAREWISE_IMPORT_WORKER_CONCURRENCY` | `2` | Jobs per worker; database admission still caps all workers at one decoder/four extractions |
| `FAREWISE_IMPORT_ADDR` | `127.0.0.1:8083` | Worker health/metrics listener; configured containers bind internally without a host port |
| `FAREWISE_WEATHER_PROVIDER` | `nea` | `nea` fetches historical station rainfall for logged fares; `off` disables it |
| `FAREWISE_URA_FILE` | `data/ura-land-use.geojson.gz` | Public URA layer for local area classification; download with `scripts/setup-areas.py` |
| `DATA_GOV_SG_API_KEY` | unset | Optional header key for data.gov.sg; rainfall works without one within public quotas |
| `WATCHPACK_POLLING` | `1000` during development | Polling interval in milliseconds |

No ride-provider keys are required. Routing defaults to offline mode and makes no OneMap requests. Backend startup fails clearly when `onemap` is selected without a token or a routing mode is misspelled. Never use a `NEXT_PUBLIC_` variable for tokens.

### Enable free OneMap driving routes

[OneMap’s official workshop material describes its APIs as free to use](https://www.onemap.gov.sg/apidocs/static/media/OneMap_API_Workshop_Presentation_260825.04f72136081dd249c5ee.pdf), with token-based call quotas.

1. Register through [OneMap’s API documentation](https://www.onemap.gov.sg/apidocs/). For this personal project, choose **Others**, **Website**, and describe the map selection and driving-distance use.
2. If registration provides a token, copy `backend/.env.example` to `backend/.env` (unless the local file already exists), set `FAREWISE_ROUTING_PROVIDER=onemap` and `ONEMAP_TOKEN`, and keep the file private. It is ignored by Git.
3. To generate or renew a token instead, run `python3 scripts/setup-onemap.py`. The command asks for registered credentials in your own terminal, hides the password, calls the HTTPS [authentication endpoint](https://www.onemap.gov.sg/apidocs/authentication), and atomically saves only the token to `backend/.env` with owner-only file permissions. It does not print the token or save your email/password. Other configuration fields are preserved.
4. Restart `bash scripts/dev.sh`. This script reads `backend/.env`; a direct `go run ./cmd/server` requires you to export the variables yourself.
5. Search for two places or pick road-accessible points on the map, then compare. The summary should change to **Driving distance**, show journey time, and attribute OneMap / Singapore Land Authority. Simulated fares now use that road distance.

[OneMap REST tokens expire after three days](https://www.onemap.gov.sg/apidocs/authentication). The manual setup command above still requires a restart after renewal. For automatic renewal on your Mac, run this **once from a local interactive terminal**:

```bash
python3 scripts/renew-onemap.py --install
```

Enter your registered email, then enter your OneMap password at the macOS Keychain prompt. The password is stored in Keychain, never in `backend/.env` or Git. The installer authenticates once, saves an owner-only token file, and schedules a renewal check every six hours with a user-level LaunchAgent. Checks request a new token only when expiry is within 24 hours. Renewal preserves your routing-mode setting; keep `FAREWISE_ROUTING_PROVIDER=onemap` in `backend/.env` if you want driving routes. `bash scripts/dev.sh` also checks on startup. Restart Farewise once after installation; the running Go server then rereads `backend/.onemap-runtime/onemap.token` for each search or route, so later renewals need no restart.

The private token-only directory is owner-accessible (`0700`) and its token is owner-readable/writable (`0600`). `containers.sh up` and `scale.sh up` also check renewal and automatically add `compose.onemap.yaml` when this file exists. That overlay mounts only the token directory read-only; account metadata, Keychain credentials and the rest of `backend/` are not mounted. Mounting the directory preserves visibility when renewal atomically replaces the file. Existing Docker deployments need one API-container recreation to add the mount. To update an existing setup, run `python3 scripts/renew-onemap.py --once` and then your usual container startup command; missing runtime files trigger fresh authentication rather than copying an old secret. The former `backend/onemap.token` path is no longer read by startup scripts. This integration targets Docker Desktop on macOS; native Linux containers require matching host/container ownership, without broadening token permissions.

Use `python3 scripts/renew-onemap.py --once` to check manually or `--force` to obtain a new token now. The scheduled job depends on the Mac being awake, logged in, online, and able to access the unlocked Keychain; it cannot guarantee uninterrupted access during outages or sleep. The public map tiles still work without a token; search and routing require a valid token. If setup already saved your account but failed before scheduling, or you move the project directory, use `python3 scripts/renew-onemap.py --schedule` to finish/update the existing job without re-entering credentials. The authentication helper adds macOS system CA certificates to the verified HTTPS context for Python installations missing a certificate bundle; it never disables certificate checks.

See the [driving-route API](https://www.onemap.gov.sg/apidocs/routing) for the request/response contract. An authenticated live sample route was verified on 14 October 2026: the Changi-to-Orchard points returned 23,570 meters and 1,883 seconds. These are example responses, not guaranteed values for future queries. Fares remained simulated. Local HTTP-server tests continue to cover error and cancellation behavior. Before reusing routing content in a future training dataset, review the chosen data source’s applicable reuse terms.

### Search for a Singapore place

Typing at least two characters searches the [OneMap Search API](https://www.onemap.gov.sg/apidocs/search) after a short pause. The frontend calls the Go backend; only Go sends the `Authorization` token to OneMap. Results include a display name, address and coordinates. Selecting a result validates those coordinates through the same endpoint used by the map picker. Search, reverse geocoding and routing share the OneMap client's two-request concurrency limit, two-per-second request pace and 429 cooldown. Searches are canceled when the query changes, limited to ten displayed results, and are not stored in the database unless you explicitly capture an observation trip.

Search works whenever `ONEMAP_TOKEN` is configured, even if routing remains in approximate mode. Without a token, the form explains that search is unavailable and still allows map pins for both endpoints. A found address is a coordinate match, not a verified ride-hailing pickup bay or guaranteed drivable access. The browser sends typed search text to this app's backend, which sends it to OneMap as documented query parameters.

A live local check on 15 October 2026 returned three OneMap matches for “Tampines Mall”; choosing the first result preserved its name through a comparison with simulated fares. The count and ranking are sample responses, not guaranteed future values.

### Prefix, alias, fuzzy and vector location search

Search cleans pickup-bay/lobby directions, expands common address abbreviations and known place aliases, then ranks OneMap results using exact words, word prefixes and bounded typo/transposition matching. Every query word must match; address numbers require exact matches. If no relevant result remains, the optional local corpus also searches source-provided alternate names. Local matches are looked up in OneMap and must resolve within 300 metres of the indexed building to avoid choosing another branch of a chain. Both endpoints use the same pipeline and independent proximity hints. OneMap authentication, quota and transport failures remain errors; they do not trigger vector search.

Only when lexical retrieval produces no verified address does the backend call the local vector service: [FastEmbed](https://github.com/qdrant/fastembed) runs `BAAI/bge-small-en-v1.5` on the CPU, and [FAISS HNSW](https://github.com/facebookresearch/faiss/wiki/Faiss-indexes) retrieves similar public place records using normalised 384-dimensional vectors and inner product (cosine similarity). No Gemini requests, hosted embeddings or token charges occur for location search. Gemini is still used for screenshot extraction. Numeric queries skip semantic guessing. Semantic candidates must also pass OneMap verification; they are labelled **Similar place** and never automatically selected in screenshot drafts, even when only one remains.

Set up on another machine with Python 3.10+ and a supported FAISS/ONNX Runtime platform:

```bash
bash scripts/search.sh setup   # downloads public places/model and builds the index once
bash scripts/dev.sh            # starts/stops the prepared local search worker with the app
bash scripts/search.sh status
bash scripts/search.sh test    # real FAISS tests, synthetic vectors, no model download
```

Setup downloads named Singapore places and `alt_name`/`short_name`/`official_name` aliases from OpenStreetMap via Overpass. **© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0**; this public corpus is separate from private observations. It is not an exhaustive national address directory. Original corpus attribution and download time are retained in ignored `backend/data/place-search/`; final displayed coordinates come from OneMap. Ordinary OneMap search still works without local setup. Direct Go startup can configure `FAREWISE_PLACE_SEARCH_URL=http://127.0.0.1:8091` after starting `bash scripts/search.sh serve` in a separate terminal. Setup publishes a complete generation atomically; restart development after rebuilding so both processes load the same generation. No private screenshots, trips or observation records are embedded.

The sidecar binds to loopback, uses one CPU inference worker, caches up to 256 query results in process memory and performs no model downloads while serving. The Go client allows two concurrent local lookups with a two-second budget, inside the existing six-second search deadline; OneMap verification still consumes its shared quota. Generated indexes contain at most 50,000 records, with manifest checks for the model, dimensions, row count and corpus/index checksums. Similarity threshold 0.72, HNSW `M=16` and `efSearch=64` are initial settings, not calibrated address-accuracy guarantees. Unrelated, absent or ambiguous places may still have no usable match; map selection and manual entry remain available. A semantic match proposes a real indexed place, not proof that it is the location in a screenshot.

### Interactive map selection

The [official OneMap basemap example](https://www.onemap.gov.sg/docs/maps/index.html) supplies public tiles without a token. Leaflet is dynamically imported only when **Choose on map** opens. The picker preserves OneMap’s required logo and links, supports tap/drag selection and keyboard panning with **Use map center**, and validates OneMap’s published viewing bounds in both TypeScript and Go. The bounds are a viewing rectangle, not an exact national border; the routing API determines road accessibility.

Confirmation validates the coordinate pair through `POST /api/locations/map`, with source `map`, ID `map-location`, and `persisted: false`. Canceling closes the dialog without changing the trip; pending requests and map listeners are cleaned up. Coordinates are preserved at full precision and rounded only in the display. A map pin uses a nearby OneMap address when available, or a **Pinned location** coordinate label otherwise; selecting a search result preserves its returned place name. Unlabeled pins use OneMap reverse geocoding when configured; neither action verifies a provider-specific pickup bay.

Basemap display and road routing are separate: the map picker works without an access token, while driving distance/time requires the backend token. In approximate mode the map is real, but the journey distance is still explicitly an approximation and fares are simulated.

Map confirmation uses the [OneMap WGS84 reverse-geocode API](https://www.onemap.gov.sg/apidocs/reverseGeocode) to label the nearest available building within 40 metres. The returned label appears inside the address textbox on the comparison, observation and screenshot-review screens. Routing retains the original full-precision pin, rather than snapping to the building. Lookup shares the existing token, three-second timeout, pacing and cooldown, and is skipped for search results that already have a label. Without a nearby address or valid token, map selection still works with a coordinate label.

### LTA traffic-adjusted driving time

Register for a DataMall **API account key** at [LTA API access](https://datamall.lta.gov.sg/content/datamall/en/request-for-api.html). Keep a separately issued SDK key separate. Add these settings to ignored `backend/.env`, then restart `bash scripts/dev.sh`:

```dotenv
FAREWISE_ROUTING_PROVIDER=onemap
ONEMAP_TOKEN=your-local-onemap-token
FAREWISE_TRAFFIC_PROVIDER=lta
LTA_ACCOUNT_KEY=your-local-api-account-key
```

The backend uses `GET https://datamall2.mytransport.sg/ltaodataservice/v4/TrafficSpeedBands`, with the key only in the HTTPS `AccountKey` header. The [LTA API guide](https://datamall.lta.gov.sg/content/dam/datamall/datasets/LTA_DataMall_API_User_Guide.pdf) documents a five-minute update interval and 500-row pagination using `$skip`. The live feed mixes numeric strings and numbers, and pages may have different `lastUpdatedTime` values; the parser handles both numeric forms and page-specific Singapore timestamps.

In embedded `lta` mode, one worker starts when the configured backend starts, collecting at most 300 pages / 150,000 rows with up to four overlapping page requests and a **shared** 200 ms minimum between request starts, a five-second timeout per HTTP attempt and a 120-second collection budget. These are our own application limits, not a claim about LTA's allowed quota. Page zero is fetched first; larger feeds use a bounded four-page window. Responses are consumed in page order, and the first short page ends collection. At most three higher pages may be prefetched and canceled. Out-of-order buffering is also bounded to the window. Failed or incomplete collections are never published. Transient transport errors or HTTP 500/502/503/504 receive at most one retry of that page, using the same shared pacer and a 300–500 ms jittered delay. Responses asking for `Retry-After` are not immediately retried. A failed page is retried in place; successfully downloaded pages are kept in the pending collection. At most 600 HTTP attempts are possible within the original 120-second budget. The worker respects `Retry-After`, waits at least one minute after failed collections, never forwards credentials across redirects and cancels on server shutdown. Comparisons do not wait for collection: while warming up they return OneMap's baseline with an explicit traffic status. In embedded mode the worker stops with the backend. Optional `shared` mode moves collection into a standalone process, described below.

Only valid page observations younger than ten minutes are collected. When collection finishes, observations older than eight minutes are discarded to leave at least two minutes of freshness for use. Duplicate road IDs prefer newer page observations. A complete collection replaces the previous immutable snapshot, kept in bounded process memory for at most five minutes or until its oldest retained observation reaches ten minutes. Shared mode also publishes that snapshot to disposable Redis with the same absolute expiry. The worker starts refreshing up to two minutes before snapshot expiry while comparisons can still use the previous valid snapshot. Expired observations are never used to adjust time. The reported `observedAt` is the **oldest retained page observation**, not a per-road measurement timestamp. Refresh gaps and source failures can therefore produce baseline results. No traffic history, user-route geometry or user coordinates are saved to disk. Shared mode retains only the current public-road speed snapshot in non-persistent Redis. Matching is bounded by two million grid entries and 20,000 route samples per comparison.

The prototype estimates time over **OneMap's chosen route**; it does not search for a faster route:

1. Decode OneMap's precision-5 polyline internally and check its geometric length against reported road distance.
2. Index LTA road links into a bounded spatial grid. Sample the route at intervals no longer than 25 m, matching a nearby link within 30 m, with direction cosine at least 0.85 and projection within the link's endpoints.
3. Scale sampled distances to OneMap's reported distance. Use the band midpoint for the point estimate and band endpoints for a heuristic range. A 2 km/h floor keeps zero-speed lower bounds finite; this is a crawl-speed assumption, not a measured queue-delay model.
4. Replace the baseline time assigned to matched route portions; retain baseline time for unmatched portions. Do **not** add a whole expressway's duration to the existing total. Baseline time is apportioned uniformly by distance because segment-level baseline times are not available in the current adapter.
5. Apply the adjustment only when at least 20% of route distance has a fresh directional match. Below that threshold, use the baseline and expose insufficient coverage.

The response adds `trip.route.traffic`: source/status, baseline and adjusted seconds, min/max seconds, coverage, matched distance/link count, timestamps and a message. `durationSeconds` contains the adjusted point estimate only when `trafficAware=true`; otherwise it retains the baseline. Geometry remains backend-only. Frontend runtime validation checks coherent ranges, provenance, timestamps and coverage before rendering.

**Accuracy limits:** nearest-link matching can confuse nearby parallel roads, and speed bands do not model all signals, junction queues or future traffic changes. The range is not a statistical confidence interval. Coverage is a matching metric, not validated accuracy. This is an uncalibrated traffic-time estimator and must be evaluated against observed trip durations before claiming accurate ETAs. Fare formulas and pickup ETAs remain simulated and do not yet use a trained model.

Tests exercise pagination, mixed number formats, shared refreshes, expiry, per-page freshness, bounded concurrency, globally shared pacing, out-of-order completion, in-place transient page retry, 429 cancellation/cooldown, redirect protection, real HTTP cancellation and worker shutdown. Geometry tests reject reverse-direction, crossing, distant and sparse links, verify covered-time replacement without double counting, and check finite crawl-speed bounds. API tests verify adjusted time reaches every provider and the comparison response; frontend tests reject contradictory traffic contracts.

An authenticated public sample was verified on **14 October 2026**: the Changi-to-Orchard route was 23.57 km, with a OneMap baseline of 1,883 s. LTA matched approximately 77.5% / 191 road links and yielded a point estimate of 1,789.1 s (29.8 min), with heuristic bounds of 1,653.0–1,977.0 s (27.6–33.0 min). Two cached-snapshot comparisons took approximately 0.57 s and 0.13 s on this development machine; these are sample observations, not a load-test benchmark or guaranteed future values. All fare sources remained `simulated`. The original sequential collector took approximately 81–103 seconds in this environment. After bounded concurrency was added, two live checks collected 288 pages / 143,787 rows in approximately **59.1 s** and **62.4 s**, under the same 200 ms shared request-start policy. One earlier attempt hit a late transport timeout; transient pages now get one in-place retry. These are separate sample runs, not a controlled load-test benchmark. At five starts per second, 288 pages impose a pacing floor of roughly 57 seconds even with ideal overlap. The UI still offers baseline time while warming.

### Shared collector and API replicas

[Run the scaling demonstration](docs/scaling.md) to exercise one standalone collector, a dedicated disposable traffic Redis, HAProxy and configurable API replicas. APIs use `FAREWISE_TRAFFIC_PROVIDER=shared`, check the snapshot version in the background every two seconds, download changed data only, and serve route matching from local memory. Only the collector needs an LTA key. `/api/traffic/status` reports a process-generated replica ID plus snapshot version, link count, timestamps, freshness and reader health; `X-Farewise-Instance` identifies the API that served each response. Liveness stays healthy while traffic is unavailable so comparisons can retain the explicit baseline fallback.

Publication atomically replaces one versioned metadata/payload record with its original expiry. Snapshot payloads are validated, hashed and gzip-compressed (32 MiB raw / 8 MiB compressed limits, at most 150,000 links). Redis reads and writes have three-second operation budgets. Readers reject corrupt, unsupported, stale and regressing snapshots. A fresh local snapshot survives a store outage only until its original expiry. Failed collections/publications keep the previous valid snapshot and do not extend its life.

[Measured shared-collector evidence](docs/benchmarks/shared-traffic.md) covers two replicas, load-balancer convergence after replica loss, Redis outage, new-version recovery, real snapshot expiry, and one-versus-two-replica benchmarks. The container demonstration uses simulated upstreams and a separate synthetic database.

### Future traffic sources

Estimated expressway travel times and traffic incidents remain future additions; no fabricated incident delay is added now. [Traffic Images](https://data.gov.sg/datasets/d_6cdb6b405b25aaaacbaf7689bcc6fae0/view) remain unintegrated: camera images require additional processing to become congestion features. No forecasting model has been built. The observation dashboard can now collect a private calibration dataset; actual manual observations are required before claiming prediction accuracy.

## Observation data and research workflow

### Screenshot-assisted entry

For route-checking recordings, use the [reviewed video importer](docs/video-import.md) on the observation page. It selects candidate frames locally before any Gemini call, preserves individual products and approximate recording-time provenance, and reuses the same reviewed save flow. Docker includes FFmpeg; direct development needs FFmpeg and ffprobe installed locally. Normal deployments enqueue uploads in PostgreSQL; separate workers decode/read them. Temporary media and completed results are recoverable for 24 hours. Form corrections remain in browser memory until finalisation.

Get a key for a free-tier project from [Google AI Studio](https://aistudio.google.com/apikey), set `GEMINI_API_KEY` in ignored `backend/.env`, and restart `bash scripts/dev.sh`. `GEMINI_MODEL` defaults to `gemini-3.1-flash-lite`, an image-input model with structured JSON output; it can be changed to another supported Gemini model. Check your project's actual [free-tier availability and pricing](https://ai.google.dev/gemini-api/docs/pricing) and [rate limits](https://ai.google.dev/gemini-api/docs/rate-limits). Four parallel requests are a maximum, not a guarantee that a free quota permits four simultaneous calls. There is no paid fallback. Durable workers retry transient failures up to three attempts and share a database-backed quota cooldown; a crash before checkpointing may repeat a model call. Google states that free-tier content may be used to improve its products; this is disclosed before upload. Crop unrelated personal details.

On `/observations`, select PNG/JPEG screenshots, each at most 6 MB and 20 million pixels. The first four fill the screenshot pocket and start processing automatically; extra images wait in selection order, up to twenty pending images including the pocket. The disclosure above the file picker explains automatic sending to Gemini. You can add images while others process. Ready and failed cards retain their pocket slot until saved or removed. Successful finalisation removes that screenshot, admits the first queued item and starts its extraction automatically. Failed extraction/save remains visible with its review edits and an explicit retry; workers automatically retry only transient extraction failures within a three-attempt budget. Each successful save has an on-screen acknowledgement.

The four-image pocket is a browser presentation queue. Accepted uploads now create durable PostgreSQL jobs, and independent `import-worker` processes handle Gemini and enrichment. The API responds HTTP 202 with a recoverable job ID; polling does not keep a model request open in the API. Workers share a global maximum of four extractions and one video decoder. Temporary inputs/results expire after 24 hours, and **Recover recent imports** restores completed drafts without rereading them. Unsaved form edits and not-yet-uploaded pocket overflow still use the existing one-minute app-navigation memory cache and are lost on reload/close. No media enters localStorage or IndexedDB. Explicit discard removes temporary server media/results; confirmed fares remain. See [queue limits, retention, worker scaling and chat-helper commands](docs/video-import.md).

The model extracts visible provider, product tiers, exact SGD cents, price text, promotion, pickup/drop-off text and date/clock. Missing or ambiguous information stays unknown. A range or “from” fare does not become an exact price. The model is instructed to read the observation clock from the **device status bar at the top of the screenshot**, not the app's ETA or scheduled pickup time. Detected dates and clocks are edited separately: a missing clock does not clear or require re-entry of a correct date. If no date is detected, today in Singapore is preselected as an explicitly labelled, editable fallback. The detected date takes precedence; the fallback is frozen per image when selected. A missing clock still requires manual correction; file modification and upload times are not treated as capture times. Scheduled booking time is not an observation timestamp. The model sees the image, not private Photos-library metadata.

Only after extraction does Go search OneMap for the visible addresses. A unique coordinate match or unique exact name/address match is suggested, including when OneMap returns other results. Distinct ambiguous addresses still require a choice. Recognised text is kept in the address textbox even if coordinates cannot be resolved, with **Search this address** for retry; the review distinguishes missing image text from an unresolved address or expired OneMap access. Weather is fetched only once endpoints and an observation timestamp are available, and refreshed when you correct them. Complete any missing fields directly in the screenshot review card, including passengers/vehicle size, then press **Finalise and save** once. The browser coordinates the existing backend capture and fare-save APIs behind the scenes; routing, simulated reference calculation and observed-time weather enrichment remain backend-owned. There is no handoff to the manual form or second submission. The dashboard refreshes after a confirmed save. Unchanged retries retain UUIDs and the exact save payload; a captured snapshot is reused after a failed/lost save response. Corrected details create a new submission rather than mutating an immutable capture. Manual entry remains independently available below.

The combined **Car/Taxi** label from Zig is normalized to provider `zig` and product `Zig`; a plain Taxi product in another provider is preserved. Screenshot/model/hash/time-source notes remain user-review provenance, not proof of provider authenticity. The default-date provenance is recorded separately from an image-visible date. No fare is confirmed by extraction alone.

A local browser check on 23 October 2026 used eight synthetic images and an isolated fake API: four initial extractions ran concurrently, four waited, a failed save retained the card, and one successful retry produced one observation and admitted image five automatically. Counters showed a maximum of four simultaneous extractions, one capture, two save attempts and one saved record. This verifies the workflow rather than Gemini recognition accuracy; no real screenshot or notebook record was used.

### Weather and time features

Go requests the [NEA Rainfall API](https://data.gov.sg/datasets/d_6580738cdd7db79374ed3152159fbd69/view) with the observation's SGT date-time, never current weather substituted for a past screenshot. It chooses the latest reading at or before that time, at most ten minutes old, and the nearest reporting station within 5 km of each endpoint. Rainfall is the station's five-minute total in millimetres. Zero means **no rain recorded at that station**, not proof of dry conditions at the pickup. Missing, stale, future-only, malformed or failed readings remain unknown. Endpoint stations do not establish rain along the full route; radar/route sampling and other weather variables remain future work.

Lookups have a four-second budget, at most two concurrent feed downloads, a 250 ms request-start pace and a bounded two-minute cache of public feeds by time, without raw user coordinates. The data.gov.sg request sends only the time; point-to-station matching happens locally. A weather failure does not block fare storage. The server generates and stores `conditions` per fare: observation time, source/version, station, distance, reading time, fetch time, rainfall and derived Singapore hour/weekday/weekend. A weekday 07:00–10:00 / 17:00–20:00 commute flag is an explicitly defined research heuristic, not a provider peak/surge schedule. Automatic area features use the public URA land-use layer described below; this does not claim an official CBD boundary.

Weather is fetched again or reused from the short feed cache on confirmed manual/screenshot saves; browser-supplied weather features are not accepted as authoritative. Save replays retain their original evidence. Same-time corrections preserve stored measurements; changing the fare time refreshes them, or clears them when weather is disabled. The optional JSONB column is introduced by checksummed migration `002_weather_conditions.sql`, preserving existing fares and immutable sessions. CSV exports include weather provenance separately from manually reported weather.

Routing and LTA traffic captured now still describe **current** conditions. Backdated screenshots do not gain historical traffic: the existing alignment/traffic flags remain in effect. Historical rainfall availability does not make a mismatched route/traffic snapshot training-ready. Fake HTTP-server tests exercise model contracts, four-way concurrency, quota cooldowns, cancellation, image rejection, extraction-before-enrichment, timestamp matching and missing data; isolated PostgreSQL tests exercise upgrading existing observations and retaining/invalidating weather on corrections. A public NEA response at `2026-10-15T18:00:00` SGT was checked for response format. Live Gemini accuracy has not been evaluated without a configured key and representative screenshots.

### Automatic URA area labels

The backend classifies both endpoints using the [public URA Master Plan 2025 land-use layer with amendments incorporated](https://data.gov.sg/datasets/d_7a03324bed531cdff76a16239b0e84e1/view). Download it once from the project folder:

```bash
python3 scripts/setup-areas.py
```

The helper uses the documented data.gov.sg download API, saves a compressed copy under ignored `backend/data/`, and keeps an existing copy if download fails. Restart Farewise to load it; `FAREWISE_URA_FILE` can select another local copy. The dataset is roughly 181 MB before compression; it is not downloaded per trip. Startup streams the features, keeping polygon geometry and land-use descriptions. No user coordinates are sent to URA.

Both pickup and drop-off fields show an automatic read-only area preview. Capture recomputes those features server-side rather than trusting browser labels, and immutable snapshots/CSV keep the original `LU_DESC`, mapped category, dataset ID, local download time, containment/proximity method and distance. Old snapshots retain their original labels. A point inside a parcel uses containment including polygon holes; a roadside point can use a mapped nearby parcel within 40 m, explicitly labelled nearby. Missing or unsupported classifications stay unknown.

These are planning zones, not verified current tenants or measurements of supply/demand. `COMMERCIAL` uses the broad `office` research category and can contain offices **or** retail; `PORT / AIRPORT` uses `transport` rather than pretending ports are airports. Residential, mixed and business/industrial land uses map to their corresponding broad categories. A commercial parcel does not establish that it lies in an official CBD boundary. The weighted baseline uses broad land use for the residential-morning and commercial/industrial/retail-evening interactions. Separate hand-defined CBD/nightlife vicinities are explicitly approximate research areas; commercial land use alone does not establish either label.

### Address candidates for specific ride-app pickup points

Gemini also extracts a base-place search phrase from each visible endpoint label during the same image request, keeping the original pickup/drop-off text for review. It identifies the building/road rather than copying provider-specific pickup-bay directions; coordinates still come only from OneMap. Pickup and drop-off then use the same OneMap candidate lookup. It removes provider-specific suffixes such as pickup points, entrances, lobbies and unit numbers before place search. When an endpoint has its own known coordinate hint, nearby building candidates are retrieved first within 250 m; global name search still runs. Address-token similarity and common abbreviation expansion rank candidates, with proximity used as a smaller preference. This is a transparent text/proximity matcher, not an embedding model. Drop-off never assumes that the pickup's GPS point is its location. Ambiguous candidates still require review, and a building match does not establish an exact ride-hailing pickup bay.

### Storage and timing

Two observation tables separate captured context from reviewed fare labels:

- `observation_sessions`: UUID, capture timestamp, request fingerprint and JSONB snapshot containing the resolved trip, route/traffic provenance, area labels, simulated reference quotes and feature/formula versions. Geometry is excluded. Snapshots are immutable.
- `fare_observations`: UUID, session foreign key, provider, exact product, integer-cent fare, displayed-quote/paid-fare distinction, observation timestamp, reported weather/promotion, optionally known included fees, notes, revision and creation/update timestamps.

Separate temporary queue/control/worker tables support imports. Migration `003_import_jobs.sql` also adds optional source references to confirmed fares; unique `(import_job_id, import_fare_index)` prevents confirming the same imported product twice. Deleting or expiring an import never cascades to confirmed observations. Temporary media/results have a 24-hour retention window, with cleanup by running workers; backups/WAL may retain earlier bytes. See [retention and recovery](docs/video-import.md#bounds-and-privacy).

A session can have several providers' observations, each with its own timestamp. The comparison screen's logging button or “Capture fresh conditions” creates a new session even when the route is unchanged. Network retries reuse the pending request's UUID and fingerprint, so retrying a successful-but-lost response does not create a duplicate. Reusing an ID with different details returns 409. Corrections increment a revision and reject stale edits; they preserve session linkage and the original snapshot. Fare corrections do not retain a full change-history audit log yet.

The server validates coordinates/route inputs, required fields, finite values, integer cents, supported categories, included fees and future dates. It stores timestamps in UTC and derives weekdays/time buckets in Singapore time. The dashboard always identifies its date/time input as SGT, regardless of the device's timezone. The manually reported weather label stays separate from measured station rainfall. Automatic area labels preserve URA provenance; missing area data remains unknown. The logger retains manual labels only where automatic classification is unavailable.

`contextAligned` requires capture at most one minute after or five minutes before the fare observation. `trafficFreshAtQuote` separately checks the captured LTA observation/expiry against that fare time. Backdated entries remain saved with their chosen observation timestamp unchanged. The dashboard does not display a timing-review badge or ask users to change an accurate timestamp. These internal research fields describe whether *captured features* are contemporaneous, not whether a user's observation time is correct; current traffic is never presented as historical traffic. `trainingEligible` is only a coarse candidate flag for a displayed quote, time alignment and an actual OneMap road route. It does not guarantee accuracy, complete features or adequate dataset coverage. Paid fares remain separate, promotions may need filtering, and missing traffic stays explicit.

### Dashboard, export and backups

The dashboard shows collection counts, distinct coordinate/passenger/vehicle routes, provider/weekday/time coverage, provider/search filters and 20-row history pages. Coverage summaries describe the whole collection; the table and export use the selected filters. **Delete** asks for confirmation, removes just that fare from history, coverage and exports, and checks its revision so a stale page cannot delete a newer correction. Other fares and immutable trip snapshots stay intact. Corrections leave captured conditions fixed. Reusing a saved route requires capturing fresh conditions before a new fare.

CSV export contains observation/session IDs for grouping, actual fare cents, quote/paid distinction, UTC/SGT times, endpoints, sourced area classifications and optional reported weather, road distance/duration, original baseline, traffic provenance/coverage/expiry, quality flags, feature versions and separately identified demo fare/scenario columns. Exports are limited to 10,000 matching entries per file. User-entered text that could become a spreadsheet formula is escaped. Demo prices remain reference/debug data, not a verified provider base fare or a surge label. No automatic multiplier is learned from two examples.

The entry form and history show the **saved demo reference** alongside the real fare. It is read from the immutable session's stored quote batch for the selected provider and vehicle size, rather than recalculated with today's formula. Old records can display it too, provided that capture contained a priced demo quote. Historical references remain readable after quote expiry. A missing reference is shown as unavailable. This is the provider's primary demo product for the selected vehicle size, not an exact mapping to every real product name. The current weighted baseline uses versioned, invented distance/time coefficients and additive contextual weights. A comparison records its server timestamp in Singapore time, pickup/drop-off URA results, public-holiday coverage, configured area matches, nearby rainfall provenance, contributions, cap and provider-specific primary estimates. New captures preserve this context and formula/config fingerprint; old snapshots and saved demo references are not recalculated. See [the weighted baseline guide](docs/pricing.md) for the old/new formula, starting values and offline evaluation workflow. These values remain untrained simulated estimates.

Database credentials, backups and exports are ignored by Git. No real observation data is included in the public repo or project ZIP. Docker volumes survive ordinary container stops/recreation; **do not remove the data volume to reset the app**. Keep backups of your own collection:

```bash
bash scripts/backup-db.sh   # owner-only custom-format backup of the public schema
bash scripts/db.sh status
bash scripts/db.sh stop    # stops PostgreSQL while preserving the volume
bash scripts/db.sh up      # starts it again
bash scripts/db.sh shell   # opens psql inside the container
```

The backup helper creates a private file under ignored `backups/`. Restoring a backup should be an explicit separate operation; no automatic destructive restore/reset command is included. Changing the generated password after PostgreSQL initialisation does not automatically rotate the database role's password.

### Implementation and verification

`POST /api/observation-sessions` resolves the trip through the same routing/traffic pipeline used by comparison, captures simulated reference products and saves the server-generated snapshot. No feature values supplied by a browser are accepted as authoritative routing data. `POST /api/observations` saves only manually reported fare fields linked to a saved session. Read/edit/export operations use parameterised SQL, bounded context deadlines and a four-connection pool. Database errors are sanitised; application logs never include prices, coordinates, database URLs or credentials. JSON mutations validate content type and browser origin.

Read the backend in order: `internal/observations/models.go` (contracts/validation/quality), `migrations/001_observations.sql` (schema), `postgres.go` (migration and repository), `internal/api/observations.go` (HTTP flow), `csv.go` (research export). The client lives in `src/lib/observations.ts`; `src/app/observations/page.tsx` renders the dashboard. PostgreSQL/Docker are required for persistence, while the comparison-only app continues to work with `DATABASE_URL` unset.

Run database tests separately:

```bash
bash scripts/test-db.sh
```

These tests use unique temporary PostgreSQL schemas and remove only their own fixtures. They verify migrations, immutable snapshots, duplicate/replayed/concurrent saves, optimistic corrections, search parameterisation, statistics and reconnection persistence. Import tests also cover deduplication, admission limits, shared cooldowns, retry bounds, lease fencing, cancellation/expiry and unique source saves. Unit/HTTP tests cover validation, source provenance, timing, CSV escaping, content type/origin checks and credential-safe errors. CI has a real PostgreSQL service in addition to Go race/vet, frontend tests/type checks and production builds. Browser verification uses isolated synthetic data.

For the independent-worker recovery demonstration, run `python3 benchmarks/imports.py demo --build`, then `python3 benchmarks/imports.py stop`. The [reviewed results](docs/benchmarks/durable-imports.md) verify queued acceptance with workers stopped, survival across API restart, completed-result replay without another model call, the global four-extraction limit and recovery after a worker is killed and its 90-second lease expires. These are recorded synthetic checks, not live Gemini accuracy or sustained throughput claims.

Two weeks is an initial collection period, not a guarantee of sufficient training data. Collect matched products on repeated routes across time slots, weekdays/weekends and conditions. Keep related observations grouped by session when splitting data, evaluate on later days, and hold out routes before claiming generalisation to unseen trips. Start by analysing real fares and observed reference fares; a model should predict the actual quote instead of fitting an arbitrary multiplier to demo coefficients.

## API contract

| Method | Endpoint | Response |
| --- | --- | --- |
| GET | `/api/health` | Liveness, demo mode and process-generated instance ID |
| GET | `/api/traffic/status` | Operational snapshot metadata and freshness, without road data or secrets |
| GET | `/api/locations` | Empty preset list plus routing and search capabilities |
| GET | `/api/locations/search?q=...` | Up to ten token-backed OneMap place matches, with names, addresses and coordinates |
| POST | `/api/locations/areas` | Automatic URA pickup/drop-off classifications with source and method |
| POST | `/api/locations/search` | Address query plus optional endpoint-specific `near` coordinates in a JSON body |
| POST | `/api/locations/current` | Validated device location, source `device`, and `persisted: false` |
| POST | `/api/locations/map` | Validated map coordinates with optional nearby OneMap address label, source `map`, ID `map-location`, and `persisted: false` |
| GET | `/api/observations/status` | Local PostgreSQL configuration status |
| GET | `/api/observations/import-status` | Screenshot/model/weather capabilities; no keys exposed |
| POST | `/api/observations/screenshots` | Queue one bounded image; HTTP 202 job ID in queue mode; optional capture date/recording timestamp |
| POST | `/api/observations/video-frames` | Queue bounded video preparation without Gemini |
| GET | `/api/observations/import-jobs` | Recoverable root jobs and worker/queue status |
| GET | `/api/observations/import-jobs/{id}` | Metadata, or `?result=1` for completed result |
| GET | `/api/observations/import-jobs/{id}/children` | Frame extraction jobs/results and saved product indices |
| GET | `/api/observations/import-jobs/{id}/image` or `/video` | Retained temporary preview (video supports ranges) |
| POST | `/api/observations/import-jobs/{id}/retry` or `/cancel` | Retry failed retained input or discard temporary import |
| POST | `/api/observations/conditions` | Time-matched rainfall preview for reviewed endpoint coordinates and `quotedAt` |
| POST / GET | `/api/observation-sessions` / `/api/observation-sessions/{id}` | Capture and read a server-generated trip snapshot |
| POST / GET | `/api/observations` | Save manual fare fields or list filtered records and coverage |
| PUT | `/api/observations/{id}` | Revision-checked fare correction without replacing its snapshot |
| DELETE | `/api/observations/{id}` | Remove one fare using its expected `revision`; keep the session and other fares |
| GET | `/api/observations/export` | Filtered CSV export with provenance and quality flags |
| POST | `/api/compare` | Resolved trip, quotes, source notice and timestamps |

Example comparison request:

```json
{
  "pickupId": "map-location",
  "pickupCoordinates": { "latitude": 1.3525, "longitude": 103.9452, "name": "Tampines Mall", "detail": "Tampines Central" },
  "dropoffId": "map-location",
  "dropoffCoordinates": { "latitude": 1.304, "longitude": 103.832 },
  "passengers": 1,
  "rideType": "standard",
  "scenario": "normal"
}
```

`rideType` accepts `standard` or `six`; `scenario` accepts `normal`, `busy`, `rain` or `outage`. Invalid inputs return HTTP 400 with an `error` field. Valid comparisons return HTTP 200 with a flat array containing potentially multiple products per provider. Partial products have a nullable fare or ETA; unavailable products have both null.

The internal API now replaces `amountCents` with `fare` and quote-level `collectedAt` with `fetchedAt`/`expiresAt`. Frontend and backend must be updated together. Example fare shapes in cents:

```json
{
  "pointFare": { "minFare": 1800, "maxFare": 1800, "isEstimateRange": false },
  "rangeFare": { "minFare": 2200, "maxFare": 2600, "isEstimateRange": true }
}
```

These two illustrative shapes show the value of a quote's `fare` property, not extra top-level response fields. Each quote also includes `productId`, `productType`, `fetchedAt` and `expiresAt`; the comparison's own timestamps remain separate.

For a device pickup, use `pickupId: "current-location"` and add `pickupCoordinates: { "latitude": 1.36, "longitude": 103.989, "accuracyMeters": 12 }`. These example values are synthetic. Both endpoints may use the same reserved ID with separate, different coordinate payloads. Accuracy is optional; latitude and longitude are required. A searched place uses `map-location` and may carry bounded `name` and `detail` strings for display. Those labels are user-selected metadata, not proof of a provider pickup point. The nine demo catalog IDs are no longer accepted.

## Project structure

```text
backend/
  cmd/server/main.go          HTTP startup, configuration and shutdown
  cmd/traffic-collector/      Independent collector and health server
  internal/api/               Routes, JSON handling and handler tests
  internal/fare/              Models, adapters, service and domain tests
  internal/observations/      Models, PostgreSQL repository, checksummed migrations, CSV and tests
  internal/importjobs/        Durable PostgreSQL queue, leases, bounded workers, recovery and metrics
  cmd/import-worker/          Independently scalable video/image importer
  internal/videos/            Bounded FFmpeg decoding and candidate-frame selection
  internal/pricing/           Versioned heuristic pricing context and offline evaluation
  internal/observability/     Private API metrics and bounded route/outcome labels
  internal/telemetry/         OpenTelemetry spans, filtered OTLP export and operation/import timing metrics
  internal/screenshots/       Gemini image extraction, upload bounds, quota/cancellation tests
  internal/weather/           NEA historical station matching and bounded feed cache
  internal/routing/           OneMap geometry, LTA snapshot worker, traffic estimator and tests
  .env.example                Backend-only routing, traffic and cache settings template
compose.redis.yaml            Optional disposable Redis service
compose.app.yaml              Container application and independent import workers
compose.scale.yaml            HAProxy, API replicas and standalone traffic collector
compose.monitoring.yaml       Private Prometheus discovery, Tempo storage and Grafana dashboards
compose.onemap.yaml           Read-only renewed-token directory overlay
monitoring/                   Provisioned scrape configuration and dashboards
frontend/
  src/app/                    Next.js page, layout and responsive styles
  src/components/             Icons and sourced route-distance summary
  src/components/screenshot-importer.tsx  Concurrent uploads and editable unconfirmed review cards
  src/lib/screenshot-import.ts Validated screenshot/weather contracts and API calls
  src/lib/api.ts              Validated transport functions and fare formatting
  src/lib/contracts.ts        Response types and narrow runtime parsers
  src/lib/quote-view.ts       Category, ordering, range and expiry helpers
  src/lib/trip-location.ts    Coordinate-source snapshots, swapping and equality
  src/lib/map-selection.ts    OneMap bounds and display-only coordinate formatting
  src/lib/geolocation.ts      Browser permission and location-error handling
  tests/                      Geolocation, API contract and quote behavior tests
  next.config.ts              Same-origin proxy and watcher configuration
.github/workflows/ci.yml      Automated checks on GitHub
.vscode/                     Recommended extensions, tasks and debugger
scripts/                     Startup, toolchain lookup, local token setup and verification
docs/images/                Desktop and iPhone screenshots
Farewise.code-workspace      Portable VS Code workspace
```

For a code review, follow a request through these files:

1. `backend/internal/fare/models.go` defines the trip, quote and provider data. `service.go`, `providers.go` and `protection.go` then validate trips, generate demo products and protect provider calls.
2. `backend/internal/routing/onemap.go`, `lta.go` and `traffic_estimate.go` resolve a driving route and enrich its duration with available traffic data.
3. `backend/internal/api/handler.go` decodes comparison requests and joins the route and fare services. `observations.go` handles capture, save, edit, list and export requests.
4. `backend/internal/observations/models.go` defines manual-fare input and quality flags; `postgres.go` stores records and snapshots; `csv.go` produces the export.
5. `frontend/src/lib/contracts.ts` and `observations.ts` validate backend responses. The pages under `frontend/src/app/` manage trip selection and the observation dashboard.

Go files use `gofmt`; frontend files use Prettier. The applied observation SQL migration is checksummed by the database, so later schema changes should use a new migration instead of reformatting that file.

## Next steps

- [ ] Confirm permitted passenger-fare access and comparison-use rights for each provider before implementing any live adapter.
- [ ] Validate a separate, calibrated estimator against a lawful, held-out observation dataset and report uncertainty honestly.
- [ ] Add repeatable end-to-end browser coverage for the highest-value compare, location and observation workflows.
- [ ] Add authentication, authorization and secure public deployment before any public exposure.
- [ ] Extend existing metrics, tracing and dashboards with actionable alerts and traffic freshness signals.
- [ ] Evaluate longer mixed-route and expiry-crossing workloads; coordinate account-wide upstream budgets before increasing live integration load.

Farewise is a personal learning project and is not affiliated with Grab, Gojek, CDG Zig or Ryde. The repository contains a prototype, not a production ride-booking service.
