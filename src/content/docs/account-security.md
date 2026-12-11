---
title: Account Security
description: Authentication-version revocation, operation-bound email challenges, explicit social linking, and internal-account protection.
section: Authentication
order: 6
---

# Account Security

Phase 1 adds shared authentication-version enforcement, nullable passwords with
first-password setup, operation-bound email challenges, explicit social linking,
and complete login revocation. Email changes, recovery codes, and admin
maintenance endpoints remain planned — see the
[implementation plan](https://github.com/mrsuner/laravel-api-boilerplate/blob/main/docs/account-access-maintenance-plan.md)
for the open phases.

## Authentication version and revocation

Every product session records `auth_version.web` and a random login context.
Protected requests require an active user and a matching version; a session
without one must sign in again. Bearer authentication uses a persistent Sanctum
token. Admin APIs additionally require an explicit `admin` ability — a wildcard
token or a public cookie never grants admin access.

Password setup/change/reset, ban, and logout-all increment the user version,
clear remember-me credentials, revoke every personal access token (including
admin tokens), and invalidate login OTPs, security challenges, and password-reset
tokens. The operation's current login is revoked too. Unban does not resurrect
credentials. Issuance and revocation share the same user row lock.

## Account endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/account/logout-all` | Revoke every login; no password re-entry required. |
| GET | `/api/v1/auth/account/security` | Return `has_password`, `email_verified`, `social_providers`, `security_otp_enabled`. |
| POST | `/api/v1/auth/account/security-challenges` | Issue a `password_setup`, `social_link`, or `social_unlink` challenge. |
| POST | `/api/v1/auth/account/password` | Set the first local password for a passwordless account. |

## Security challenges and first password

`POST /api/v1/auth/account/security-challenges` accepts `purpose` and, for
social operations, `provider`. The recipient is always the current verified
address; the request cannot choose an email. The response contains
`data.challenge_id` and `data.expires_at`, never the code. Delivery is queued,
and the database stores only an HMAC digest.

Sensitive mutations accept **either** `current_password` or `challenge_id` plus
`challenge_code`. A challenge is bound to the user, login context, operation,
provider, and authentication version. It expires after 10 minutes by default,
allows five attempts, and can be consumed once. Failed attempts commit before
the error is returned; reissuing does not reset the account's attempt budget.

For an account whose `password` is null, use
`POST /api/v1/auth/account/password` with `password`,
`password_confirmation`, `challenge_id`, and `challenge_code` issued for
`password_setup`. The endpoint cannot overwrite an existing local password.
Success applies the configured [password policy](./password-policy), revokes
all logins, writes a security event, and sends a change notification.

Public password authentication must be enabled for setup or password reauth.
Security email is configured independently: disabling login OTP does not
disable security email for social-only users. An unverified address must
complete [email verification](./email-verification) first.

## Social account ownership

An already linked `(provider, provider_id)` logs in normally. A previously
unlinked provider whose email matches an existing account returns
`409 social_link_required`; the client must sign in to that account and start
explicit linking. Matching profile email no longer adds an authentication
method. New trusted-provider accounts have a null password and verified email.

Link initiation and unlink both require a sensitive credential. The link
callback requires the opaque single-use `state` issued at initiation and the
same login context; states expire after 10 minutes and cannot cross users,
providers, versions, or contexts. At least one enabled login method must remain
after unlink — if the only fallback is a password, the user must prove it.

## Internal accounts

`boilerplate.auth.security.protected_roles` defaults to `['admin']` and
`protected_permissions` can add project-specific capabilities. Public password
setup/change/reset and social link/unlink reject protected accounts. Public
forgot-password returns the same generic response without issuing an internal
reset link, and a token created before promotion cannot reset an internal
account. Normal product login, security status, and logout-all stay available
without granting admin access.

## Configuration and errors

| Setting | Default |
|---|---|
| `AUTH_SECURITY_OTP_ENABLED` | `true` |
| `AUTH_SECURITY_CHALLENGE_MINUTES` | `10` |
| `AUTH_SECURITY_ISSUE_MAX` | 3 issues per account per 10 minutes |
| `AUTH_SECURITY_VERIFY_MAX` | 10 attempts per account per 10 minutes |
| Per-challenge attempts | 5 |
| Challenge issue IP limiter | 10 requests per 10 minutes |
| Sensitive mutation IP/account limiter | 20 requests per 10 minutes |
| Password reset/change IP/account limiter | 10 requests per 10 minutes |

Domain failures add `error_code` to the normal envelope:

| Code | Status | Meaning |
|---|---|---|
| `account_inactive` | 403 | User disabled. |
| `email_unverified` | 403 | Security email requires verification first. |
| `protected_account` | 403 / 422 | Public mutation targets an internal account. |
| `invalid_security_credentials` | 422 | Wrong password or challenge code. |
| `security_rate_limited` | 429 | Account/challenge budget exhausted. |
| `security_otp_disabled` | 404 | Security email is disabled. |
| `password_already_set` | 422 | Account already has a local password. |
| `invalid_social_state` | 422 | Link state is invalid or expired. |
| `social_identity_linked` | 422 | Provider already linked to another user. |
| `last_authentication_method` | 422 | Unlink would remove the last method. |
| `social_link_required` | 409 | Matching email exists; sign in before linking. |

The daily `auth-prune-challenges` schedule removes expired challenge, OTP, and
state records after 24 hours. Run the scheduler and a queue worker in
deployment; use asynchronous queues so forgot-password timing does not reveal
whether an account exists. Audit payloads redact challenge, code, state,
grant, and retry keys.

## Upgrading existing deployments

Phase 1 is a **breaking change** for existing data:

- `password` becomes nullable; new passwordless accounts store `null`.
- The migration adds `auth_version` and challenge metadata, and deletes old
  OTPs and personal access tokens. Existing sessions have no version and must
  sign in again.
- Social auto-link by email is removed. A matching email now returns
  `social_link_required`.
- Quiesce old app/worker instances during cutover; do not run mixed enforcement.
- `migrate:rollback` refuses to restore `NOT NULL` while null passwords exist.
  Prefer a forward fix.

See the
[full operational notes](https://github.com/mrsuner/laravel-api-boilerplate/blob/main/docs/account-security.md)
for the offline internal-maintenance procedure and migration checklist.
