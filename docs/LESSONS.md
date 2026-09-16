# LESSONS.md — Postmortem Reflections (append-only)

Newest entries at the top. Format: date, context, what happened, the rule
that prevents recurrence.

---

## 2026-09-14 — Docs bootstrap

**Context:** Repository lacked the standard AI context layer (no CLAUDE.md,
AGENTS.md, or `docs/` context suite).

**What happened:** Added the ASL documentation architecture on top of the
existing human docs (README, TESTING, DATA_SOURCES, docs/*). Existing
`docs/CURRENT-STATE.md` is dense — future sessions should read
`docs/SUMMARY.md` first and lazy-load detail files.

**Rule:** Keep GitHub-standard files (CONTRIBUTING, SECURITY, CHANGELOG,
LICENSE) in root — GitHub and inbound links depend on their location —
while agent context lives under `docs/`.
