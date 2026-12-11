---
title: Account security foundation and December dependency maintenance
description: Phase 0/1 account security with revocable sessions, plus advisory-clearing Laravel and Guzzle updates across all three PHP projects.
releasedAt: 2026-12-11
type: Security
projects:
  - laravel-api-boilerplate
  - laravel-api-keys
  - laravel-coupon
  - website
requiresAttention: true
---

## Account security (Phase 0/1)

The boilerplate now enforces an authentication version per session, null
passwords with explicit first-password setup, operation-bound email
challenges, reauthenticated social linking, and complete login revocation.
Password setup/change/reset, ban, and logout-all revoke every personal access
token and invalidate outstanding OTPs, challenges, and password-reset tokens;
the current login is revoked too. Public password and social mutations reject
internal accounts, and admin APIs require an explicit `admin` ability.

New endpoints: `POST /auth/account/logout-all`, `GET /auth/account/security`,
`POST /auth/account/security-challenges`, and
`POST /auth/account/password`. Login codes cannot authorise password setup or
social-link changes. Matching provider email no longer auto-links; an unlinked
provider returning a known email responds `409 social_link_required`.

See [Account Security](/docs/account-security) for endpoints, error codes,
limits, and upgrade notes.

### Upgrade impact

- `password` becomes nullable; the migration adds `auth_version` and challenge
  metadata, and deletes old OTPs and personal access tokens.
- Existing sessions have no version and must sign in again.
- Social auto-linking by email is removed.
- Quiesce old app/worker instances during cutover; do not run mixed enforcement.
- `migrate:rollback` refuses to restore `NOT NULL` while null passwords exist.

## Dependency maintenance

Removed every known advisory from the three PHP lockfiles without leaving the
current majors or changing `composer.json`:

| Project | Advisories before | After | Key versions |
|---|---|---|---|
| `laravel-api-boilerplate` | 57 (12 packages) | 0 | Laravel 13.46.0, Guzzle 8.7.0 |
| `laravel-api-keys` | 24 | 0 | Laravel 13.46.0, Guzzle 8.7.0 |
| `laravel-coupon` | 24 | 0 | Laravel 13.46.0, Guzzle 8.7.0 |

The boilerplate update also refreshed Symfony 7.4.26, `league/commonmark`
2.10.12, `nesbot/carbon` 3.15.2, `phpseclib` 3.0.x, `lcobucci/jwt`, and
`laravel/mcp` within their existing constraints. Advisory matches are not
confirmed application exploits; consumers should refresh their own locks.

## Verification

- `composer audit --locked`: no advisories in all three projects.
- Boilerplate `composer test`: 330 passed, 7 skipped (1016 assertions).
- Keys and coupon test suites pass at their updated locks.
- Website builds and internal link checks pass after the documentation sync.
