# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.2] - 2026-12-07

### Added

- Image priority, sizes, responsive `srcset`, alt text and optional video in order to fix layout shift

### Changed

- ECD-2897 Every Site Editor image gets a responsive `srcset`, cards are lazy unless the list marks them as priority, and phones load at most the 800px file

### Fixed

- Lazy cards without `imageWidth`/`imageHeight` no longer get `sizes="auto"`, which cut their image to 150px high
- ECD-2897 Cards rendered in the browser set `loading` before `src`, so they stay lazy and load at their displayed width

## [0.1.2] - 2025-12-03

### Added

- Add preload true to HP banners

## [0.1.1] - 2025-01-17

## [0.1.0] - 2025-01-16

## [0.0.4] - 2025-01-16

## [0.0.3] - 2025-01-16

## [0.0.2] - 2025-01-16

## [0.0.1] - 2024-12-16

## [0.0.8] - 2024-10-14

## Fixed

- Fix for multiple announcement notification bars

## [0.0.7] - 2023-03-22

## [0.0.6] - 2023-03-09

## [0.0.5] - 2022-11-15

## [0.0.4] - 2022-11-15

## [0.0.3] - 2022-10-06

## [0.0.2] - 2022-10-06

## [0.0.2] - 2022-09-15

### Added
- Initial release.
