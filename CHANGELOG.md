# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Every release has its own section: the CI refuses a version tag without one
(`scripts/check-changelog.sh`).

## [Unreleased]

## [1.0.2] - 2026-12-31

### Added

- CI: the unit tests run on every pull request, on `main` and on every version tag, with Node.js 20 and 24.

### Fixed

- The README published on npm with 1.0.1 announced 600 requests per hour and 100 audit requests per day (300 per account): these are not the quotas of a free key. A free key allows 60 requests per hour and 5 audit requests per day, 10 per day for the whole account, with 2 active keys at most. The program itself has not changed.

## [1.0.1] - 2026-12-11

### Changed

- Published on npm: run it with `npx attackscout check example.com`.
- Package metadata: English description, repository, issue tracker and keywords.

### Fixed

- The link to create a free API key now opens the account page.

## [1.0.0] - 2026-12-04

### Added

- First stable release of the AttackScout command-line client: `attackscout check <domain>` runs the public audit of a domain and prints its grade (A to F), the SSL certificate, DNS and email (SPF, DKIM, DMARC) findings and the upcoming deadlines.
- Options `--json` (raw API result), `--fail-on none|ssl|email|any`, `--min-grade A..F` for CI pipelines, `--lang` (fr or en text), `--api-url`, `--timeout` and `--no-color`.
- Exit codes: 0 ok, 1 problem found, 2 usage, 3 API or network error, 4 quota reached.
- The API key is read only from the `ATTACKSCOUT_API_KEY` environment variable. No telemetry, nothing written to disk; the only data sent is the domain name, with the key, to attackscout.com.
- Node.js 20 or later, no runtime dependency. Runs from GitHub with `npx github:AttackScout/attackscout-cli check example.com`.

[Unreleased]: https://github.com/AttackScout/attackscout-cli/compare/v1.0.2...HEAD
[1.0.2]: https://github.com/AttackScout/attackscout-cli/compare/v1.0.0...v1.0.2
[1.0.1]: https://github.com/AttackScout/attackscout-cli/commit/2d72018fba55229a68465c14bcd2182e2c9f2c05
[1.0.0]: https://github.com/AttackScout/attackscout-cli/releases/tag/v1.0.0
