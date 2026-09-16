# docs/README.md — Documentation Index

## Start here (agent context layer)

| File | Purpose |
| --- | --- |
| [SUMMARY.md](./SUMMARY.md) | Lazy-loading context map — read first |
| [HANDOFF.md](./HANDOFF.md) | Inter-session state / resume point |
| [PLAN.md](./PLAN.md) | Master roadmap & phase plan |
| [SPEC.md](./SPEC.md) | Technical contracts |
| [INVARIANTS.md](./INVARIANTS.md) | Non-negotiable assertions (I1–I6) |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | System topology & data flows |
| [CODEMAP.md](./CODEMAP.md) | Module index, god nodes, exports |
| [SECURITY.md](./SECURITY.md) | Agent guardrails & secret classification |
| [LESSONS.md](./LESSONS.md) | Postmortem log (append-only) |
| [CHANGELOG_AI.md](./CHANGELOG_AI.md) | Agent mutation audit log (append-only) |

Root entrypoints: [README.md](../README.md) · [CLAUDE.md](../CLAUDE.md) ·
[AGENTS.md](../AGENTS.md) · transcripts in [responses/](../responses/)

## Engineering docs (pre-existing)

| File | Purpose |
| --- | --- |
| [APPLICATION.md](./APPLICATION.md) | `createApplication` contract & composition |
| [CURRENT-STATE.md](./CURRENT-STATE.md) | What the app currently does, per layer |
| [CODE-BOUNDARIES.md](./CODE-BOUNDARIES.md) | Package boundary rules |
| [INFRASTRUCTURE-LAYERS.md](./INFRASTRUCTURE-LAYERS.md) | Local dataset layers |
| [PERFORMANCE.md](./PERFORMANCE.md) | Perf budgets & techniques |
| [KNOWN-ISSUES.md](./KNOWN-ISSUES.md) | Active runtime issues |
| [opensky-auth.md](./opensky-auth.md) | OpenSky auth setup |
| [media/](./media/) | README assets |

## Root-level references (kept in root for GitHub)

[CONTRIBUTING.md](../CONTRIBUTING.md) · [SECURITY.md](../SECURITY.md)
(disclosure policy) · [CHANGELOG.md](../CHANGELOG.md) ·
[TESTING.md](../TESTING.md) · [DATA_SOURCES.md](../DATA_SOURCES.md) ·
[LICENSE](../LICENSE)

> Note: GitHub-standard files stay in root because GitHub surfaces them by
> path; agent context lives here under `docs/`.

## Sub-indexes

- [tools/README.md](../tools/README.md) — render/panorama utilities
- [public/models/README.md](../public/models/README.md) — 3D model assets
- [scripts/fixtures/voice/README.md](../scripts/fixtures/voice/README.md) — voice fixtures
- `src/data/local_data/*/README.md` — per-dataset provenance
