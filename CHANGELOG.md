# Changelog

## [3.0.1](https://github.com/Avunu/odoo-standards-profile/compare/v3.0.0...v3.0.1) (2026-12-26)


### Bug Fixes

* accept every odoo-nix from 3.8 on ([#40](https://github.com/Avunu/odoo-standards-profile/issues/40)) ([1c19b32](https://github.com/Avunu/odoo-standards-profile/commit/1c19b32ba6d2a1d91ff6f17638d2870bda5f6c8b))

## [3.0.0](https://github.com/Avunu/odoo-standards-profile/compare/v2.1.0...v3.0.0) (2026-12-24)


### ⚠ BREAKING CHANGES

* Needs odoo-nix 3.8. pr-policy refuses a new migration folder named for a version: put scripts in migrations/next/, and the release pull request names it. Each series branch names its next one in its own [tool.odoo-nix.ports] table.

### Features

* release branches and ports between series ([#31](https://github.com/Avunu/odoo-standards-profile/issues/31)) ([2606a92](https://github.com/Avunu/odoo-standards-profile/commit/2606a92f942d0eccbca18bbe142fed840a8bcda3))


### Bug Fixes

* pin odoo-nix v3.8.0 again, and hold Dependabot to the floor ([#37](https://github.com/Avunu/odoo-standards-profile/issues/37)) ([b2e180c](https://github.com/Avunu/odoo-standards-profile/commit/b2e180ca8676dee4974eaf17e6cbb64c033c50c1))

## [2.1.0](https://github.com/Avunu/odoo-standards-profile/compare/v2.0.0...v2.1.0) (2026-12-22)


### Features

* **release:** ship from a single release branch ([#29](https://github.com/Avunu/odoo-standards-profile/issues/29)) ([1da0af3](https://github.com/Avunu/odoo-standards-profile/commit/1da0af38a8318d0a2dd0bd567fe122b6b3e27653))

## [2.0.0](https://github.com/Avunu/odoo-standards-profile/compare/v1.3.0...v2.0.0) (2026-12-09)


### ⚠ BREAKING CHANGES

* a repository's test gate fails until each odoo-ls finding in its addons is fixed or noqa'd, so moving from `/v1` to `/v2` needs that edit (Kevin and Gideon, 2026-12-09).

### Features

* turn on ide.odoo-ls, with odoo-nix v3.3.0 ([#21](https://github.com/Avunu/odoo-standards-profile/issues/21)) ([ddaa531](https://github.com/Avunu/odoo-standards-profile/commit/ddaa531a4e415e1dd902a57231738adf2dfd0d3b))

## [1.3.0](https://github.com/Avunu/odoo-standards-profile/compare/v1.2.0...v1.3.0) (2026-11-22)


### Features

* **fleet:** web-addons maintains 19.0 alongside 18.0 ([#14](https://github.com/Avunu/odoo-standards-profile/issues/14)) ([710e62e](https://github.com/Avunu/odoo-standards-profile/commit/710e62e30d9b9068666e479a8a2c8305af365dc5))

## [1.2.0](https://github.com/Avunu/odoo-standards-profile/compare/v1.1.0...v1.2.0) (2026-11-18)


### Features

* turn on ide.agents, with odoo-nix v2.8.0 ([#5](https://github.com/Avunu/odoo-standards-profile/issues/5)) ([23f44d3](https://github.com/Avunu/odoo-standards-profile/commit/23f44d35c497437e228215b0f0a20c4d81876fb9))


### Bug Fixes

* accept odoo-nix 3.x, and pin odoo-nix back to v2.8.0 ([#9](https://github.com/Avunu/odoo-standards-profile/issues/9)) ([1a66553](https://github.com/Avunu/odoo-standards-profile/commit/1a665535760ec4810d31ab0057cdca223c163f3a))

## [1.1.0](https://github.com/Avunu/odoo-standards-profile/compare/v1.0.0...v1.1.0) (2026-11-08)


### Features

* release each addon with release-please on parallel series branches ([#3](https://github.com/Avunu/odoo-standards-profile/issues/3)) ([1df0d6c](https://github.com/Avunu/odoo-standards-profile/commit/1df0d6cb5f1cd67635e8c3ea47dd0736d74cd95c))

## 1.0.0 (2026-11-06)


### Features

* add the addons snapshot ([cbcc12a](https://github.com/Avunu/odoo-standards-profile/commit/cbcc12ad24a34f96171699f21bb86616e9c8ea77))
* initial Avunu Odoo standards profile ([4a80f2b](https://github.com/Avunu/odoo-standards-profile/commit/4a80f2b471ea46d84cd44b4beed96f6743f4fff0))
* validate against odoo-nix v2.3.0, with the CI App bypass and each repository's icon ([#2](https://github.com/Avunu/odoo-standards-profile/issues/2)) ([835331d](https://github.com/Avunu/odoo-standards-profile/commit/835331d46a22d1ef7c799540f8a50abcfb1e0808))

## Changelog
