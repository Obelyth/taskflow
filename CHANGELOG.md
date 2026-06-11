# Changelog

All notable changes to EgoTaskFlow v2 are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-06-09

First release of the v2 rebuild — a fresh Next.js app and a from-scratch Apps Script backend, fully decoupled from the legacy `live-taskflow-priv` project.

### Added

- **Claim-gated collection pool.** Claiming N hours of a task locks the whole task (all rigs) for everyone else and opens a completion window of 2×N hours (the "50% lockout"). A 1-minute sweep auto-returns expired claims; owners can extend (reason required, max 2 extensions, +N each) or complete. Completing reports actual hours recorded vs claimed, and the difference returns to the pool.
- **Over-collection guarantee.** Claimed and consumed hours stay subtracted from the pool until the Redash remaining-hours delta proves they landed — delta-based reconciliation, not timestamps. An expired-but-unswept claim stays locked, never reopened early.
- **Task submission → approval → release flow.** Collectors propose tasks at `/submit` via a structured form (action category taxonomy, object property, scope, area, auto-drafted description). An admin (`/admin`, password-gated) approves — making the task private to the submitter — then releases it to the shared pool with custom required hours.
- **End-of-day reset + reconciliation gate.** A daily 4:30 PM MXT trigger releases all active claims and flags them; a blocking "Finish yesterday first" gate forces actual-hours reconciliation before any new claim.
- **Per-collector stats** (`/me`) — weekly and all-time, computed directly from the Task Claims log with no separate bookkeeping.
- **Self-contained Apps Script backend** (`apps-script/Code.gs`, ~700 lines) bound to one Google Sheet (Collectors, `Task Actuals | Redashpull` pool, Task Claims, Task Claims Archive, Task Submissions). Atomic claiming via `LockService`, one-call setup (`setupEgoTaskFlowSheets`), trigger installers, and 11 pure-logic tests (`runAllClaimTests`, 11/11 passing). Full step-by-step in [SETUP.md](SETUP.md).
- **In-memory mock backend** (`lib/mockBackend.ts`) mirroring GAS semantics — auto-activates when `GOOGLE_SCRIPT_URL` is unset, so the whole app runs locally with zero backend.
- **Installable PWA shell** — standalone manifest, service worker, generated icon + apple-icon, iOS full-screen meta, safe-area insets. Sticky glass app bar with brand mark and identity chip; modals become bottom-sheets on mobile (grab handle, sticky actions, internal scroll); 16px inputs to prevent iOS zoom.
- **Desktop left-rail navigation** (workstation feel) alongside the mobile floating glass dock, sharing one `NAV_ITEMS` source so the two can't drift. Pool rows gained hairline separators with a colored status tick, plus a sort control (Default / A–Z / Z–A / Most time left / Least time left).

### Security

- Pinned Next.js to the current release in the 15.1.x line; bump when upstream ships patches and rerun `npm run typecheck && npm run test:gas && npm run build` before deploying.
- The Apps Script `/exec` URL and admin password live server-side only (Next.js route handlers proxy every call); the browser never sees either. `ADMIN_PASSWORD` defaults to `3121` — rotate before going live, or let the monthly `rotateAdminPassword` trigger replace it.

### Fixed

- **Live refresh:** collectors (60s) and the submission catalog (5m) now poll — and refetch on app focus — so Google Sheet edits to the roster or dropdowns show up without a hard reload. Previously a 5–10 minute `staleTime` with no `refetchInterval` hid them.
- Mock backend warnings math (`pendingReconcileHold`) aligned with `Code.gs`, mock submissions re-seeded with valid catalog values, and stale documentation (legacy-project references, test count, component list, port note) corrected during the baggage audit. `ADMIN_PASSWORD` added to `.env.example`.

### Changed

- **Backend rewritten from scratch** as one clean, self-contained `Code.gs` — no legacy cruft, stats computed straight from the Task Claims log, seeded with the 38 Apollo OTS approved tasks.
- **Submission form refined:** action categories replaced with a 7-class manipulation taxonomy (PNP / TMM / CRI / AOM / DOM / GFM / NPA), object properties replaced with a curated list plus an "Other" free-text option, and the Tool/Method and Time-of-day fields dropped. Auto-draft and validation updated to match.
- **Baggage cleanup:** an adversarially-audited pass removed 38 confirmed-dead items — vestigial catalog fields, the unreachable `getMyClaim` chain, unused types and helpers, and a dead lint script — verified with clean `tsc`, green build, and 11/11 backend tests.

[Unreleased]: https://github.com/ShootJackal/egotaskflow-v2/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/ShootJackal/egotaskflow-v2/releases/tag/v2.0.0
