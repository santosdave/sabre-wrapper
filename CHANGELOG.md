# Changelog

All notable changes to `santosdave/sabre-wrapper` are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.0.1] - 2026-10-05

### Fixed
- `createBooking`, `cancelBooking` and every other write are no longer retried after a 429 or 5xx response, so a booking can never be created twice. Only reads (shop, price, getBooking, view, seats) are retried.

## [5.0.0] - 2026-10-05

### Added
- Laravel 11 and 12 support alongside Laravel 10.
- A replaceable HTTP client factory, so fakes and traffic recording can be plugged in (see `tests/FakeSabre.php`).
- First automated test suite (Orchestra Testbench): REST authentication, token reuse per account, stale-lock takeover, retry policy, service provider.

### Changed
- The first REST token is reused instead of a new token being requested per call.
- Tokens, the refresh lock and retry clean-up are kept per account (user and PCC), so several agencies can share one application.
- Atomic `Cache::lock()` locks replace the previous non-existent `Cache::getAndSet` call.

### Removed
- Laravel 8 and 9 support.

## [4.1.0] - 2026-02-28

### Changed
- Token management updated.

## [4.0.0] - 2025-04-23

### Changed
- Response parser and model updates. Detailed notes were not kept for this release.

## [3.0.0] to [3.0.4] - 2025-02-17 to 2025-04-23

### Changed
- Incremental response-parser and model fixes. Detailed notes were not kept for these releases.

## [2.0.0] - 2025-02-13

### Changed
- Response parser rewritten.

## [1.0.0] - 2025-01-12

### Added
- Initial release: Sabre REST and SOAP clients, token management, SOAP session pool, NDC order management including order split and merge, rate-limiting service and middleware, health checks, logging.

[5.0.1]: https://github.com/santosdave/sabre-wrapper/compare/v5.0.0...v5.0.1
[5.0.0]: https://github.com/santosdave/sabre-wrapper/compare/v4.1.0...v5.0.0
[4.1.0]: https://github.com/santosdave/sabre-wrapper/compare/v4.0.0...v4.1.0
[4.0.0]: https://github.com/santosdave/sabre-wrapper/compare/v3.0.0...v4.0.0
[2.0.0]: https://github.com/santosdave/sabre-wrapper/compare/v1.0.4...v2.0.0
[1.0.0]: https://github.com/santosdave/sabre-wrapper/releases/tag/v1.0.0
