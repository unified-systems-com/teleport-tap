# Changelog

## [0.3.1](https://github.com/unified-systems-com/teleport-tap/compare/v0.3.0...v0.3.1) (2027-01-02)


### Bug Fixes

* require tap 0.10.0 ([4bc6f7d](https://github.com/unified-systems-com/teleport-tap/commit/4bc6f7dfc09aeb4e3cf3b301b1f56de980f3d06b))
* require tap 0.10.0 ([b805691](https://github.com/unified-systems-com/teleport-tap/commit/b8056910404ba49610d9e72359cfdeb287c3aed4))

## [0.3.0](https://github.com/unified-systems-com/teleport-tap/compare/v0.2.1...v0.3.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* requires tap 0.10 and identity_core 0.3.0; tap 0.9 and earlier are no longer supported.

### Bug Fixes

* run on tap 0.10 ([24f7e13](https://github.com/unified-systems-com/teleport-tap/commit/24f7e13dc9b35f955f960494921ff8809c284a61))

## [0.2.1](https://github.com/unified-systems-com/teleport-tap/compare/v0.2.0...v0.2.1) (2026-12-08)


### Bug Fixes

* raise the tap floor to v0.7.1 and identity_core to v0.2.1 (tap[#1760](https://github.com/unified-systems-com/teleport-tap/issues/1760)) ([64508fd](https://github.com/unified-systems-com/teleport-tap/commit/64508fda12fde5851c6c4f664fcf4b222d70417a))
* raise the tap floor to v0.7.1 and identity_core to v0.2.1 (tap[#1760](https://github.com/unified-systems-com/teleport-tap/issues/1760)) ([8751a0b](https://github.com/unified-systems-com/teleport-tap/commit/8751a0b0e0aa5d045012c9339bc8c3ef68da053f))

## [0.2.0](https://github.com/unified-systems-com/teleport-tap/compare/v0.1.5...v0.2.0) (2026-12-02)


### ⚠ BREAKING CHANGES

* requires tap 0.6.4 and identity_core 0.2.0. The pre-0.6 migration chain is replaced by 0001_baseline, so a database migrated on the old chain must be reloaded.
* move onto tap v0.6.4: floor, workflow pins, identity_core v0.2.0

### Features

* move onto tap v0.6.4: floor, workflow pins, identity_core v0.2.0 ([b33eb25](https://github.com/unified-systems-com/teleport-tap/commit/b33eb25d2594df89f2b4e4b197926dd2a8aaf9f3))
* reset the schema to one 0001_baseline generated against tap v0.6.4 ([0159e42](https://github.com/unified-systems-com/teleport-tap/commit/0159e4259551e964bc66ecf42100c35c82f7775d))

## [0.1.5](https://github.com/unified-systems-com/teleport-tap/compare/v0.1.4...v0.1.5) (2026-11-25)


### Bug Fixes

* ship the history event-time migration on the tap v0.5.0 floor ([2631cba](https://github.com/unified-systems-com/teleport-tap/commit/2631cba155d55d5383e3b8534703569a837393b4))
* ship the history event-time migration on the tap v0.5.0 floor ([508b5d2](https://github.com/unified-systems-com/teleport-tap/commit/508b5d21e7cda91527e2122974ccb2a0b90b395e))

## [0.1.4](https://github.com/unified-systems-com/teleport-tap/compare/v0.1.3...v0.1.4) (2026-11-24)


### Features

* declare event time for every model (tap v0.4.7) ([da65a55](https://github.com/unified-systems-com/teleport-tap/commit/da65a55fc475f845c91b5a961f21978654c176fe))
* declare event time for every model (tap v0.4.7) ([65642fe](https://github.com/unified-systems-com/teleport-tap/commit/65642fe6bf23751d9167dfda4d2651e7eb17efe9))
* tap v0.4.9 — spine copies migration, format "1" documents ([39ab490](https://github.com/unified-systems-com/teleport-tap/commit/39ab49066d9bc85c632f5469e5278a34a41ff5ca))
* tap v0.4.9 — spine copies migration, format "1" documents ([d7c8776](https://github.com/unified-systems-com/teleport-tap/commit/d7c87768321475373d2f84eec7b9ed056a6961b8))

## [0.1.3](https://github.com/unified-systems-com/teleport-tap/compare/v0.1.2...v0.1.3) (2026-11-17)


### Features

* declare Dimension nodes for this plugin's dimension keys ([#36](https://github.com/unified-systems-com/teleport-tap/issues/36)) ([2969e1f](https://github.com/unified-systems-com/teleport-tap/commit/2969e1fa5d849d81676fac13d1b4478e70b89b46))

## [0.1.2](https://github.com/unified-systems-com/teleport-tap/compare/v0.1.1...v0.1.2) (2026-11-05)


### Bug Fixes

* **ci-record:** pin identity-core-tap to release tags, not commit SHAs ([#30](https://github.com/unified-systems-com/teleport-tap/issues/30)) ([ee6502a](https://github.com/unified-systems-com/teleport-tap/commit/ee6502acf0e6c033716442c2ea433bff34e29356))

## [0.1.1](https://github.com/unified-systems-com/teleport-tap/compare/v0.1.0...v0.1.1) (2026-10-20)


### Features

* a Teleport user is held by identity_core's human ([1370e27](https://github.com/unified-systems-com/teleport-tap/commit/1370e2775f2d5d400ca2f1cd60b8739a422f5928))
* a Teleport user is held by identity_core's human [via highbar] ([eb007df](https://github.com/unified-systems-com/teleport-tap/commit/eb007df13db8493dd56382534df732b24123dfd4))
* **page:** /teleport takes the cluster's name, and every search is scoped by it ([e826552](https://github.com/unified-systems-com/teleport-tap/commit/e826552c6bdbb4b6cfba7dc3cc91c6e784339336))
* **page:** /teleport takes the cluster's name; every search scoped by it [via highbar] ([51c607e](https://github.com/unified-systems-com/teleport-tap/commit/51c607ea633ffd9776556f18d153d66bbb963aca))
* Teleport corpus v1 — HA deployment, trust, identity, policy and resources, with a /teleport page ([3b7f0c9](https://github.com/unified-systems-com/teleport-tap/commit/3b7f0c9acd2de3633f7010f47f634e811ce5c273))
* Teleport corpus v1 — HA deployment, trust, identity, policy, resources and a /teleport page [via highbar] ([03260eb](https://github.com/unified-systems-com/teleport-tap/commit/03260ebdf29829172c669c97b7e2cb51aed27d97))
* teleport v0 — thin spec + scaffold ([dc21acd](https://github.com/unified-systems-com/teleport-tap/commit/dc21acd6f75e2065b0fc3bb38c2241c09019b5cb))
* teleport v0 — thin spec + scaffold [via highbar] ([e5223ba](https://github.com/unified-systems-com/teleport-tap/commit/e5223ba76b362dd35f96c2936cf0489d7ed2ae6d))


### Bug Fixes

* **board:** scope by membership edge, honest provenance badge, strict join_method ([4f52aa0](https://github.com/unified-systems-com/teleport-tap/commit/4f52aa08b966b7532df5211f7e1488c7c75a0190))
* **boot:** pin the commit beside every git source's rev in the CI record ([75607b8](https://github.com/unified-systems-com/teleport-tap/commit/75607b896d037617a10433403d3beb30a43f5fd2))
* **boot:** pin the commit beside every git source's rev in the CI record [via bom-bom] ([6b18f5f](https://github.com/unified-systems-com/teleport-tap/commit/6b18f5fdcd0caf101d6bfbee11b483f5fd5e4fd4))
* **ci:** drop the stale contents: write grant past tap[#822](https://github.com/unified-systems-com/teleport-tap/issues/822) ([#23](https://github.com/unified-systems-com/teleport-tap/issues/23)) ([944ae7d](https://github.com/unified-systems-com/teleport-tap/commit/944ae7d70f48ef11760ead1ce0276d4be17066a6))
* **ci:** restore contents: read on the plugin-ci caller job ([1061cb2](https://github.com/unified-systems-com/teleport-tap/commit/1061cb2503862a29cc26b4f20f2374cab3af25b1))
* **ci:** restore contents: read on the plugin-ci caller job [via bom-bom] ([b09dcf1](https://github.com/unified-systems-com/teleport-tap/commit/b09dcf1bdf6d271382d11c74fb54b768121ef2cb))
* **icons:** square canvas and explicit 64px size ([28a7ca6](https://github.com/unified-systems-com/teleport-tap/commit/28a7ca6111d68236632010b8534e3972cceff417))
* **layout:** graph scoping fails closed on membership, as the board does ([7a0b2e9](https://github.com/unified-systems-com/teleport-tap/commit/7a0b2e9883dcbc9da0875851ad077d04ec7bb3c9))
* **manifest:** the ci record description names its network use ([6473ed4](https://github.com/unified-systems-com/teleport-tap/commit/6473ed40509a0f09fccf152a45924a442fa0970b))
* refuse static join-token secrets, enforce edge endpoints, stop greening `on` MFA ([4184fc3](https://github.com/unified-systems-com/teleport-tap/commit/4184fc3fe2e561488912309fb6235b33175f6754))
