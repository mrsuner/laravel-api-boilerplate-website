---
title: PHP security patch and weekly dependency maintenance
description: Patched container runtimes and compatible Laravel, Firebase, HTTP client and website dependency updates.
releasedAt: 2026-11-23
type: Security
projects:
  - laravel-api-boilerplate
  - laravel-api-keys
  - laravel-coupon
  - website
requiresAttention: true
---

## Container security maintenance

Pinned the boilerplate's development and production PHP base image to `php:8.4.28-fpm-alpine`, the [November 19 security release](https://www.php.net/releases/8_4_28.php), replacing the floating `8.4` tag. The previously tested image ran PHP 8.4.27. Rebuild application images to adopt the patched runtime; changing a Dockerfile does not update running containers.

The [PHP changelog](https://www.php.net/ChangeLog-8.php#8.4.28) includes PHP-FPM request handling, worker lifecycle, status output and other runtime fixes. Exploit conditions depend on the front end, enabled features and deployment configuration. This maintenance identified an outdated runtime version, not a confirmed application exploit. The bundled FPM master runs as `www-data`, and its pool does not enable a status endpoint.

Updated both Compose templates from PostgreSQL 17.10 to [17.12](https://www.postgresql.org/docs/release/17.12/) and pinned the Redis 8.6 image line to 8.6.8. Existing PostgreSQL installations must review the [17.11](https://www.postgresql.org/docs/release/17.11/) and 17.12 upgrade notes: affected indexes, extensions, logical decoding configuration and incremental backups may need follow-up. These changes do not run maintenance on existing databases. Fresh-database validation does not certify an upgrade of existing data.

## Compatible dependency updates

- All three PHP projects: Laravel 13.42.0 → 13.43.0, Sanctum 4.4.0 → 4.5.0, PHPUnit 12.5.44 → 12.5.45, Guzzle 8.5.1 → 8.6.0, Promises 3.1.0 → 3.2.0 and PSR-7 3.4.0 → 3.6.0.
- Boilerplate: Firebase PHP 8.6.0 → 8.7.0, Laravel Firebase 7.2.1 → 7.3.0, Cloud Storage 2.6.1 → 2.7.0, Socialite 5.32.0 → 5.33.0 and Sail 1.70.0 → 1.71.0, with compatible support-library updates.
- Website: Astro 7.4.12 → 7.4.13 and daisyUI 5.8.1 → 5.8.2; refreshed compatible bundler, parser and HTTP dependencies. Both frontends updated Source Map JS 1.2.2 → 1.2.4.
- Kept Node.js 22.23.5, the existing PHP/Laravel support ranges and Laratrust 8.5.6. Breaking major upgrades remain separate work. Existing update PRs were reviewed; no duplicate PRs were created.

## Verification

- All 417 PHP tests passed on patched PHP 8.4.28: 295 boilerplate tests, 70 API Keys tests and 52 Coupon tests. The suites also passed on the existing local PHP 8.4.27 toolchain.
- Both package suites passed on Laravel 12 / PHP 8.2.36 and Laravel 13 / PHP 8.3.37; the boilerplate suite also passed on PHP 8.3.37.
- Composer manifest, lockfile, platform and Pint checks passed. Three Composer audits and both npm audits reported zero known advisories on November 23, 2026; Composer reported no abandoned packages. These package audits do not cover interpreter or database advisories.
- Both frontends passed clean npm installs and production builds on Node.js 22.23.5. All internal links in the website's 36 generated pages resolved.
- Playwright verified desktop documentation, Roadmap and package navigation; the latest Changelog entry and permanent-link reload; and mobile reading and navigation, with no page errors.
- Docker production and development builds and both Compose configuration checks passed. The production container initialized all four application caches, started PHP-FPM and passed its configuration check. Migrations completed against a disposable PostgreSQL 17.12 database, and the application passed a Redis cache round trip on Redis 8.6.8.

The boilerplate update was tested in an isolated worktree. Existing feature work, databases and services were preserved. No functional regressions were found within these checks.
