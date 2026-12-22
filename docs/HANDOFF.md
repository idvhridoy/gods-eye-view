# HANDOFF.md — Inter-Session State

Update this at the end of any multi-session task so the next session resumes
without re-discovery. Keep it short — current state, next action, gotchas.

## Current state (2026-09-15)

- Deps installed (`npm ci`, 123 pkgs, 0 vulns). Dev server verified on :4173.
- **Portable Node v24.21.0** lives in `.tools/node/` (gitignored) — system
  Node is v22, too old for `engines`. Prefix commands with
  `export PATH="$PWD/.tools/node:$PATH"` in Git Bash.
- `.env` not present; app runs keyless: Esri imagery, terrain, satellites,
  earthquakes, CCTV, radio, launches, simulated traffic. Flights/vessels/
  fires/voice off until keys added (POWER UP panel or `.env`).

## Next actions

- To restart dev server: `export PATH="$PWD/.tools/node:$PATH" && npm run dev`.
- Optional keys via in-app POWER UP panel or `.env` (see `.env.example` for
  CLIENT vs SERVER classification).

## Gotchas

- esbuild/puppeteer postinstall scripts were blocked by npm allowScripts —
  fine for dev; run `npm install-scripts approve` if QA harnesses
  (puppeteer) are needed.
- Windows: `npm run dev:secure` and `opensky:import` are shell scripts —
  run under Git Bash, not PowerShell.
- One standalone app per page; reload to restart.
- Panel positions persist in localStorage — off-screen panel workaround is
  in `docs/KNOWN-ISSUES.md`.
