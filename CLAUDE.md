# CLAUDE.md — Agent Entrypoint

God's Eye View: a real-time intelligence console for planet Earth. Photorealistic
3D globe (Cesium), live aircraft/ships/satellites/earthquakes/CCTV/traffic, and
hands-free voice control via a realtime AI agent. Runs in a browser.

## Commands

| Command | Purpose |
| --- | --- |
| `npm ci` | Install locked dependencies |
| `npm run doctor` | Environment/setup check (Node version, keys, ports) |
| `npm run dev` | Vite dev server |
| `npm run dev:secure` | Dev server over HTTPS (`./scripts/dev-secure.sh`) |
| `npm run build` | Production build (`vite build`) |
| `npm run preview` | Preview the production build |
| `npm test` | Unit suite (`scripts/run-unit-tests.mjs`, `*.test.mjs`) |
| `npm run test:track` | Regression tracking |
| `npm run check:boundaries` | Package boundary gate (`scripts/package-boundaries.json`) |
| `npm run format` / `format:check` | Prettier via `scripts/format.mjs` |

**Node:** `>=24.14.0 <25 || >=26 <27` (see `engines` in `package.json`).

## Layout

- `src/` — browser application (ESM). Layers under `src/layers/<name>/` each
  expose a package entry (`index.js`) with a per-instance factory.
- `src/app/` — `createApplication` + scene/controls/data/tools constructors.
- `src/standalone/` — standalone wiring (one app per page).
- `src/search/`, `src/services/`, `src/voice/`, `src/ui/`, `src/maps/`,
  `src/scenes/`, `src/annotations/` — domain modules.
- `server/` — Node providers/proxies (live feeds, CCTV, places, OpenAI realtime,
  overpass, terrain…). `server/standalone/` — dev server pieces.
- `scripts/` — QA harnesses (`qa-*.mjs`), boundary check, format, doctor.
- `config/` — CCTV source packs (JSON). `tools/` — render/heading utilities.
- `pinokio/` — Pinokio launcher scripts.

## Rules

- No framework: vanilla JS + Cesium. Keep modules dependency-injected; a
  factory receives scene/services, never reaches into globals it doesn't own.
- Respect `docs/CODE-BOUNDARIES.md` and `scripts/package-boundaries.json`;
  run `npm run check:boundaries` after touching cross-module imports.
- Every feature ships with `*.test.mjs` coverage where a pure/testable core
  exists; run `npm test` before claiming done.
- Secrets: never hardcode keys. `GOOGLE_MAPS_API_KEY` and `CESIUM_ION_TOKEN`
  are client-exposed by design; everything else stays server-side
  (`.env.example` documents each variable). `.env` is gitignored.
- Cancellation: sources take `signal`, check it after body parsing, and late
  results must never publish into a disposed layer.
- One standalone app per page; `src/standalone` holds page-scoped state.

## Deeper context

- `docs/ARCHITECTURE.md` — system topology and data flow
- `docs/SPEC.md` — contracts; `docs/INVARIANTS.md` — non-negotiables
- `docs/CODEMAP.md` — module index; `docs/SUMMARY.md` — lazy-load map
- `AGENTS.md` — persistent agent rules; `responses/` — session transcripts
