# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- next-header -->

## [Unreleased] - ReleaseDate

### Added

### Changed

### Removed



## [0.4.0] - 2026-12-17

### Added

- `Manifest`, `ManifestSigner`, `Prologue` and `DEFAULT_NAMESPACE`, moved here from `hypercore` so
  that `hypercore-protocol` messages can carry manifests.

### Changed

- **Breaking:** `Proof` has a `manifest` field.

### Removed



## [0.3.0] - 2026-12-14

### Added

### Changed

- Bump `blake2` to 0.11 and `ed25519-dalek` to 3.0.
- **Breaking:** `Hash` now derefs to `hybrid_array::Array<u8, U32>` instead of
  `generic_array::GenericArray<u8, U32>`, following `blake2` 0.11. `Hash::as_bytes` is unchanged.

### Removed



## [0.2.0] - 2026-02-07

### Added

### Changed

* Make pub: Node.length, Node.index, Node.hash, Node.blank, Hash.as_bytes

### Removed



## [0.1.0] - 2026-02-06

### Added

Add initial code from Hypercore

### Changed

### Removed

<!-- next-url -->
[Unreleased]: https://github.com/cowlicks/hypercore_schema/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/cowlicks/hypercore_schema/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/cowlicks/hypercore_schema/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/cowlicks/hypercore_schema/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/cowlicks/hypercore_schema/compare/v0.1.0...v0.1.0
