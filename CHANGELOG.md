# Changelog

## [0.0.8](https://github.com/cccteam/deployment-tools/compare/v0.0.7...v0.0.8) (2026-12-21)


### Code Upgrade

* **deps:** Go 1.27.3; crypto/x509 GO-2026-6809 fixed ([#28](https://github.com/cccteam/deployment-tools/issues/28)) ([cf0aa1f](https://github.com/cccteam/deployment-tools/commit/cf0aa1f8d1c1fb9e5b02ab1df6e657ec26e51462))
* **deps:** Go 1.27.5; net/http GO-2026-7052 fixed ([#33](https://github.com/cccteam/deployment-tools/issues/33)) ([383ec44](https://github.com/cccteam/deployment-tools/commit/383ec448405b217b3aad5a3e6755f7856a9e2873))

## [0.0.7](https://github.com/cccteam/deployment-tools/compare/v0.0.6...v0.0.7) (2026-10-09)


### Code Upgrade

* **deps:** bump google.golang.org/api ([#26](https://github.com/cccteam/deployment-tools/issues/26)) ([6ef0b04](https://github.com/cccteam/deployment-tools/commit/6ef0b0484e8db0d83aa2dad24618e0a0800014e8))
* **deps:** bump the github-actions group with 2 updates ([#25](https://github.com/cccteam/deployment-tools/issues/25)) ([b630208](https://github.com/cccteam/deployment-tools/commit/b630208a46828a4e15e6f0b8efbef69af725d94d))
* **deps:** Go 1.26.9 and golang.org/x/net v0.60.0; net/http GO-2026-6612, GO-2026-6613 and GO-2026-6617 fixed ([#23](https://github.com/cccteam/deployment-tools/issues/23)) ([dc4d865](https://github.com/cccteam/deployment-tools/commit/dc4d865190cb1b33caf60133866a428a0b04733f))
* **deps:** golang-security-scan v8.2.1 with its Grype switch; checkout v6, setup-go v6, create-github-app-token v3 ([#15](https://github.com/cccteam/deployment-tools/issues/15)) ([f5e0eab](https://github.com/cccteam/deployment-tools/commit/f5e0eab18c21a6da7c20a0306a620470eff896f3))

## [0.0.6](https://github.com/cccteam/deployment-tools/compare/v0.0.5...v0.0.6) (2026-09-16)


### Features

* **stagedb:** add Spanner backup and restore command (PLAT-2558) ([#19](https://github.com/cccteam/deployment-tools/issues/19)) ([678133d](https://github.com/cccteam/deployment-tools/commit/678133ddd9a10ab45030a3dcf8a40509f5f2e2a8))

## [0.0.5](https://github.com/cccteam/deployment-tools/compare/v0.0.4...v0.0.5) (2026-09-09)


### Bug Fixes

* bump db-initiator to v0.3.16 to stop reload-db DeadlineExceeded ([#17](https://github.com/cccteam/deployment-tools/issues/17)) ([e0906b9](https://github.com/cccteam/deployment-tools/commit/e0906b937b5ef9282bfde66e54ef5eb0a2f1d87b))

## [0.0.4](https://github.com/cccteam/deployment-tools/compare/v0.0.3...v0.0.4) (2026-05-07)


### Features

* support multiple schema migration directories ([#13](https://github.com/cccteam/deployment-tools/issues/13)) ([5c7db57](https://github.com/cccteam/deployment-tools/commit/5c7db573d1715bbd61c5ac731234978238a6fe11))

## [0.0.3](https://github.com/cccteam/deployment-tools/compare/v0.0.2...v0.0.3) (2026-01-29)


### Bug Fixes

* release issue ([#6](https://github.com/cccteam/deployment-tools/issues/6)) ([9aebfdb](https://github.com/cccteam/deployment-tools/commit/9aebfdb3499fe140a9f0f5bc3a46d2325679500b))

## [0.0.2](https://github.com/cccteam/deployment-tools/compare/v0.0.1...v0.0.2) (2026-01-29)


### Code Refactoring

* Use db-initiator instead of internal pkg ([#4](https://github.com/cccteam/deployment-tools/issues/4)) ([8e04a74](https://github.com/cccteam/deployment-tools/commit/8e04a7422ebf475906eec269e64ed8734325c2b5))

## 0.0.1 (2026-01-07)


### Features

* add bootstrap command ([ffed557](https://github.com/cccteam/deployment-tools/commit/ffed557ffe43a9b5a7b40339876faab1d5a5ccb0))
* Add bootstrap command ([2a130bd](https://github.com/cccteam/deployment-tools/commit/2a130bd3814823d1e257e96833c143f113cc83d2))
* Add db commands ([d7661f6](https://github.com/cccteam/deployment-tools/commit/d7661f6b5af78ec82dca578c1777681704706353))
* resolve command ([e54b0ec](https://github.com/cccteam/deployment-tools/commit/e54b0ec38ececad77de12d857036570556a73d12))


### Bug Fixes

* Add env tags ([966fca5](https://github.com/cccteam/deployment-tools/commit/966fca5cd7973c6383e62bafb0022a5385e6588e))
* cleanup ([6e84c64](https://github.com/cccteam/deployment-tools/commit/6e84c6432dbf741ad8f5f968859c91870b2d4488))
* tweak flag ([57158c3](https://github.com/cccteam/deployment-tools/commit/57158c322f6a5991b3951b18595ed36a6bb3564f))
