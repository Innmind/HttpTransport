# Changelog

## 9.4.0 - 2026-12-23

### Changed

- Requires `innmind/static-analysis:~2.1`

## 9.3.0 - 2026-08-23

### Added

- Internal `Innmind\HttpTransport\Config::asAsync()`

### Deprecated

- `Innmind\HttpTransport\Transport::async()`

## 9.2.0 - 2026-08-16

### Changed

- Requires PHP `8.5`

## 9.1.0 - 2026-04-09

### Added

- `Innmind\HttpTransport\Transport::exponentialBackoff()` now accepts a third parameter to specify the retry periods

## 9.0.0 - 2026-02-01

### Added

- `Innmind\HttpTransport\Config`
- `Innmind\HttpTransport\Transport::map()`

### Changed

- Requires PHP `8.4`
- `Innmind\HttpTransport\Transport` is now a final class, all previous implementations are now flagged as internal
- Requires `innmind/http:~9.0`
- Requires `innmind/time:~1.0`

### Removed

- `Innmind\HttpTransport\Curl::maxConcurrency()` use `::map()` instead
- `Innmind\HttpTransport\Curl::disableSSLVerification()` use `::map()` instead
- `Innmind\HttpTransport\Curl::proxy()` use `::map()` instead
- `Innmind\HttpTransport\Curl::heartbeat()` (as it was intended for internal use)

### Fixed

- PHP `8.5` deprecation

## 8.1.0 - 2025-09-18

### Added

- `Innmind\HttpTransport\Curl::proxy()`

## 8.0.0 - 2025-05-10

### Changed

- Requires `innmind/http:~8.0`
- Requires `innmind/filesystem:~8.1`
- Requires `innmind/time-warp:~4.0`
- Requires `innmind/time-continuum:~4.1`
- Requires `innmind/immutable:~5.14`
- Requires `innmind/io:~3.2`
- `Innmind\HttpTransport\ExponentialBackoff::of()` halt function must now be an instance of `Innmind\TimeWarp\Halt`
- `Innmind\HttpTransport\Curl::heartbeat()` timeout is now expressed via `Innmind\TimeContinuum\Period`

### Fixed

- PHP `8.4` deprecations

## 7.3.0 - 2024-07-17

### Changed

- `429 Too Many Requests` errors are now retried when using `Innmind\HttpTransport\ExponentialBackoff`

## 7.2.1 - 2024-03-01

### Fixed

- When following redirections (via `FollowRedirections`) if the target url is only a path it crashed because no host was provided, now the target url is resolved based on the previous request

## 7.2.0 - 2023-12-14

### Added

- `Innmind\HttpTransport\Curl::disableSSLVerification()`

## 7.1.0 - 2023-11-11

### Added

- `Innmind\HttpTransport\Header\Timeout` to specify a request timeout

## 7.0.1 - 2023-11-05

### Fixed

- Curl timeout that was not applied correctly

## 7.0.0 - 2023-10-22

### Changed

- Requires `innmind/filesystem:~7.1`
- Requires `innmind/http:~7.0`

## 6.6.0 - 2023-09-17

### Added

- Support for `innmind/immutable:~5.0`

### Removed

- Support for PHP `8.1`

## 6.5.1 - 2023-05-19

### Fixed

- `Response`s' body underlying resources weren't garbage collected at the same time than their object wrapper

## 6.5.0 - 2023-04-05

### Added

- `Innmind\HttpTransport\MalformedResponse::raw(): Innmind\HttpTransport\MalformedResponse\Raw` to access the raw data sent by the server

## 6.4.1 - 2023-02-11

### Fixed

- Out of order unwrapping `Curl` responses when `maxConcurrency` is lower than the number of scheduled requests

## 6.4.0 - 2023-02-05

### Added

- `Innmind\HttpTransport\Curl::maxConcurrency()`
- `Innmind\HttpTransport\Curl::heartbeat()`

### Changed

- `Innmind\HttpTransport\Curl::__invoke()` now returns a deferred `Innmind\Immmutable\Either` to allow concurrency, the requests are sent only when unwrapping the returned `Either`

## 6.3.0 - 2023-01-29

### Added

- `Innmind\HttpTransport\Curl::of()` now accepts `Innmind\Stream\Capabilities` as third argument
- Support for `innmind/http:~6.0`

## 6.2.1 - 2023-01-15

### Fixed

- Header names containing a number or a dot now longer result in a `MalformedResponse`

## 6.2.0 - 2023-01-01

### Changed

- `Innmind\HttpTransport\ExponentialBackoff` now accepts `callable(Period): void` instead of `Halt` to allow calls to `OperatingSystem\CurrentProcess::halt()`

## 6.1.0 - 2022-12-18

### Added

- Support for `innmind/filesystem:~6.0`
