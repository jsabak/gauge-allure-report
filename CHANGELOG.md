# Changelog

All notable changes are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [0.1.2](https://github.com/jsabak/gauge-allure-report/compare/v0.1.1...v0.1.2) (2026-12-13)


### Bug Fixes

* **deps:** rebuild with Go 1.27.5 and updated Gauge protocol, Allure Go, gRPC, protobuf, and golang.org/x libraries ([a6f827d](https://github.com/jsabak/gauge-allure-report/commit/a6f827d9a5c6350fca27cc3ad94480bd61e34657))

## [0.1.1](https://github.com/jsabak/gauge-allure-report/compare/v0.1.0...v0.1.1) (2026-08-09)


### Bug Fixes

* **ci:** derive package version from plugin descriptor ([9a61795](https://github.com/jsabak/gauge-allure-report/commit/9a617958c0f46eb87c5db8fb668df4483147d8ed))
* **ci:** publish immutable releases after uploading assets ([713e482](https://github.com/jsabak/gauge-allure-report/commit/713e482c2ee37a48247e029dea4535e27ce24ec0))

## 0.1.0 (2026-08-09)


### Features

* prepare first Gauge Allure release ([d7046c4](https://github.com/jsabak/gauge-allure-report/commit/d7046c430aabfce5c1d4dae987508d5823b2b18d))

## [Unreleased]

### Added

* Initial native Gauge reporter gRPC implementation.
* Hybrid live/final reconciliation with parallel and retry correlation.
* Official Allure result/container model, stable identities, nested concepts, hooks, tables, metadata, messages, and screenshots.
* Guarded output cleaning, atomic writes, attachment containment/redaction, best-effort and strict modes.
* Gauge Python exhaustive and Gauge JavaScript smoke fixtures.
* Cross-platform packaging, compatibility policy, CI/release/security automation, documentation, and governance.

[Unreleased]: https://github.com/jsabak/gauge-allure-report/compare/v0.1.0...HEAD
