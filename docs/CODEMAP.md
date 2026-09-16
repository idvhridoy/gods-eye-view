# CODEMAP.md — Module Index & God Nodes

Structural index. For contracts see `docs/SPEC.md`; for wiring detail see
`docs/APPLICATION.md`. The `exports` map in `package.json` is the public API
surface; `scripts/package-boundaries.json` gates cross-package imports.

## God nodes (highest fan-in)

| Node | Role |
| --- | --- |
| `src/standalone/application.js` | Composition root — picks all implementations |
| `src/app/application.js` (`./application`) | Lifecycle controller |
| `src/app/viewer.js` (`./application/viewer`) | Cesium viewer construction |
| `src/main.js` | Browser entry |
| `src/ui.js` / `src/ui/` | UI facade → shell/panels |
| `src/sources/live/index.js` (`./sources/live`) | Live snapshot/history adapters |
| `server/providers/live.js` (`./server/providers/live`) | Same-origin feed routes |

## Package exports (selected)

| Export | File | Purpose |
| --- | --- | --- |
| `./application` | `src/app/application.js` | `createApplication` |
| `./application/scene|controls|data|tools` | `src/app/*.js` | Phase constructors |
| `./application/services|requests|sources|errors|chrome` | `src/services/*.js`, `src/app/*.js` | Composed services/HTTP |
| `./layers/flights` | `src/layers/flights/` | Civil flights (OpenSky) |
| `./layers/military` | `src/layers/military/` | Military flights (adsb.lol) |
| `./aircraft` | `src/layers/aircraft/` | Shared aircraft mechanics + registry |
| `./layers/vessels` | `src/layers/vessels/` | AIS vessels |
| `./layers/satellites` `./layers/launches` | `src/layers/satellites\|launches/` | Space catalog/missions |
| `./layers/earthquakes` `./layers/firms` | `src/layers/*` | USGS quakes, NASA FIRMS fires |
| `./layers/installations` `./layers/awareness` | `src/layers/*` | Sites + proximity context |
| `./layers/traffic` `./layers/bikeshare` | `src/layers/*` | TomTom flow, GBFS stations |
| `./layers/cctv` `./layers/alpr` `./layers/radio` | `src/layers/*` | Cameras, ALPR dots, radio |
| `./layers/submarine-cables` | `src/layers/submarineCables/` | TeleGeography cables |
| `./maps/*` | `src/maps/` | controller/catalog/imagery/terrain/google3d/defaults |
| `./search` | `src/search/index.js` | Geospatial service composition |
| `./voice/*` | `src/voice/` | controller/control/realtime-backend/commands/cost/actions |
| `./ui/*` | `src/ui/` + loose roots | shell/panels/hud/cockpit/effects/layout/input… |
| `./scenes` | `src/scenes/director.js` | Scene director |
| `./annotations` | `src/annotations/index.js` | Annotation layer |
| `./context` | `src/data/contextStore.js` | Share/settings store |
| `./server/providers/*` | `server/providers/*.js` | Node proxies (node condition) |
| `./server/standalone/key-setup` | `server/standalone/key-setup.js` | POWER UP key writer |
| `./build/vite` `./build/html` | `build/*.js` | Build helpers |
| `./infrastructure*` | `src/data/*.js` | Local geojson datasets + LOD |

## Test layout

`src/**/*.test.mjs` colocated with sources; runner =
`scripts/run-unit-tests.mjs` (`npm test`). QA browser harnesses =
`scripts/qa-*.mjs` (puppeteer). Boundary gate =
`scripts/check-package-boundaries.mjs`.

## Regeneration

When adding a package export: update `package.json#exports`,
`scripts/package-boundaries.json`, and this file.
