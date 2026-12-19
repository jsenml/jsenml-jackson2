# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][keepachangelog], and this project adheres to [Semantic Versioning][semver].

## [Unreleased]

### Added

- Add Jackson 2 backends - `jsenml-json-jackson2` and `jsenml-cbor-jackson2`, with Jackson modules.
- Support Java 8 - main sources are compiled with `--release 8`, the module descriptor is added as a multi-release JAR
  entry for Java 9+.

[keepachangelog]: https://keepachangelog.com/en/1.1.0/

[semver]: https://semver.org/spec/v2.0.0.html
