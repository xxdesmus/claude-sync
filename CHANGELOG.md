# Changelog

## [0.4.6](https://github.com/xxdesmus/claude-sync/compare/v0.4.5...v0.4.6) (2026-12-25)


### Bug Fixes

* **ci:** drop packageManager pin that conflicts with pnpm/action-setup ([f93c8be](https://github.com/xxdesmus/claude-sync/commit/f93c8bec1e109b46dae5df7e87c55e10a5f7e885))
* **ci:** require Node &gt;=20; vitest 4 needs it ([c474ccb](https://github.com/xxdesmus/claude-sync/commit/c474ccb635df3c29551fe1dcdbfee686d66d959a))
* **deps:** clear all high/critical advisories (0 pnpm-audit findings) ([c89bfcf](https://github.com/xxdesmus/claude-sync/commit/c89bfcf590a87bea7c782b8bf650de6a657b6078))
* **deps:** clear open advisories in vite, cross-spawn, minimatch, glob and semver ([aaa0a0c](https://github.com/xxdesmus/claude-sync/commit/aaa0a0c1646b25bedf9f1a66a9125432cc5ab414))
* **security:** cap brace-expansion override at ^2.0.1 to avoid breaking v5.x API ([7215048](https://github.com/xxdesmus/claude-sync/commit/72150484daf58a5d2450488045ae11731f01ae30))
* **security:** remove ajv override that broke ESLint's eslintrc ([2f59518](https://github.com/xxdesmus/claude-sync/commit/2f595182efa223427c37fc6359aaebbd4d324252))

## [0.4.5](https://github.com/xxdesmus/claude-sync/compare/v0.4.4...v0.4.5) (2026-01-30)


### Bug Fixes

* prevent duplicate sessions when pulling with --all ([85f0c47](https://github.com/xxdesmus/claude-sync/commit/85f0c47e38633c771ae6f263f9aff8f041f91da0))

## [0.4.4](https://github.com/xxdesmus/claude-sync/compare/v0.4.3...v0.4.4) (2026-01-30)


### Bug Fixes

* normalize session IDs to include project prefix for cross-machine sync ([aecdf86](https://github.com/xxdesmus/claude-sync/commit/aecdf86f78bc2d66ca0dada455ca578a574970ca))

## [0.4.3](https://github.com/xxdesmus/claude-sync/compare/v0.4.2...v0.4.3) (2026-01-30)


### Bug Fixes

* match remote sessions by basename when full ID doesn't match ([5bd46bf](https://github.com/xxdesmus/claude-sync/commit/5bd46bf920cb1e3e8425d8ded39eeae54936c71b))

## [0.4.2](https://github.com/xxdesmus/claude-sync/compare/v0.4.1...v0.4.2) (2026-01-30)


### Bug Fixes

* revert session ID change that broke local/remote matching ([5fea33f](https://github.com/xxdesmus/claude-sync/commit/5fea33f485d13bd9f2d451853c89ebfcf890c325))

## [0.4.1](https://github.com/xxdesmus/claude-sync/compare/v0.4.0...v0.4.1) (2026-01-30)


### Bug Fixes

* use full relative path as session ID for consistent local/remote matching ([0689084](https://github.com/xxdesmus/claude-sync/commit/06890848119e2d91385f2bd649c558e6ac990317))

## [0.4.0](https://github.com/xxdesmus/claude-sync/compare/v0.3.4...v0.4.0) (2026-01-30)


### Features

* add --verbose flag to pull command ([1f2dd1e](https://github.com/xxdesmus/claude-sync/commit/1f2dd1e84e4e609785a0219642316f31a01e9b56))

## [0.3.4](https://github.com/xxdesmus/claude-sync/compare/v0.3.3...v0.3.4) (2026-01-30)


### Bug Fixes

* improve encrypted data detection to reduce false positives ([954dcac](https://github.com/xxdesmus/claude-sync/commit/954dcac0380aa4da5b6d74f328d3c4527c151ed0))

## [0.3.3](https://github.com/xxdesmus/claude-sync/compare/v0.3.2...v0.3.3) (2026-01-30)


### Bug Fixes

* skip empty files during sync ([7f74a4a](https://github.com/xxdesmus/claude-sync/commit/7f74a4a5a94b63a9b957b5bbdfe03f90051e7687))

## [0.3.2](https://github.com/xxdesmus/claude-sync/compare/v0.3.1...v0.3.2) (2026-01-30)


### Bug Fixes

* read version from package.json instead of hardcoded value ([ec7c53e](https://github.com/xxdesmus/claude-sync/commit/ec7c53ef8ba00153dcb0107223e386f17f96f5e8))

## [0.3.1](https://github.com/xxdesmus/claude-sync/compare/v0.3.0...v0.3.1) (2026-01-30)


### Bug Fixes

* track sync state on push to avoid re-pushing unchanged resources ([542e1e8](https://github.com/xxdesmus/claude-sync/commit/542e1e885b5845c048433a149c6e4e4d7d5697c8))

## [0.3.0](https://github.com/xxdesmus/claude-sync/compare/v0.2.0...v0.3.0) (2026-01-30)


### Features

* add --verbose flag for detailed push error reporting ([6290337](https://github.com/xxdesmus/claude-sync/commit/62903371a789cc1e844ca17e344ff3d8b4da0e96))

## [0.2.0](https://github.com/xxdesmus/claude-sync/compare/v0.1.0...v0.2.0) (2026-01-29)


### Features

* add generic resource sync system ([92a5b26](https://github.com/xxdesmus/claude-sync/commit/92a5b26f6a15a3e4b4fac15780f7d4ab0b44a9d9))
* add session conflict resolution for pull command ([cd8f7bd](https://github.com/xxdesmus/claude-sync/commit/cd8f7bd86febd78edeb7a2351b1522ee0d6bbfbd))


### Bug Fixes

* improve isEncrypted to avoid false negatives ([00d04ed](https://github.com/xxdesmus/claude-sync/commit/00d04edb90fc9b0e9ad4f25fb39c079bc99c5406))
