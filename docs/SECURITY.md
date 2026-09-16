# docs/SECURITY.md — Agent Guardrails & Secret Handling

Engineering-facing security rules for working in this repo. For the public
vulnerability disclosure policy, see the root `SECURITY.md`.

## Secret classification

| Key | Scope | Notes |
| --- | --- | --- |
| `GOOGLE_MAPS_API_KEY` | **Client-exposed** | In browser bundle by design; restrict by HTTP referrer + API scope (Map Tiles, Geocoding). |
| `CESIUM_ION_TOKEN` | **Client-exposed** | In bundle by design; scope in ion dashboard. |
| `GOOGLE_MAPS_SERVER_API_KEY` | Server-only | Places + Street View fallback; restrict by server IP. Falls back to client key if unset. |
| `OPENAI_API_KEY` | Server-only | Realtime token minting; never reaches the browser. |
| AISStream / OpenSky / NASA FIRMS / TomTom keys | Server-only | Used inside `server/providers/*`. |
| Everything else in `.env.example` | Server-only unless documented | Default posture: server-side. |

## Rules

1. `.env` is gitignored; `.env.example` holds names + placeholders only.
   The in-app POWER UP panel writes `.env` with owner-only permissions
   (or `pinokio/ENVIRONMENT` under the launcher). Externally supplied keys
   are shown as configured and never touched.
2. Never log, echo, or commit secret values. Never put secrets in share
   links, diagnostics, or test fixtures.
3. Upstream URLs are construction-time config. Request parameters must not
   select arbitrary endpoints (`src/search`, `server/providers/*`) —
   this blocks SSRF through the proxies.
4. `build/html` expands an **allowlist** of template markers; never widen it
   to accept caller-supplied names/paths (path traversal).
5. Only the short-lived client secret reaches the voice SDP endpoint;
   the minted `OPENAI_API_KEY` never leaves `server/providers/openai*`.
6. Proxy error responses are bounded known messages — don't surface raw
   upstream bodies to clients.
7. Places cost endpoint supports opt-in per-IP rate limiting
   (`*_RATE_LIMIT` envs) — recommend setting it when self-hosting publicly.

## Review checklist (agent changes)

- [ ] No new secret reaches the browser bundle.
- [ ] New proxies take construction-time endpoints only.
- [ ] New fetch paths accept `signal` and bound their error output.
- [ ] New file reads/template expansions are allowlisted.
- [ ] `.env.example` updated for new variables, marked CLIENT vs SERVER.
