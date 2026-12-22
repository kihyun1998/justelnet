# Changelog

All notable changes to `justelnet-core` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- The package carries `LICENSE-MIT` and `LICENSE-APACHE`.

## [0.1.2] - 2026-12-08

### Added

- `Event::OptionRefused`: the peer refused an option we asked for (our WILL answered with DONT, or our DO with WONT). Before, a refusal changed no visible state and queued no Event.

## [0.1.1] - 2026-12-08

### Added

- `Command::Suspend`: `send_command` sends `IAC SUSP` (237, RFC 1184). A peer's `IAC SUSP` is still dropped with an `UnknownCommand` Warning.

## [0.1.0] - 2026-10-12

### Added

- Initial release: Sans-IO Telnet protocol core: bytes in, events and outgoing bytes out.

[Unreleased]: https://github.com/kihyun1998/justelnet/compare/justelnet-core-v0.1.2...HEAD
[0.1.2]: https://github.com/kihyun1998/justelnet/compare/justelnet-core-v0.1.1...justelnet-core-v0.1.2
[0.1.1]: https://github.com/kihyun1998/justelnet/compare/justelnet-core-v0.1.0...justelnet-core-v0.1.1
[0.1.0]: https://github.com/kihyun1998/justelnet/releases/tag/justelnet-core-v0.1.0
