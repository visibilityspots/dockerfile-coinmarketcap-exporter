# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v2026.12.0] - 2026-12-24
### :construction_worker: Build System
- [`82d34d2`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/82d34d271e2d4eb46d262b45260ed8416f1d98bd) - **dependabot**: add pip updates *(PR [#1](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/pull/1) by [@visibilityspots](https://github.com/visibilityspots))*
- [`6478cdb`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/6478cdb38e5229cbdbe4be0be7680aa6af7a85cd) - test pull requests *(commit by [@visibilityspots](https://github.com/visibilityspots))*
- [`ab69144`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/ab69144dd81433a8a1b1e247d56fa20a2e5f7d3e) - **deps**: bump python to 3.13.18-alpine3.25 *(commit by [@visibilityspots](https://github.com/visibilityspots))*


## [v2026.10.0] - 2026-10-08
### :bug: Bug Fixes
- [`5cf93d7`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/5cf93d747ea3d202a196791dd9df92a983673da3) - **security**: python 3.13.16 on alpine 3.24, drop pip from the image *(commit by [@visibilityspots](https://github.com/visibilityspots))*


## [v2025.9.0] - 2025-09-11
### :sparkles: New Features
- [`bb79e23`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/bb79e23c4feb57c2965e63c80003b121fce63468) - **api**: adjusted sleep to 900 seconds, api cache TTL towards 6 hours and currency to EUR *(commit by [@visibilityspots](https://github.com/visibilityspots))*

### :wrench: Chores
- [`03b419c`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/03b419c2a9a0a111c4c84f88f030d38878130f62) - **update**: alpine v3.22 + python v3.13.7 *(commit by [@visibilityspots](https://github.com/visibilityspots))*


## [v2024.12.0] - 2024-12-12
### :wrench: Chores
- [`c8674a7`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/c8674a74dae6814e1e2178d7ae020ced99afd939) - **update**: python v3.13.1 + alpine v3.21 *(commit by [@visibilityspots](https://github.com/visibilityspots))*


## [v2024.11.0] - 2024-11-20
### :bug: Bug Fixes
- [`3b3877f`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/3b3877fdce7047d3d540e5e074e5e64787923736) - **ci**: added required DOCKERHUB_TOKEN secret *(commit by [@visibilityspots](https://github.com/visibilityspots))*

### :wrench: Chores
- [`806316c`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/806316c5f7d80ad5a26ae008ddce90176c054eda) - **ci**: added extra goss test for python binary *(commit by [@visibilityspots](https://github.com/visibilityspots))*
- [`b32ff06`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/b32ff06fc292132ff1d4a1e27dcd3fe197854025) - **update**: python v3.12.6 *(commit by [@visibilityspots](https://github.com/visibilityspots))*
- [`83a1206`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/83a1206ce90f5f539bfe56ca5bb932feebe5aadd) - **ci**: using reusable workflows *(commit by [@visibilityspots](https://github.com/visibilityspots))*
- [`8412d8a`](https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/commit/8412d8a52096f6944aadce2db4c54362e57cdbac) - **update**: python 3.13.0 *(commit by [@visibilityspots](https://github.com/visibilityspots))*

[v2024.11.0]: https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/compare/v2024.8.0...v2024.11.0
[v2024.12.0]: https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/compare/v2024.11.0...v2024.12.0
[v2025.9.0]: https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/compare/v2024.12.0...v2025.9.0
[v2026.10.0]: https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/compare/v2025.9.0...v2026.10.0
[v2026.12.0]: https://github.com/visibilityspots/dockerfile-coinmarketcap-exporter/compare/v2026.10.0...v2026.12.0
