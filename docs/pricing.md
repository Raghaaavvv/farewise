# Explainable weighted baseline

Farewise now uses a versioned, untrained heuristic in the normal comparison flow. Every provider fare and pickup estimate remains simulated. The coefficients below are starting assumptions, not published provider tariffs or measured demand effects. The comparison's expandable **How these estimates were calculated** panel shows the inputs, baseline, contributions and final primary estimate.

## Previous formula

The primary demo product previously used:

```text
amount_cents = base_cents + round(distance_km × cents_per_km) + route_offset
```

The stable route/provider hash supplied an arbitrary offset from 0 to 179 cents. Six-seaters multiplied the amount by 1.45. The busy scenario multiplied it by 1.25–1.44 and rain by 1.45–1.69, followed by rounding to the nearest ten cents. Journey duration did not affect the amount. Product tiers then used additional illustrative factors.

## Current formula

```text
distance_cost = round(distance_km × cents_per_km)
time_cost = round(known_driving_seconds × cents_per_minute / 60)
baseline = round((base_cents + distance_cost + time_cost) × vehicle_factor)
multiplier = min(2.50, 1 + sum(applicable weights))
primary_estimate = round_to_nearest_10_cents(baseline × multiplier)
```

Vehicle factor is 1.00 for standard and 1.45 for six-seater. A missing driving time contributes no time charge and is explicitly identified; an approximate distance never creates an invented driving duration. Prices remain integer cents and multipliers use integer basis points (10,000 = 1.00). The new calculation omits the arbitrary route offset. Premium, taxi and pool products retain their existing illustrative tier factors; the explanation table is explicitly for each provider's primary product and selected vehicle size.

| Provider label | Base | Per km | Per journey minute |
| --- | ---: | ---: | ---: |
| Grab | $5.90 | $1.06 | $0.15 |
| Gojek | $5.10 | $0.99 | $0.15 |
| CDG Zig | $6.20 | $0.97 | $0.15 |
| Ryde | $4.50 | $0.94 | $0.15 |

Time coefficients and all other values are invented. No ERP, platform fee, actual pickup availability, provider surcharge or personal promotion is checked.

## Starting weights and interactions

| Contribution | Condition | Added to multiplier |
| --- | --- | ---: |
| Commute peak | Known non-holiday weekday, 07:00–10:00 or 17:00–20:00 SGT | +0.10 |
| Residential morning | Morning peak and residential pickup land use, including residential-led mixed land use | +0.20 |
| CBD evening | Evening peak and pickup in a configured CBD vicinity | +0.20 |
| Workplace evening | Evening peak and commercial/office, industrial or retail pickup; omitted when CBD evening applies | +0.15 |
| Nightlife | 22:00–04:00, configured nightlife vicinity, Wednesday/Friday/Saturday evening | +0.25 |
| Weekend | Saturday/Sunday, unless already classified as a public holiday | +0.05 |
| Public holiday | Listed calendar holiday or substitute day; replaces weekend and disables commute boosts | +0.10 |
| Rain | Nearby station's five-minute amount is greater than zero and below 2 mm | +0.10 |
| Heavier recorded rain | Nearby station's five-minute amount is at least 2 mm; replaces ordinary rain weight | +0.20 |
| Busy demo scenario | User explicitly selects the simulated stress scenario | +0.25 |
| Rainy demo scenario | User explicitly selects the simulated stress scenario | +0.45 |

The 2 mm threshold is a pricing heuristic, not an official meteorological intensity classification. Leave the scenario on **Everyday** when evaluating natural time/area/weather effects; the other scenarios deliberately add artificial stress.

For example, a standard Grab-labelled baseline for 10 km and 20 minutes is `590 + 1060 + 300 = 1950` cents. On a residential weekday morning with usable ordinary rain, the multiplier is `1 + .10 + .20 + .10 = 1.40`, producing **$27.30**. This is an arithmetic example, not evidence of the provider's actual fare.

Nightlife uses the date of the evening: Thursday 02:00 belongs to Wednesday night, Saturday 02:00 to Friday night, and Sunday 02:00 to Saturday night. At 04:00 the nightlife window ends. Destination land use is captured for inspection/research but has no default price weight yet.

## Sources, coverage and missing features

