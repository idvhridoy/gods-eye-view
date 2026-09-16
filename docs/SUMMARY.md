# SUMMARY.md — Lazy-Loading Context Map

Read this first. Load detail files only when the task touches their area.

| If the task touches… | Read | Then maybe |
| --- | --- | --- |
| App startup, lifecycle, DI | `docs/APPLICATION.md` | `src/app/*`, `src/standalone/*` |
| What the app currently does | `docs/CURRENT-STATE.md` | specific layer dir |
| Module/import rules | `docs/CODE-BOUNDARIES.md`, `scripts/package-boundaries.json` | `docs/CODEMAP.md` |
| A data layer (flights, CCTV…) | `src/layers/<name>/`, `DATA_SOURCES.md` | `server/providers/<name>.js` |
| Dataset layers (dams, cables…) | `docs/INFRASTRUCTURE-LAYERS.md`, `src/data/local_data/` | — |
| Voice control | `src/voice/`, `server/providers/openai*` | `docs/SPEC.md` §5 |
| Search/geocode/route | `src/search/`, `docs/APPLICATION.md` §Geospatial | `server/providers/places|overpass|regional` |
| Keys/env/setup | `.env.example`, root `SECURITY.md`, `docs/opensky-auth.md` | `docs/SECURITY.md` |
| Performance | `docs/PERFORMANCE.md` | `src/renderGovernor.js`, QA scripts |
| Bugs/regressions | `docs/KNOWN-ISSUES.md` | `TESTING.md` |
| Testing | `TESTING.md`, `scripts/run-unit-tests.mjs` | `scripts/qa-*.mjs` |
| Contracts & invariants | `docs/SPEC.md`, `docs/INVARIANTS.md` | — |
| Roadmap | `docs/PLAN.md`, GitHub issues | — |
| Handoff/resume | `docs/HANDOFF.md` | `responses/` transcripts |

## 30-second brief

Cesium globe + live public feeds (aircraft, ships, sats, quakes, fires,
traffic, CCTV, radio, launches) + OpenAI Realtime voice agent. Vanilla ESM,
no framework. `createApplication` composes four constructors; each data layer
is a per-instance factory under `src/layers/`; Node proxies under
`server/providers/` hold server secrets. Invariants: total cancellation,
bad-data-never-clears-good, secrets stay server-side, inert construction,
identity survives refresh, attribution is load-bearing.
