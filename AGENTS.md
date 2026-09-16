# AGENTS.md — Persistent Agent Rules

Applies to every AI/coding agent working in this repository (Devin, Claude,
Windsurf, Cursor, Copilot, …). Read `CLAUDE.md` for commands and layout.

## Session protocol

1. **Auto-archive responses.** After completing a substantive task, write a
   short transcript/artifact to `responses/YYYY-MM-DD-HHMMSS-<topic>.md`
   (what changed, why, verification evidence).
2. **Log agent-visible changes** in `docs/CHANGELOG_AI.md` (append-only).
3. **Record lessons** in `docs/LESSONS.md` when you hit a non-obvious
   postmortem-worthy issue (append-only).
4. **Update `docs/HANDOFF.md`** at the end of multi-session work so the next
   session resumes without re-discovery.

## Hard rules

- **Verify before claiming done.** Run `npm test`, `npm run check:boundaries`,
  and `npm run format:check` for code changes; cite output, not vibes.
- **No mass/bulk deletion** without explicit user confirmation (triple-lock):
  no `rm -rf`, `Remove-Item -Recurse`, `git clean`, `git reset --hard`,
  wildcard deletes. List items and ask first.
- **No secrets in code or commits.** Keys live in `.env` / env vars / Keychain
  (see `docs/SECURITY.md`). Never log secret values.
- **No new dependencies** without justification; prefer existing deps
  (cesium, satellite.js, mgrs, pbf, @mapbox/vector-tile).
- **Don't break the boundary gate** — `scripts/package-boundaries.json` is
  enforced by `npm run check:boundaries`.

## Code conventions

- ESM (`"type": "module"`), Prettier via `npm run format`, no TypeScript.
- Layer factories: `create<Name>Layer({ ...deps })` per instance; the
  standalone entry supplies scene services and sources.
- Abort/cleanup contract: forward `signal`, register `defer(cleanup)` after
  each acquired resource, teardown order is tools → controls → data → scene.
- Malformed snapshots preserve the last accepted display; failed refreshes
  keep warm data; late responses never publish.
- Attribution is load-bearing: every source registers its attribution; do not
  strip provider credits.

## Definition of done

1. Feature/fix implemented per `docs/SPEC.md` contracts.
2. Unit tests added/updated; `npm test` green.
3. `npm run check:boundaries` green; `npm run format` applied.
4. Relevant `docs/` files updated (CURRENT-STATE, KNOWN-ISSUES, etc.).
5. `responses/` transcript written; `docs/CHANGELOG_AI.md` appended.
