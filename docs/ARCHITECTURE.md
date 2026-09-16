# ARCHITECTURE.md — System Topology

```
┌────────────────────────────────────────────────────────────┐
│ Browser (Vite + Cesium, vanilla ESM)                       │
│                                                            │
│  src/main.js ──► src/standalone/application.js             │
│        │        (one app per page; page-scoped state)      │
│        ▼                                                   │
│  createApplication ── scene ──► controls ──► data ──► tools│
│        │               │           │          │       │    │
│        │            viewer/camera  catalog    layers  voice│
│        │            style/fx       register   sources scenes│
│        │                              │            annot. │
│        ▼                              ▼            │    │
│  src/ui/* (shell, panels, HUD, cockpit, radio…)      │    │
│  src/search/*  src/services/*  src/maps/*            │    │
└──────┼──────────────────────────────────────────────┼────┘
       │ same-origin /api/*                            │ WSS/HTTPS
       ▼                                               ▼
┌──────────────────────┐                    ┌──────────────────────┐
│ server/ (Node)       │                    │ External feeds       │
│  providers/live.js   │──► OpenSky/adsb.lol│ CelesTrak, USGS,     │
│  providers/vessels   │──► AISStream       │ Launch Library,      │
│  providers/cctv.js   │──► camera packs    │ DriveBC, TomTom,     │
│  providers/space.js  │──► CelesTrak/LL2   │ Overpass, OSRM,      │
│  providers/openai.js │──► Realtime tokens │ Nominatim, Google…   │
│  providers/*         │──► terrain/places/ │                      │
│                      │    overpass/radio  │                      │
└──────────────────────┘                    └──────────────────────┘
```

## Domains

- **`src/app/`** — `createApplication` lifecycle + the four constructors
  (`scene`, `controls`, `data`, `tools`). Inert until `start()`; teardown
  order tools→controls→data→scene.
- **`src/standalone/`** — composition root for the shipped app: picks
  implementations, reads `.env`-derived config, owns page-scoped state.
- **`src/layers/<name>/`** — one factory per layer: flights, military,
  vessels, satellites, launches, earthquakes, firms (fires), installations,
  awareness, traffic, bikeshare, cctv, alpr, radio, submarineCables.
- **`src/sources/`** — browser-side source adapters (e.g. `sources/live`
  for same-origin snapshot/history routes).
- **`src/data/`** — standalone adapters, local datasets (natural earth,
  neighborhoods, dams, datacenters, cables, CCTV ground heights).
- **`src/maps/`** — imagery/terrain/3D-tiles controllers + catalog.
- **`src/search/`** — geocode/reverse/text/nearby/route provider interfaces.
- **`src/voice/`** — Realtime controller, token/SDP backend, commands,
  actions, cost.
- **`src/ui/`** — shell, panels, HUD, cockpit, location, layers, map source,
  effects, radio, cctv controls, templates.
- **`src/scenes/`** — scene director (cinematic tours, persistence).
- **`src/annotations/`** — voice/drawn annotations (polygons, marks, routes).
- **`server/providers/`** — Node proxies: live feeds, vessels, cctv, space,
  firms, gbfs, traffic, places, overpass, regional, radio, openai, terrain,
  military-installations, local. Configured per instance; request params
  cannot pick upstream URLs.
- **`build/`** — `vite.js`, `application-html.js` (allowlisted template
  expansion). **`scripts/`** — doctor, boundary gate, format, QA harnesses.
- **`pinokio/`** — launcher install/start/update/reset scripts.

## Key data flows

1. **Live entity** — provider (server) → normalized snapshot → `sources/live`
   → layer keyed records → Cesium entities/models → selection/cards/HUD.
   Coverage/completeness/freshness tracked separately.
2. **Voice** — mic → Realtime controller → `requestToken` (server secret) →
   SDP negotiate (client secret) → tool calls → `gevActions` → app actions.
3. **Search/route** — UI/voice → `src/search` composed service → provider
   (Google/Photon/Nominatim/OSRM proxy) → normalized places/routes →
   annotations, HUD labels, navigation.
4. **Share link** — camera/style/layers/tracked target → serialized URL →
   restore path applies settings + resolves live target by identity.