- Both endpoint land uses come from the existing locally downloaded URA layer. Commercial land use can include offices or retail; it does not identify an individual tenant or nightlife venue.
- The [URA description of the CBD](https://www.ura.gov.sg/guidelines/urban-design/downtown-core/) informs the selection of Raffles Place, Tanjong Pagar and Marina Bay. The configured circles are hand-defined approximate vicinities, rather than a digitized official boundary. They do not snap route points.
- Starter nightlife circles cover Clarke Quay and Boat Quay, informed by the [Singapore Tourism Board's Singapore River description](https://www.visitsingapore.com/neighbourhood/featured-neighbourhood/singapore-river/). This is an incomplete configurable list, not a current bar/club directory. No configured match means no nightlife weight, rather than proof that a place has no nightlife.
- Public holidays use the published [MOM 2026 calendar](https://www.mom.gov.sg/newsroom/press-releases/2025/0616-public-holidays-for-2026) and [MOM 2027 calendar](https://www.mom.gov.sg/newsroom/press-releases/2026/0618-public-holidays-for-2027), including listed substitute Mondays. Reviewed on 23 October 2026. Years outside that coverage remain explicitly unknown and receive no commute boost; update coverage before relying on later years.
- Pickup rainfall uses the existing NEA matcher: latest non-future reading within ten minutes, nearest reporting station within 5 km, preserving station/timestamp/distance provenance. The compare lookup has a 1.2-second budget. Unknown, stale, future or unavailable rainfall adds no rain weight; a zero station reading is labelled **no rain recorded**, not proof of dry conditions at the pin.
- Approximate/offline comparisons use local calendar/area features without requesting NEA. Missing duration, area or rainfall never blocks a comparison or silently becomes a fabricated measurement.

The server freezes compare time before route/weather waits. The browser cannot supply authoritative time bands, weather, area classifications or multipliers. A fresh observation capture composes its own current context and preserves it immutably. Weather recorded for the real fare remains tied to that fare's separately supplied observation time; today's comparison weather is never substituted for a historical screenshot.

## Change a candidate configuration

The defaults live in `backend/internal/pricing/defaults.json` and are embedded in the binary. Edit and rebuild to change embedded defaults. Alternatively, copy that file to a candidate JSON and set `FAREWISE_PRICING_CONFIG` to its path before starting the backend. Container deployments need the candidate mounted at the configured in-container path; otherwise use the embedded configuration consistently across replicas.

Rates, weights, cap and geofence definitions are validated at startup. Keep a descriptive version and preserve candidate files when tuning. A normalized config SHA-256 fingerprint accompanies every new comparison/capture. The quote cache includes effective rule results and the fingerprint, so changed coefficients or a peak/day/rain boundary cannot reuse incompatible quotes. Repeated comparisons within the same effective conditions can still reuse quotes; only a timestamp changing does not force a miss. The one-minute routing-cache policy is unchanged.

New snapshots store the full pricing context and primary calculations in the existing JSONB record with `route-traffic-pricing-v2` and the pricing version. No migration or historical recalculation occurs. Older snapshots remain readable. CSV exports add pricing version/digest, comparison time, period/day, calendar coverage, nightlife evening date, multiplier and contributions after the existing columns.

## Evaluate against collected fares

Export observations to a private CSV and run from `backend/`:

```bash
go run ./cmd/evaluate-pricing \
  --input /absolute/path/to/observations.csv \
  --provider grab --product 'JustGrab' --ride-type standard \
  --holdout-from 2026-11-01
```

Use the exact product name in your export and a cutoff appropriate to your collected dates. Add `--config /absolute/path/to/candidate.json` to compare a different candidate. The command uses local data only; it never opens the database, queries weather/services or prints individual records.

It selects one provider/product/vehicle and displayed quotes with no promotion. Paid fares, unknown/applied promotions, unaligned context, non-road routes and traffic-adjusted snapshots not fresh at the actual quote time are excluded. Rainfall comes from the recorded quote-time conditions. Only URA-sourced area evidence is promoted to an automatic area label; manual zones alone do not become URA evidence. Counts of unknown rain/area features and exclusion reasons are reported.

Sessions are kept wholly in the development or holdout partition. A session with any matching observation on/after the cutoff goes entirely into holdout. Output includes sample/session counts, mean absolute error, mean signed error and root mean square error in cents. Empty partitions report **null** error metrics, not perfect accuracy. Positive bias means overestimation.

Tune candidates using development results, then inspect a later holdout once the candidate is fixed. Repeatedly choosing weights using that holdout turns it into development data; reserve a later untouched period for the next honest check. Repeated-route groups and unseen-route evaluation are useful further checks. Promote a candidate only with enough matched examples across relevant conditions. Unit tests prove rule/arithmetic behaviour; they do not establish price accuracy.

No real-observation accuracy result or automatic fitting is claimed for this initial version. Coefficients, interaction weights, rain thresholds, vicinity coverage and the multiplier cap all remain hypotheses to calibrate.
