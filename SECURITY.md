# Security

TaskFlow v2 is a private repository and an internal tool for the EGO collection crew. It is not a public service and carries no OSS license — proprietary, internal tooling only.

## Reporting

If you find something, tell me directly: open a GitHub issue with the `security` label, or contact me (@ShootJackal) if the report exposes data, credentials, or the backend URL. Tell me where it lives (Pool / Submit / Admin / Stats / Backend), how to reproduce it, and what an attacker could do with it.

## What's actually in place

These are the controls that exist in the code, not aspirations:

**Authentication**
- Email + password login. Passwords are SHA-256 hashed and stored in column F of the Collectors sheet with white-on-white font so they're not readable from the sheet UI.
- Stateless auth tokens derived from `sha256(email + ":" + storedHash + ":egov2")`. Changing a password invalidates the prior token.
- Default password for newly seeded collectors is `1234`; sign-up and password-reset flows let collectors replace it.
- Google sign-in (Google Identity Services) for collectors whose email matches a roster entry. The server verifies the GIS credential against Google's `tokeninfo` endpoint (audience + `email_verified`) before issuing an app token; nothing trusts the client-side decode.

**Admin password**
- Stored in the GAS Script Property `ADMIN_PASSWORD`. **Do not leave it on the default `3121`.**
- Auto-rotated monthly by `rotateAdminPassword` (trigger installed via `installAdminRotationTrigger`); new value emailed to `ADMIN_ROTATION_EMAIL`.

**Backend URL boundary**
- `GOOGLE_SCRIPT_URL` is read only inside Next.js route handlers (server-side). Never prefixed with `NEXT_PUBLIC_`. The browser only talks to `/api/*` on this site; the Apps Script `/exec` URL is never sent to the client.

**Browser hardening**
- `next.config.mjs` ships: GIS-compatible CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` (including `display-capture=()`), HSTS.
- Per-user forensic watermark (`components/Watermark.tsx`) tiles the signed-in collector's email across every screen. Web browsers cannot block OS-level screen capture — the watermark is for attribution, not prevention.
- `app/robots.ts` disallows crawling; root layout sets `robots: noindex, nofollow`.

**GAS sheet hardening**
- Claim writes self-heal the cell number format (`assertPlainNumberFormats_`) so an accidental Duration/Date format on a numeric column can't zero `ExpiresAtMs` and break auto-return.
- Frontend derives expiry from `claimedAt + 2× window` when the backend payload's `expiresAtMs ≤ 0`, so the countdown stays accurate against the same class of bad data.

**Repository**
- Private. No OSS license. License file declares proprietary, all rights reserved.
- CODEOWNERS routes every change to @ShootJackal.

## Next.js version pin

`package.json` pins Next.js to a current release. Bump it when upstream ships patches and rerun the test suite (`npm run typecheck && npm run test:gas && npm run build`) before deploying.

## What is *not* in place (and shouldn't be claimed)

- No SOC2/HIPAA/etc. attestation.
- No third-party security audit.
- No bug bounty.
- No anti-screenshot guarantee (web can't do that — the watermark is the deterrent).
- Anyone on the roster who installs the PWA on a device can read the pool. There's no MDM, no device pinning, no kill-switch.
