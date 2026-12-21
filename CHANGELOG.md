# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

<!-- insertion marker -->
## [0.2.2](https://github.com/pawamoy/pawabot/releases/tag/0.2.2) - 2026-12-21

<small>[Compare with 0.2.1](https://github.com/pawamoy/pawabot/compare/0.2.1...0.2.2)</small>

### Build

- Increase dependencies lower bounds ([91b5734](https://github.com/pawamoy/pawabot/commit/91b5734cafaa1f6ccfb3b22c1751aa794fcabfe9) by Timothée Mazzucotelli).

## [0.2.1](https://github.com/pawamoy/pawabot/releases/tag/0.2.1) - 2026-10-06

<small>[Compare with 0.2.0](https://github.com/pawamoy/pawabot/compare/0.2.0...0.2.1)</small>

### Build

- Drop support for Python 3.10 ([d627172](https://github.com/pawamoy/pawabot/commit/d627172f481ba8fd3dd01ab5a4a67f3442d4e4d0) by Timothée Mazzucotelli).

## [0.2.0](https://github.com/pawamoy/pawabot/releases/tag/0.2.0) - 2026-09-11

<small>[Compare with 0.1.1](https://github.com/pawamoy/pawabot/compare/0.1.1...0.2.0)</small>

### Features

- Re-implement search ([91e356c](https://github.com/pawamoy/pawabot/commit/91e356c8c76c2f22e59b12fef61314a549618144) by Timothée Mazzucotelli).

### Code Refactoring

- Use latest version of python-telegram-bot ([99ae2ac](https://github.com/pawamoy/pawabot/commit/99ae2ac0cc2bb1e8596f05ccb0f5f0a1daf66f49) by Timothée Mazzucotelli).
- Use platformdirs instead of xdg ([62e7f41](https://github.com/pawamoy/pawabot/commit/62e7f414cb18e9d775c06416956fc84e6a4bd5f9) by Timothée Mazzucotelli).
- Incorporate privibot code ([cc7f725](https://github.com/pawamoy/pawabot/commit/cc7f7257b11544e56ee12e347506c03a94628768) by Timothée Mazzucotelli).

## [0.1.1](https://github.com/pawamoy/pawabot/releases/tag/0.1.1) - 2019-10-27

<small>[Compare with 0.1.0](https://github.com/pawamoy/pawabot/compare/0.1.0...0.1.1)</small>

### Features

- Subcommands, logging, docs, etc. ([e4d2ca1](https://github.com/pawamoy/pawabot/commit/e4d2ca1a23917683d5d34f3be92cca20e624f333) by Timothée Mazzucotelli).

### Code Refactoring

- Clean up, logging, use XDG paths ([17e958f](https://github.com/pawamoy/pawabot/commit/17e958f1f4bc41c75bf55b8608da50e1c6103193) by Timothée Mazzucotelli).

## [0.1.0](https://github.com/pawamoy/pawabot/releases/tag/0.1.0) - 2019-10-25

<small>[Compare with first commit](https://github.com/pawamoy/pawabot/compare/527f45d5ee9d82960d4475fde720a6c29bfe4864...0.1.0)</small>

### Features

- Add CLI commands ([9f26b62](https://github.com/pawamoy/pawabot/commit/9f26b62a1a364aea473772ca1e87f603c9d45861) by Timothée Mazzucotelli).
- PoC search+download conversation ([e36923f](https://github.com/pawamoy/pawabot/commit/e36923fbffccc6ad196f789acb309b4c3435da45) by Timothée Mazzucotelli).
- Initial commit ([527f45d](https://github.com/pawamoy/pawabot/commit/527f45d5ee9d82960d4475fde720a6c29bfe4864) by Timothée Mazzucotelli).

### Bug Fixes

- Fix TPB search (retry on mirrors) ([286ec81](https://github.com/pawamoy/pawabot/commit/286ec81a9fbd593f52d68a15311fe33dcd27fcf9) by Timothée Mazzucotelli).
- Replace is_owner by is_admin ([683e957](https://github.com/pawamoy/pawabot/commit/683e95761d3359a81f0b126bcc2104703c9796d2) by Timothée Mazzucotelli).

### Code Refactoring

- Improve torrent/search/paging code ([0a2b9df](https://github.com/pawamoy/pawabot/commit/0a2b9dfd27c1d39e688e0de15696d082f49d1ca5) by Timothée Mazzucotelli).
