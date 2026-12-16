# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.3] - 2026-12-16

### Changed
* Remove the unused Guava dependency. Consumers no longer get Guava transitively from Augur.
* Make commons-math3 an `implementation` dependency; it is only used internally and no public API exposes its types. Consumers that relied on reaching commons-math3 through Augur's compile classpath must declare it themselves.
* Remove the unused mockk and junit-jupiter-params test dependencies, and move junit-jupiter-engine to the test runtime classpath.

## [0.3.2] - 2026-12-15

### Security
* Bump Guava from 33.4.5-jre to 33.8.0-jre to pick up the fix for CVE-2026-102554 (uncontrolled memory allocation when deserializing compact collections)

## [0.2.1] - 2025-07-30

### Added
* Maven fix for only publishing slim jar (zpv)

## [0.2.0] - 2025-07-30

### Added
* Support for using augur locally in augur-reference (Lauren Shareshian)
* Support for getting estimate for custom target block (kevkevinpal)

## [0.1.0] - 2025-05-08

### Added
- Initial alpha release
- Basic fee estimation functionality
- Support for multiple confirmation targets
- Support for various confidence levels
