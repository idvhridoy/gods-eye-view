# HANDOFF.md — Inter-Session State

Update this at the end of any multi-session task so the next session resumes
without re-discovery. Keep it short — current state, next action, gotchas.

## Current state (2026-09-14)

- Fresh clone of `idvhridoy/gods-eye-view` into `E:\D Drive\Hridoy\god_eye_views`.
- ASL documentation layer added (this file's siblings); no code changes made.
- `npm ci` has NOT been run yet in this checkout — `node_modules` absent.
- `.env` not present; app boots keyless (Esri imagery + keyless layers) once
  dependencies are installed.

## Next actions

- `npm ci && npm run doctor && npm run dev` for a first local run.
- Optional keys go through the in-app POWER UP panel or `.env`
  (see `.env.example` for CLIENT vs SERVER classification).

## Gotchas

- Node engine range is strict: `>=24.14.0 <25 || >=26 <27`. Node 25 is EOL —
  `npm run doctor` warns.
- Windows: `npm run dev:secure` and `opensky:import` are shell scripts —
  run under Git Bash, not PowerShell.
- One standalone app per page; reload to restart.
- Panel positions persist in localStorage — off-screen panel workaround is
  in `docs/KNOWN-ISSUES.md`.
