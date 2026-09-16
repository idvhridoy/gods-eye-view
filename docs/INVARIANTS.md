# INVARIANTS.md — Non-Negotiable Assertions

If a change violates any of these, the change is wrong. Tests and review
should treat violations as release blockers.

## I1 — Cancellation is total

Every async operation that outlives a user intent (feeds, searches, token
requests, model loads, trail fetches) accepts a `signal`, checks it after
await/body-parse, and its late result can never publish into a disposed or
replaced owner. Disable during load cannot leave a completed build hidden in
the scene.

## I2 — Bad data never clears good data

A malformed, empty, or failed observation preserves the last accepted display
and warm records. Failure states are bounded known messages; raw upstream
response bodies never reach UI diagnostics.

## I3 — Secrets never cross the boundary

Server-side keys stay server-side. Only `GOOGLE_MAPS_API_KEY` and
`CESIUM_ION_TOKEN` may reach the browser bundle (documented, restrictable).
Only the short-lived client secret reaches the voice SDP endpoint. Request
parameters can never select arbitrary upstream URLs or filesystem paths.

## I4 — Construction is inert

Importing a module or calling a factory starts no network request, creates no
viewer, and attaches no listeners. Work begins at `start()`/`init()` and ends
completely at `destroy()` — including queued presentation, listeners, and
subscriptions.

## I5 — Identity survives refresh

Refreshed records keep their Cesium/record identity while updating history;
selection survives refreshes without replaying click/announce events; stale
records expire by documented policy (e.g. ≤5 min for aircraft), not by luck.

## I6 — Attribution and honesty are load-bearing

Every source registers attribution (shown in the Data attribution popover).
Estimated data is labelled estimated: traffic is simulated along real roads,
CCTV poses and launch trajectories are coarse estimates, direct-line route
fallbacks are explicitly labelled. Unknown times stay unknown.

---

Violation handling: revert or fix before merge. If a legitimate exception is
required, document it here with owner sign-off and a dated note.
