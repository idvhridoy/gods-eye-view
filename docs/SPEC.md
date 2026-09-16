# SPEC.md — Technical Specifications & Contracts

Normative contracts for God's Eye View modules. Prose detail lives in
`docs/APPLICATION.md` and `docs/CURRENT-STATE.md`; this file is the checklist.

## 1. Application lifecycle (`gods-eye-view/application`)

- `createApplication({ createScene, createControls, createData, createTools })`
  is inert until `start()`; importing constructs nothing.
- Constructors receive prior components + `{ signal, defer }`; return object or
  promise. Register `defer(cleanup)` immediately after acquiring a resource.
- Teardown order: **tools → controls → data → scene** (reverse within phase).
- `start()`/`destroy()` return the same promise on repeat calls; `destroy()` is
  terminal, aborts the shared signal, waits for in-flight constructors.
- `getState()` → frozen `{ status, phase }`; status ∈ `created | starting |
  ready | destroying | destroyed | failed`. `subscribe()` reports current
  snapshot immediately; listener failures can't interrupt lifecycle.
- Constructor failure runs full cleanup then rejects; cleanup failures
  aggregate into `AggregateError`.

## 2. Layer factories (`src/layers/*/index.js`)

- Each layer exports `create<Name>Layer(deps)` — per-instance state, keyed
  records, render state, selection, lifecycle. No module-level shared state.
- The standalone entry supplies: scene services, picking, terrain/floor,
  camera, trail/focus, presentation, and the source adapter.
- Source configured before `init`; replacing a source while initialized is
  rejected. Destruction aborts pending work; late results never publish.

## 3. Source/snapshot contract

- Snapshots separate **coverage**, **completeness**, **freshness**.
- Invalid/malformed non-empty snapshot → keep last accepted display.
- Partial aircraft snapshot → retain absent contacts ≤ 5 min before eviction.
- Empty/failed observation → preserve warm data + feed-health warning +
  first-connect grace.
- Source epochs stay source epochs; receipt never mints freshness.
- Sources accept `signal` and check it **after** body parsing.
- Arbitrary HTTP response bodies are never surfaced as diagnostics; failures
  have bounded, known messages.

## 4. Geospatial services (`src/search`)

- `createStandaloneApplication({ geospatial })` accepts `endpoints` +
  `providers`. Endpoints are developer configuration — never derived from
  page queries or model arguments.
- `reverseGeocode(lat, lon, {signal})`, `textSearch(query, point, {signal})`,
  `nearby(point, {signal})`, `route(coords, profile, {signal})`.
- Routes return `{ geometry, distanceM, durationS }`; unavailable → `null`
  (direct-line fallback stays explicitly labelled).
- Node adapters (`googlePlacesContextProxy`, `overpassProxy`,
  `regionalBriefProxy`) take construction-time config; request parameters
  cannot choose upstream URLs.

## 5. Voice (`src/voice`)

- Backend contract: `requestToken({ tier, signal })`,
  `negotiate({ offerSdp, credential, signal })`.
- Only the short-lived client secret reaches the SDP endpoint; stop/teardown
  aborts pending connections; restart mints a fresh secret.
- Model choices come from server configuration; unknown model IDs get the
  conservative cost estimate.

## 6. Browser build

- `build/html` expands an allowlist of component markers from
  `src/ui/templates`; unknown names cannot read arbitrary paths.
- `vite.config.js` + `vite-plugin-cesium`; Cesium external for package
  consumers — host supplies the same instance app-wide.
