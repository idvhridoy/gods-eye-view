# PLAN.md — Master Roadmap

Living roadmap for God's Eye View. The feature backlog lives in the GitHub
issue tracker; this file tracks cross-cutting engineering phases.

## Phase status

| Phase | Theme | Status |
| --- | --- | --- |
| P0 | Open-source release — keyless boot, Pinokio installer, docs | ✅ Done (v0.1.x) |
| P1 | Package extraction — `createApplication`, layer factories, `exports` map | ✅ Done |
| P2 | Service composition — geospatial/search, voice backend, provider adapters | ✅ Done |
| P3 | Hardening — boundary gate, cancellation contracts, key handling | 🟡 Ongoing |
| P4 | Coverage & correctness — traffic density, CCTV coverage, ALPR coverage | 🟡 Ongoing |
| P5 | Embeddable app — remove page-scoped standalone state | ⬜ Future |

## Active workstreams

1. **Traffic completeness** — dense-city viewport coverage lags on fast pans.
   Candidates: visible-segment priority, neighbor tile prefetch, adaptive dot
   cap, multi-phase progress chip. See `docs/KNOWN-ISSUES.md`.
2. **Panel persistence** — layout refactors can restore panels off-screen;
   needs stored-position clamping on mount. See `docs/KNOWN-ISSUES.md`.
3. **Server key split** — `GOOGLE_MAPS_SERVER_API_KEY` path exists; continue
   migrating server-side Google calls off the client-exposed key.
4. **Boundary enforcement** — keep `scripts/package-boundaries.json` current
   as `exports` entries are added; gate runs in CI.

## Working agreements

- One instance factory per layer; standalone wiring stays in `src/standalone`.
- Every PR: `npm test` + `npm run check:boundaries` + `npm run format` green.
- New sources register attribution and respect the cancellation contract.
- Update this file when a phase flips status; date-stamp changes in
  `docs/CHANGELOG_AI.md`.
