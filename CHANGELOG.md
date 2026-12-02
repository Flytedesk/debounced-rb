# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.0.0] - 2026-12-03

### Added

- `debounced-server` executable, which starts the server without booting the host application; `--config FILE` loads
  a Ruby file that calls `Debounced.configure`.
  - The previous `debounced:server` rake task booted the whole host application (every gem in its bundle, plus its app 
    code) only to read the socket path, so the server used as much memory as the app. The executable loads only the gem
    and the config file, so the server uses about as much memory as the gem alone.

### Changed

- The default logger writes to stdout instead of `debounced_proxy.log`

### Removed

- The `debounced:server` rake task and the Railtie that loaded it; start the server with `debounced-server` instead

## [3.0.0] - 2026-11-12

### Changed

- The debounce server is now written in Ruby (`Debounced::Server`, on the `async` gem); Node.js is no longer required
- Start it with `bundle exec rake debounced:server`, as before
- Requires Ruby 3.3 or later
- The server serves any number of connected processes and debounces each process's descriptors separately, publishing each callback to the process that requested it
- On SIGTERM the server fires its pending timers on schedule, publishes new requests immediately, and exits once
  nothing is pending; SIGINT still exits immediately
- `ServiceProxy#stop(timeout:)` first waits up to `timeout` seconds for the server to close the connection, so a
  process can receive the callbacks still pending when it shuts down
- `Debounced.configuration.error_handler` — an optional callable, invoked with the error and the `Debounced::Callback`
  when a callback raises, so a host app can report callback failures to an error tracker without the gem depending on one

### Fixed

- The gem now depends on and requires `concurrent-ruby` directly, rather than relying on `semantic_logger` to pull it in
  transitively (`ServiceProxy` uses `Concurrent::AtomicBoolean`)
- Callbacks are only dispatched to public methods defined by the application, never to core Ruby methods
- The socket is created owner-only, and the proxy refuses a socket owned by another user
- A second server no longer takes over the socket of a running one
- Requests larger than the socket buffer are no longer truncated
- A failed send falls back to invoking the callback instead of raising
- Callbacks are no longer delayed by an extra idle timeout in the listener
- Multi-byte characters split across socket reads are no longer corrupted
- `ServiceProxy#stop` works before `listen`

## [1.0.7](https://github.com/Flytedesk/debounced/compare/v1.0.6...v1.0.7) (2026-04-15)


### Bug Fixes

* **deps:** bump dependabot/fetch-metadata from 2 to 3 ([#18](https://github.com/Flytedesk/debounced/issues/18)) ([3bd38de](https://github.com/Flytedesk/debounced/commit/3bd38deb307558e491619ce544b30e3c822df38b))
* **deps:** bump the bundler-non-major group with 3 updates ([#17](https://github.com/Flytedesk/debounced/issues/17)) ([bbc6078](https://github.com/Flytedesk/debounced/commit/bbc60783c600b6d3d4a65628e08f8f35c5b3cec2))

## [1.0.0] - 2025-03-21

- Initial release
- Core functionality extracted from supply-side-platform
- Ruby wrapper for Node.js event debouncing service
- Configuration options for socket descriptor

## [1.0.1] - 2025-03-21

- Removed dependency on 'json/add/core' that seemed to interfere with Rails JSON serialization

## [1.0.2] - 2025-03-26

- Fixed bug where Ruby (proxy) would allow messages to be sent to Javascript (server), even if the Ruby (proxy) was not listening for messages from Javascript (server)

## [1.0.3] - 2025-03-26

- Avoid using a trace log level, which is not supported by the default Rails loggers.

## [1.0.4] - 2025-04-11

- Avoid using a debug log level for trace messages in a loop.
- Lazy initialization of SemanticLogger, only if Gem configuration doesn't get another logger from host application.

## [1.0.5] - 2025-11-11

- Update dependencies.
