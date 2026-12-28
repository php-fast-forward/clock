# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-28

### Added

- Configure Renovate to propose stable GitHub skill source updates from `skills.json` using caret constraints without a `v` prefix, preserving local sources and Dependabot ownership of other dependencies. ([#28](https://github.com/php-fast-forward/clock/pull/28))

## [1.1.6] - 2026-12-28

### Changed

- Use the Changelog contributor skill from 0.7.1 or a later 0.7.x release and document PHP 8.3 as the CLI minimum. ([#26](https://github.com/php-fast-forward/clock/pull/26))

## [1.1.5] - 2026-12-24

### Fixed

- Preserve negative fractional timestamps in FrozenClock at microsecond precision. ([#23](https://github.com/php-fast-forward/clock/pull/23), [#22](https://github.com/php-fast-forward/clock/issues/22))

## [1.1.4] - 2026-11-25

### Changed

- Group Dependabot dependency updates by ecosystem and dependency type. ([#17](https://github.com/php-fast-forward/clock/pull/17))
- Pin the reusable DevTools Wiki workflow to the stable v1.26.0 release so unrelated upstream commits no longer trigger SHA-only dependency updates. ([#20](https://github.com/php-fast-forward/clock/pull/20))

## [1.1.3] - 2026-11-11

### Changed

- GitHub Actions(deps): bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from 35d27ee20066fd9e234d228bb866102c64c7ef1a to 84e154046e07cafa6ac09a9e12434b1ff5dcb5e0

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#15](https://github.com/php-fast-forward/clock/pull/15), @dependabot[bot])

## [1.1.2] - 2026-10-25

### Changed

- Synchronize the bundled local skill automatically and trust Fast Forward Composer
  skill donors through `fast-forward/*`.
  Resolve Changelog contributor skills from stable `0.4.x` releases without a
  redundant skill allowlist.
  Load the project autoloader for PHPDoc checks when DevTools is installed as a
  dependency.

  ([#13](https://github.com/php-fast-forward/clock/pull/13))

## [1.1.1] - 2026-10-21

### Changed

- GitHub Actions(deps): bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from c637e7f9d8ae6059b8655996e56f6d17f874792c to 35d27ee20066fd9e234d228bb866102c64c7ef1a

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#11](https://github.com/php-fast-forward/clock/pull/11), @dependabot[bot])

## [1.1.0] - 2026-10-20

### Added

- Bundle the fast-forward-clock consumer skill with PSR-20 references, executable application examples and optional installation guidance. ([#8](https://github.com/php-fast-forward/clock/pull/8))

### Changed

- Synchronize the Config and Container consumer skills from the installed Composer dependencies through an explicit trusted-package list instead of independent GitHub sources. ([#10](https://github.com/php-fast-forward/clock/pull/10))
- Require fast-forward/container ^1.10 so installed Composer dependencies supply the supported Container consumer skill alongside the runtime library. ([#10](https://github.com/php-fast-forward/clock/pull/10))

## [1.0.1] - 2026-10-20

### Added

- Restores the Fast Forward Container consumer skill through the existing development-only Composer skill manager, alongside the configured contributor skills, without changing runtime dependencies. ([#6](https://github.com/php-fast-forward/clock/pull/6))

### Changed

- Automate changelog checks, PR feedback and reviewed releases with Fast Forward Changelog, including the project agent skill. ([#6](https://github.com/php-fast-forward/clock/pull/6))
- Restore the Changelog contributor skill through the development-only Composer skill manager and its reviewed GitHub source instead of versioning generated skill copies. ([#6](https://github.com/php-fast-forward/clock/pull/6))
- Synchronize the Config consumer skill from the verified v1.7.3 release through the development-only Composer skill manager, alongside the Changelog contributor skill. ([#6](https://github.com/php-fast-forward/clock/pull/6))

## [1.0.0] - 2026-04-07

**Full Changelog**: https://github.com/php-fast-forward/clock/commits/v1.0.0

[1.2.0]: https://github.com/php-fast-forward/clock/compare/v1.1.6...v1.2.0
[1.1.6]: https://github.com/php-fast-forward/clock/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/php-fast-forward/clock/compare/v1.1.3...v1.1.5
[1.1.4]: https://github.com/php-fast-forward/clock/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/php-fast-forward/clock/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/php-fast-forward/clock/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/php-fast-forward/clock/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/php-fast-forward/clock/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/php-fast-forward/clock/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/php-fast-forward/clock/releases/tag/v1.0.0
