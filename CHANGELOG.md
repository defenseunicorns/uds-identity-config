# Changelog

## [0.35.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.34.0...v0.35.0) (2026-12-17)


### ⚠ BREAKING CHANGES

* **keycloak:** Remove protocol mappers targeting nonce before upgrading. Keycloak manages nonce internally.

### Bug Fixes

* **keycloak:** align protected token claims with Keycloak ([4fdcc44](https://github.com/defenseunicorns/uds-identity-config/commit/4fdcc444f9545b5c30be2a8e7f2cf1f849c694e3))

## [0.34.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.33.0...v0.34.0) (2026-12-15)


### Features

* add live password feedback ([#965](https://github.com/defenseunicorns/uds-identity-config/issues/965)) ([f25c4f6](https://github.com/defenseunicorns/uds-identity-config/commit/f25c4f6897db30cc8c1908e63820254cce6f54a8))


### Miscellaneous

* **deps:** update all dependencies ([#983](https://github.com/defenseunicorns/uds-identity-config/issues/983)) ([41af124](https://github.com/defenseunicorns/uds-identity-config/commit/41af124f44457d5635f212570b1f4d31df15d0cb))
* **deps:** update all dependencies ([#986](https://github.com/defenseunicorns/uds-identity-config/issues/986)) ([c52bdb4](https://github.com/defenseunicorns/uds-identity-config/commit/c52bdb486576146f022ae0c18d5af197fa9cbb31))
* **deps:** update gha-deps ([#982](https://github.com/defenseunicorns/uds-identity-config/issues/982)) ([338a215](https://github.com/defenseunicorns/uds-identity-config/commit/338a215b825039bd9c3ddcdaf083f0ed08be8e8b))
* **deps:** update plugin-deps to v5.25.0 ([#984](https://github.com/defenseunicorns/uds-identity-config/issues/984)) ([3a7bb06](https://github.com/defenseunicorns/uds-identity-config/commit/3a7bb06c01b2b1f46875c650f9e5e4355a75e4b9))

## [0.33.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.32.7...v0.33.0) (2026-11-23)


### ⚠ BREAKING CHANGES

* Ownership checks in the `uds` realm now cover client roles and secrets. Clients created and still managed by the UDS Operator or Fleet Admin normally need no update. Keycloak already sets `created-by` to `uds-operator` or `uds-fleet-admin`, respectively.

  If `Package` SSO reconciliation fails with `unauthorized_client`, or a request for a client role or secret returns `403 Forbidden`, check `created-by` on the affected Keycloak client. It may be missing on a manually created client or name a previous owner after a handoff. If needed, set it to the managing service account’s client ID.

  Clients managed only by OpenTofu need no update unless `uds-opentofu-client` is enrolled in `ownership-enforced-clients`.

### Features

* enforce client and role ownership for service accounts ([37490fe](https://github.com/defenseunicorns/uds-identity-config/commit/37490fee0b423841a59e8ad32e5bf8c63e2e5691))


### Miscellaneous

* **deps:** update all dependencies ([#977](https://github.com/defenseunicorns/uds-identity-config/issues/977)) ([842cf67](https://github.com/defenseunicorns/uds-identity-config/commit/842cf67507541fefeb50fd55ac66057538ac3d6e))
* **deps:** update gha-deps ([#978](https://github.com/defenseunicorns/uds-identity-config/issues/978)) ([9c88e0d](https://github.com/defenseunicorns/uds-identity-config/commit/9c88e0df6e3ee4d836e9da1cdc48bfd275e5adf9))
* **test:** refresh Cypress PKI fixtures ([#979](https://github.com/defenseunicorns/uds-identity-config/issues/979)) ([8352f14](https://github.com/defenseunicorns/uds-identity-config/commit/8352f149bb462228f744b687fc40a31555ee6619))

## [0.32.7](https://github.com/defenseunicorns/uds-identity-config/compare/v0.32.6...v0.32.7) (2026-11-13)


### Miscellaneous

* **deps:** update all dependencies ([#975](https://github.com/defenseunicorns/uds-identity-config/issues/975)) ([1b4d96d](https://github.com/defenseunicorns/uds-identity-config/commit/1b4d96dbdee2271aafcfa29c1a5d995b18b58de4))

## [0.32.6](https://github.com/defenseunicorns/uds-identity-config/compare/v0.32.5...v0.32.6) (2026-11-09)


### Bug Fixes

* **deps:** update plugin-deps to v26.8.2 ([#968](https://github.com/defenseunicorns/uds-identity-config/issues/968)) ([bf2c986](https://github.com/defenseunicorns/uds-identity-config/commit/bf2c986d7c8ce42f75bc18ded1c7a6b00632ca57))
* disable-inactive-users workflow role arguments should be unquoted ([#972](https://github.com/defenseunicorns/uds-identity-config/issues/972)) ([caf8aab](https://github.com/defenseunicorns/uds-identity-config/commit/caf8aabbc7418b617384d1e7782b630f11aa98b2))
* **keycloak:** prepare realms for Keycloak 26.8.2 ([#971](https://github.com/defenseunicorns/uds-identity-config/issues/971)) ([2445026](https://github.com/defenseunicorns/uds-identity-config/commit/244502619e41a985ec7f57c8314c6bdbac9685d8))
* **theme:** restore passwordless credential registration ([#974](https://github.com/defenseunicorns/uds-identity-config/issues/974)) ([3143a1a](https://github.com/defenseunicorns/uds-identity-config/commit/3143a1ab45c62e8e1a712a279799161d6328ef8a))


### Miscellaneous

* **deps:** update dependency defenseunicorns/uds-common to v1.33.0 ([#966](https://github.com/defenseunicorns/uds-identity-config/issues/966)) ([00a50de](https://github.com/defenseunicorns/uds-identity-config/commit/00a50de1bef17457f8d6b9c991291818662cd2eb))
* **deps:** update dependency defenseunicorns/uds-common to v1.33.1 ([#973](https://github.com/defenseunicorns/uds-identity-config/issues/973)) ([a11e115](https://github.com/defenseunicorns/uds-identity-config/commit/a11e115457bb15251e11cbf3fe1e83fccef434c9))
* **deps:** update gha-deps ([#969](https://github.com/defenseunicorns/uds-identity-config/issues/969)) ([2fe149e](https://github.com/defenseunicorns/uds-identity-config/commit/2fe149e33da21c4455d5f1e91bc96b9470c7adc6))

## [0.32.5](https://github.com/defenseunicorns/uds-identity-config/compare/v0.32.4...v0.32.5) (2026-11-03)


### Miscellaneous

* **deps:** update all dependencies ([#958](https://github.com/defenseunicorns/uds-identity-config/issues/958)) ([c2a3ab3](https://github.com/defenseunicorns/uds-identity-config/commit/c2a3ab3722c863995403fd0ad46e24b132fabcb5))
* **deps:** update all dependencies ([#962](https://github.com/defenseunicorns/uds-identity-config/issues/962)) ([2a8736c](https://github.com/defenseunicorns/uds-identity-config/commit/2a8736c716c241cb091c16706a3b9ca4f43ef666))
* **deps:** update dependency defenseunicorns/uds-cli to v0.41.0 ([#964](https://github.com/defenseunicorns/uds-identity-config/issues/964)) ([3a4da97](https://github.com/defenseunicorns/uds-identity-config/commit/3a4da97d25941db594fdf3d97dc1090995861fc5))
* **deps:** update dependency node to v26 ([#959](https://github.com/defenseunicorns/uds-identity-config/issues/959)) ([7f42e5f](https://github.com/defenseunicorns/uds-identity-config/commit/7f42e5f8100c848b8a9bce17f79fcd3896378256))
* **deps:** update dependency org.jacoco:jacoco-maven-plugin to v0.8.16 ([#960](https://github.com/defenseunicorns/uds-identity-config/issues/960)) ([a9489e0](https://github.com/defenseunicorns/uds-identity-config/commit/a9489e04d7e62d5cc02b99280220acb5589bf452))
* **deps:** update gha-deps to v1.13.2 ([#955](https://github.com/defenseunicorns/uds-identity-config/issues/955)) ([e2916ba](https://github.com/defenseunicorns/uds-identity-config/commit/e2916ba9d9a4e904357bd51b655458b319b8cb98))
* **deps:** update plugin-deps to v3.6.1 ([#956](https://github.com/defenseunicorns/uds-identity-config/issues/956)) ([e7e2060](https://github.com/defenseunicorns/uds-identity-config/commit/e7e2060ed72eaa1eec7645a9e0d9dd91c3b8b074))

## [0.32.4](https://github.com/defenseunicorns/uds-identity-config/compare/v0.32.3...v0.32.4) (2026-10-21)


### Bug Fixes

* **deps:** update plugin-deps ([#942](https://github.com/defenseunicorns/uds-identity-config/issues/942)) ([adeee2f](https://github.com/defenseunicorns/uds-identity-config/commit/adeee2fe2da46fac6a37bfc6414e0b81936e539e))


### Miscellaneous

* **deps:** update dependency defenseunicorns/uds-cli to v0.40.0 ([#954](https://github.com/defenseunicorns/uds-identity-config/issues/954)) ([9c22a61](https://github.com/defenseunicorns/uds-identity-config/commit/9c22a617c76008561626e667db80825f0c990000))
* **deps:** update gha-deps to v21.2.4 ([#952](https://github.com/defenseunicorns/uds-identity-config/issues/952)) ([f92f302](https://github.com/defenseunicorns/uds-identity-config/commit/f92f30264088e7c9e3a34148da9a17828b639681))

## [0.32.3](https://github.com/defenseunicorns/uds-identity-config/compare/v0.32.2...v0.32.3) (2026-10-21)


### Miscellaneous

* **deps:** bump BC-FIPS libraries v2.1.3 ([#951](https://github.com/defenseunicorns/uds-identity-config/issues/951)) ([88ea2ae](https://github.com/defenseunicorns/uds-identity-config/commit/88ea2aeab30deaecaf1e1b508ad51bfcd7435cf8))
* **deps:** update actions/setup-java action to v6.1.0 ([#949](https://github.com/defenseunicorns/uds-identity-config/issues/949)) ([00f19b5](https://github.com/defenseunicorns/uds-identity-config/commit/00f19b5c4b28dba45e5b4b9eb2e0faefca3c5e6c))
* **deps:** update all dependencies ([#945](https://github.com/defenseunicorns/uds-identity-config/issues/945)) ([206f017](https://github.com/defenseunicorns/uds-identity-config/commit/206f0175d10de7be88af6124682fa811f994a2b5))
* **deps:** update all dependencies ([#948](https://github.com/defenseunicorns/uds-identity-config/issues/948)) ([37bedc3](https://github.com/defenseunicorns/uds-identity-config/commit/37bedc372dc10ddc805f523e7ed0133e1ac65e43))
* **deps:** update gha-deps ([#946](https://github.com/defenseunicorns/uds-identity-config/issues/946)) ([f319594](https://github.com/defenseunicorns/uds-identity-config/commit/f31959466759488ac7df30d5cd5c75e9ec3297a3))

## [0.32.2](https://github.com/defenseunicorns/uds-identity-config/compare/v0.32.1...v0.32.2) (2026-10-07)


### Bug Fixes

* migrate legacy Keycloak frontend URL ([#943](https://github.com/defenseunicorns/uds-identity-config/issues/943)) ([4c040b4](https://github.com/defenseunicorns/uds-identity-config/commit/4c040b4b8fde11d657d9ba47f9355f6199a86830))


### Miscellaneous

* **deps:** update all dependencies ([#940](https://github.com/defenseunicorns/uds-identity-config/issues/940)) ([1b14b1e](https://github.com/defenseunicorns/uds-identity-config/commit/1b14b1e00cbe6050e8dffbe1f471aa803382d261))
* **deps:** update dependency defenseunicorns/uds-cli to v0.39.0 ([#944](https://github.com/defenseunicorns/uds-identity-config/issues/944)) ([be1de41](https://github.com/defenseunicorns/uds-identity-config/commit/be1de41de4dbdc85649ef34f43ffbeecb903012e))
* **deps:** update dependency prettier to v3.9.9 ([#937](https://github.com/defenseunicorns/uds-identity-config/issues/937)) ([4126589](https://github.com/defenseunicorns/uds-identity-config/commit/412658916d103903941b4c2142e027387129313c))
* **deps:** update gha-deps to v1.13.1 ([#941](https://github.com/defenseunicorns/uds-identity-config/issues/941)) ([b1cd7c6](https://github.com/defenseunicorns/uds-identity-config/commit/b1cd7c6f1ae36fd3905594922eb832b5578c95a0))

## [0.32.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.32.0...v0.32.1) (2026-09-24)


### Bug Fixes

* cypress 16 migration ([#923](https://github.com/defenseunicorns/uds-identity-config/issues/923)) ([5a3e15f](https://github.com/defenseunicorns/uds-identity-config/commit/5a3e15fe84b9a71757ad59d4259e60def65602af))
* **deps:** update plugin-deps to v26.7.4 ([#931](https://github.com/defenseunicorns/uds-identity-config/issues/931)) ([23f460b](https://github.com/defenseunicorns/uds-identity-config/commit/23f460bf59f7eb99d68ee185bb9d3c6c461d8108))
* use public origin for admin reset links ([#932](https://github.com/defenseunicorns/uds-identity-config/issues/932)) ([a42486c](https://github.com/defenseunicorns/uds-identity-config/commit/a42486c16cf179df3541b963fe888e7ae4e69e0a))


### Miscellaneous

* **deps:** update all dependencies ([#925](https://github.com/defenseunicorns/uds-identity-config/issues/925)) ([492f9c1](https://github.com/defenseunicorns/uds-identity-config/commit/492f9c1574ca2bfef9cc778f65c16314c879cc67))
* **deps:** update all dependencies ([#930](https://github.com/defenseunicorns/uds-identity-config/issues/930)) ([c4abba3](https://github.com/defenseunicorns/uds-identity-config/commit/c4abba3eeca2e414f51565b7ee8c29cfcb286e1e))
* **deps:** update dependency defenseunicorns/uds-common to v1.30.0 ([#936](https://github.com/defenseunicorns/uds-identity-config/issues/936)) ([f78cf99](https://github.com/defenseunicorns/uds-identity-config/commit/f78cf993d8a908fdad31546d51466c1f00d74013))
* **deps:** update gha-deps ([#926](https://github.com/defenseunicorns/uds-identity-config/issues/926)) ([3fc5771](https://github.com/defenseunicorns/uds-identity-config/commit/3fc57716f5a13bda06aeebbf3da7a8d471f99943))
* **deps:** update gha-deps ([#929](https://github.com/defenseunicorns/uds-identity-config/issues/929)) ([02c957a](https://github.com/defenseunicorns/uds-identity-config/commit/02c957a9d0d06ffe8f0b4147478cb3192a179dd4))
* **deps:** update gha-deps to v21.2.3 ([#934](https://github.com/defenseunicorns/uds-identity-config/issues/934)) ([9d29312](https://github.com/defenseunicorns/uds-identity-config/commit/9d29312b38c350cab2d571d37a592bb25960b4c4))
* limit permissions on tag-and-release workflow ([#928](https://github.com/defenseunicorns/uds-identity-config/issues/928)) ([83e0dfc](https://github.com/defenseunicorns/uds-identity-config/commit/83e0dfcc1b8193dadc36fd47823dbfb34a5d51cd))

## [0.32.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.31.0...v0.32.0) (2026-09-11)


### Features

* add cnss policy oid for sipr tokens ([#919](https://github.com/defenseunicorns/uds-identity-config/issues/919)) ([fa70aa7](https://github.com/defenseunicorns/uds-identity-config/commit/fa70aa78e51ecbb6e9747c9b1a613b42efbdc26f))


### Bug Fixes

* **deps:** update plugin-deps ([#921](https://github.com/defenseunicorns/uds-identity-config/issues/921)) ([683f3bc](https://github.com/defenseunicorns/uds-identity-config/commit/683f3bc4fcf5ed9c87eb5c461ef3aaa57dc7a83c))


### Miscellaneous

* **deps:** update all dependencies ([#920](https://github.com/defenseunicorns/uds-identity-config/issues/920)) ([4e3a62f](https://github.com/defenseunicorns/uds-identity-config/commit/4e3a62f09ac3753b82077ed53a1827d62b42dcbb))
* **deps:** update dependency cypress to v15.21.1 ([#917](https://github.com/defenseunicorns/uds-identity-config/issues/917)) ([c63317a](https://github.com/defenseunicorns/uds-identity-config/commit/c63317a9aefd787b137a397dd65858bb54b6a643))
* **deps:** update dependency defenseunicorns/uds-cli to v0.37.0 ([#922](https://github.com/defenseunicorns/uds-identity-config/issues/922)) ([896a7d5](https://github.com/defenseunicorns/uds-identity-config/commit/896a7d549ff0b116278779e9416ce32d9404a60c))

## [0.31.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.30.0...v0.31.0) (2026-08-28)


### Features

* add request-aware keycloak hostname provider ([#911](https://github.com/defenseunicorns/uds-identity-config/issues/911)) ([1e6dbb5](https://github.com/defenseunicorns/uds-identity-config/commit/1e6dbb53a997eea8643e58765d4248618e54c634))


### Bug Fixes

* **deps:** update plugin-deps to v26.7.2 ([#913](https://github.com/defenseunicorns/uds-identity-config/issues/913)) ([c0aeecf](https://github.com/defenseunicorns/uds-identity-config/commit/c0aeecf9554da3e01c3c2889fc8218cb275b730b))


### Miscellaneous

* **deps:** update actions/setup-java action to v6 ([#916](https://github.com/defenseunicorns/uds-identity-config/issues/916)) ([b62e93a](https://github.com/defenseunicorns/uds-identity-config/commit/b62e93a738e2abd0d8579b1408d7b09af4a068f7))
* **deps:** update defenseunicorns/setup-uds action to v1.0.2 ([#906](https://github.com/defenseunicorns/uds-identity-config/issues/906)) ([c08096b](https://github.com/defenseunicorns/uds-identity-config/commit/c08096b869a7e84d08af5e4a949b7b14ecf371bf))
* **deps:** update dependency cypress to v15.21.0 ([#912](https://github.com/defenseunicorns/uds-identity-config/issues/912)) ([f2d2065](https://github.com/defenseunicorns/uds-identity-config/commit/f2d206520a27dd6ada89d2f312614bb06b5f8e2a))
* **deps:** update dependency defenseunicorns/uds-common to v1.28.0 ([#909](https://github.com/defenseunicorns/uds-identity-config/issues/909)) ([792627f](https://github.com/defenseunicorns/uds-identity-config/commit/792627f398ed92671b3461cd85424ef60c1a3640))
* **deps:** update dependency defenseunicorns/uds-common to v1.28.1 ([#915](https://github.com/defenseunicorns/uds-identity-config/issues/915)) ([108d8ba](https://github.com/defenseunicorns/uds-identity-config/commit/108d8ba22102bad54aba8269bee3d26a1ddcf65e))
* **deps:** update dependency zarf-dev/zarf to v0.84.0 ([#910](https://github.com/defenseunicorns/uds-identity-config/issues/910)) ([bf6eecf](https://github.com/defenseunicorns/uds-identity-config/commit/bf6eecf5d5e278a570aae71915814b3c55972508))
* **deps:** update gha-deps ([#914](https://github.com/defenseunicorns/uds-identity-config/issues/914)) ([40c2ddc](https://github.com/defenseunicorns/uds-identity-config/commit/40c2ddc9357964c532e98df5e8887f482eb7095c))

## [0.30.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.29.0...v0.30.0) (2026-08-18)


### Features

* verify dod cert checksum ([#899](https://github.com/defenseunicorns/uds-identity-config/issues/899)) ([ac7ab61](https://github.com/defenseunicorns/uds-identity-config/commit/ac7ab6164837581626c8e540cebf4d959461c838))


### Bug Fixes

* **CORE-653:** stop validating full scope in client policy ([#901](https://github.com/defenseunicorns/uds-identity-config/issues/901)) ([b0e1894](https://github.com/defenseunicorns/uds-identity-config/commit/b0e18947ed0ce1181178946813ab2b859b7cd16a))
* **deps:** update plugin-deps to v26.7.0 ([#886](https://github.com/defenseunicorns/uds-identity-config/issues/886)) ([864c6a9](https://github.com/defenseunicorns/uds-identity-config/commit/864c6a9c9a8450c5b1bcb5a2df564bbfe6db087a))
* **deps:** update plugin-deps to v26.7.1 ([#900](https://github.com/defenseunicorns/uds-identity-config/issues/900)) ([e5c4967](https://github.com/defenseunicorns/uds-identity-config/commit/e5c496778c8a8ec6e7fd8f7444f3f11021f0d749))
* enforce password validation for registration ([#905](https://github.com/defenseunicorns/uds-identity-config/issues/905)) ([b87fe56](https://github.com/defenseunicorns/uds-identity-config/commit/b87fe56fdd4155aa9ee2e8c542beedc799b7e454))


### Miscellaneous

* **deps:** update actions/setup-java action to v5.7.0 ([#897](https://github.com/defenseunicorns/uds-identity-config/issues/897)) ([2730330](https://github.com/defenseunicorns/uds-identity-config/commit/273033050447699b47c9e3e9a01ef0f247a20e0d))
* **deps:** update all dependencies ([#885](https://github.com/defenseunicorns/uds-identity-config/issues/885)) ([d3ce5d9](https://github.com/defenseunicorns/uds-identity-config/commit/d3ce5d9e97e101dba46d4950ca0a8e9d2404d975))
* **deps:** update all dependencies ([#890](https://github.com/defenseunicorns/uds-identity-config/issues/890)) ([e82878f](https://github.com/defenseunicorns/uds-identity-config/commit/e82878f53323fb6571d46cd16581ab4e17ede2ed))
* **deps:** update all dependencies ([#893](https://github.com/defenseunicorns/uds-identity-config/issues/893)) ([20b6d38](https://github.com/defenseunicorns/uds-identity-config/commit/20b6d38e8999030de0cc609bccfa713a953560b8))
* **deps:** update all dependencies ([#896](https://github.com/defenseunicorns/uds-identity-config/issues/896)) ([0e8f0dc](https://github.com/defenseunicorns/uds-identity-config/commit/0e8f0dcc4daa74900bd0dd95e489540e99cbdb7b))
* **deps:** update dependency defenseunicorns/uds-cli to v0.34.1 ([#891](https://github.com/defenseunicorns/uds-identity-config/issues/891)) ([b90ded0](https://github.com/defenseunicorns/uds-identity-config/commit/b90ded06edfd8c30eda9cdaf462426f803991307))
* **deps:** update dependency defenseunicorns/uds-cli to v0.35.1 ([#898](https://github.com/defenseunicorns/uds-identity-config/issues/898)) ([a052f51](https://github.com/defenseunicorns/uds-identity-config/commit/a052f5197fa71afede5924efda296d7d6c2d4a35))
* **deps:** update gha-deps ([#887](https://github.com/defenseunicorns/uds-identity-config/issues/887)) ([a296a98](https://github.com/defenseunicorns/uds-identity-config/commit/a296a98251e7de81904581350eb675e280ff6bc5))
* **deps:** update gha-deps ([#889](https://github.com/defenseunicorns/uds-identity-config/issues/889)) ([7045bbf](https://github.com/defenseunicorns/uds-identity-config/commit/7045bbf2a92b5ae527781d5927facb81126f605d))
* **deps:** update gha-deps ([#892](https://github.com/defenseunicorns/uds-identity-config/issues/892)) ([ae97705](https://github.com/defenseunicorns/uds-identity-config/commit/ae97705fbf055d26ad705376700dc2460545fd9a))
* **deps:** update gha-deps ([#894](https://github.com/defenseunicorns/uds-identity-config/issues/894)) ([a5c85b2](https://github.com/defenseunicorns/uds-identity-config/commit/a5c85b26f23fefb38cff738d9719b94f78795fd0))
* **deps:** update gha-deps ([#895](https://github.com/defenseunicorns/uds-identity-config/issues/895)) ([92838e3](https://github.com/defenseunicorns/uds-identity-config/commit/92838e36d9638b37db3e57c55fe2ab2eba9312c3))
* **deps:** update gha-deps to v21.2.2 ([#904](https://github.com/defenseunicorns/uds-identity-config/issues/904)) ([66c8c10](https://github.com/defenseunicorns/uds-identity-config/commit/66c8c10a27a05ebdb1690a8d3af13b85bd94d9e4))

## [0.29.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.28.0...v0.29.0) (2026-06-26)


### Features

* add uds-fleet-admin client and implement jwt auth with issuer auto-discovery ([#877](https://github.com/defenseunicorns/uds-identity-config/issues/877)) ([79fd9f0](https://github.com/defenseunicorns/uds-identity-config/commit/79fd9f06496cbf7271e9cb9553c774da717d0a31))


### Miscellaneous

* **deps:** update all dependencies ([#875](https://github.com/defenseunicorns/uds-identity-config/issues/875)) ([787d174](https://github.com/defenseunicorns/uds-identity-config/commit/787d174b082fbde4bb8c0a1e9e7fd9645e94da98))
* **deps:** update all dependencies ([#884](https://github.com/defenseunicorns/uds-identity-config/issues/884)) ([20cfd2a](https://github.com/defenseunicorns/uds-identity-config/commit/20cfd2ad717d8964f29eeff0ce25de10afdc063d))
* **deps:** update gha-deps ([#879](https://github.com/defenseunicorns/uds-identity-config/issues/879)) ([4671f46](https://github.com/defenseunicorns/uds-identity-config/commit/4671f46241b59fd6d83d61d104d6237d3d6561c5))
* **deps:** update gha-deps ([#883](https://github.com/defenseunicorns/uds-identity-config/issues/883)) ([9eb506b](https://github.com/defenseunicorns/uds-identity-config/commit/9eb506b3656e22ea2fbf4b2b100f265aa00e3ab5))
* **deps:** update plugin-deps to v0.8.15 ([#876](https://github.com/defenseunicorns/uds-identity-config/issues/876)) ([f5bd84d](https://github.com/defenseunicorns/uds-identity-config/commit/f5bd84d249562cb337ce4f720020b1d62dc0d25d))

## [0.28.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.27.0...v0.28.0) (2026-06-05)


### Features

* add usercertificateSKI user attribute from x509 cert ([#871](https://github.com/defenseunicorns/uds-identity-config/issues/871)) ([b0461b5](https://github.com/defenseunicorns/uds-identity-config/commit/b0461b5de4d29dc9aa324ad63a1f611f9cf7c61b))


### Bug Fixes

* **ci:** e2e tests breaking because of envoyfilter hanging on grafana ([#870](https://github.com/defenseunicorns/uds-identity-config/issues/870)) ([621a4db](https://github.com/defenseunicorns/uds-identity-config/commit/621a4db9441b1b5c160fddbb7b8380e21f22e433))
* **deps:** update keycloak.version to v26.6.3 [security] ([#873](https://github.com/defenseunicorns/uds-identity-config/issues/873)) ([3b0065c](https://github.com/defenseunicorns/uds-identity-config/commit/3b0065c753c289dbcc0a48dc8309e402354a253c))
* **deps:** update plugin-deps ([#866](https://github.com/defenseunicorns/uds-identity-config/issues/866)) ([0010a3d](https://github.com/defenseunicorns/uds-identity-config/commit/0010a3d8412ec77b1b5741d8b8978ea2f9da4376))
* **deps:** update plugin-deps to v26.6.1 ([#859](https://github.com/defenseunicorns/uds-identity-config/issues/859)) ([9b981c1](https://github.com/defenseunicorns/uds-identity-config/commit/9b981c1510b52a8e0a37fc97294430f999168ed0))


### Miscellaneous

* **deps:** update all dependencies ([#861](https://github.com/defenseunicorns/uds-identity-config/issues/861)) ([19378c1](https://github.com/defenseunicorns/uds-identity-config/commit/19378c1d019402aa448286081d7a67956c39ff5b))
* **deps:** update all dependencies ([#869](https://github.com/defenseunicorns/uds-identity-config/issues/869)) ([239e90d](https://github.com/defenseunicorns/uds-identity-config/commit/239e90d222d0c0940854eaf0e6fc796a5611391b))
* **deps:** update dependency defenseunicorns/uds-common to v1.24.10 ([#858](https://github.com/defenseunicorns/uds-identity-config/issues/858)) ([fe0a21d](https://github.com/defenseunicorns/uds-identity-config/commit/fe0a21dfa83284c9f9a93bb2025451efae79be72))
* **deps:** update dependency defenseunicorns/uds-common to v1.24.11 ([#864](https://github.com/defenseunicorns/uds-identity-config/issues/864)) ([f8185ea](https://github.com/defenseunicorns/uds-identity-config/commit/f8185ea2ae7dc845c553d563c3935cf22a435d2d))
* **deps:** update dependency defenseunicorns/uds-common to v1.24.8 ([#854](https://github.com/defenseunicorns/uds-identity-config/issues/854)) ([b23636f](https://github.com/defenseunicorns/uds-identity-config/commit/b23636f4ee0dd874b1b5cf8e2870e0fcf5fe7a88))
* **deps:** update dependency defenseunicorns/uds-common to v1.24.9 ([#856](https://github.com/defenseunicorns/uds-identity-config/issues/856)) ([f5a50e5](https://github.com/defenseunicorns/uds-identity-config/commit/f5a50e5b72dbaffee6bcec1ded40f5f755606051))
* **deps:** update dependency opentofu/opentofu to v1.12.0 ([#862](https://github.com/defenseunicorns/uds-identity-config/issues/862)) ([153d123](https://github.com/defenseunicorns/uds-identity-config/commit/153d1235ec8157dec3cb0ee84fb0d54008dace1a))
* **deps:** update gha-deps ([#860](https://github.com/defenseunicorns/uds-identity-config/issues/860)) ([675f495](https://github.com/defenseunicorns/uds-identity-config/commit/675f49568ea5dfb7ae10e3c2926a868b6c80c4f2))
* **deps:** update gha-deps ([#867](https://github.com/defenseunicorns/uds-identity-config/issues/867)) ([a44a06e](https://github.com/defenseunicorns/uds-identity-config/commit/a44a06e96d20dad97f6b5d3bce010aaa1d439634))
* **deps:** update gha-deps to v0.32.0 ([#872](https://github.com/defenseunicorns/uds-identity-config/issues/872)) ([86061c9](https://github.com/defenseunicorns/uds-identity-config/commit/86061c92d44a04c01d86dadf4157565e034d7d33))
* **deps:** update gha-deps to v21 ([#857](https://github.com/defenseunicorns/uds-identity-config/issues/857)) ([581aac2](https://github.com/defenseunicorns/uds-identity-config/commit/581aac2b2c68161f75335c3825e01e3f66fabb58))
* **deps:** update opentofu/setup-opentofu action to v2.0.1 ([#863](https://github.com/defenseunicorns/uds-identity-config/issues/863)) ([1c94d93](https://github.com/defenseunicorns/uds-identity-config/commit/1c94d93e6ae609541e26fa86d1d9b88500631f15))
* rename uds to unified defense stack ([#868](https://github.com/defenseunicorns/uds-identity-config/issues/868)) ([95ea52e](https://github.com/defenseunicorns/uds-identity-config/commit/95ea52ea687faed7a7c2d6d6417c7c6067908fc7))


### Documentation

* add SECURITY.md and rename LICENSE.md to LICENSE ([#865](https://github.com/defenseunicorns/uds-identity-config/issues/865)) ([db15b7b](https://github.com/defenseunicorns/uds-identity-config/commit/db15b7b9471168912a4be16d5717c09d8d829a28))

## [0.27.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.26.1...v0.27.0) (2026-05-04)


### Features

* limit max registered clients ([#849](https://github.com/defenseunicorns/uds-identity-config/issues/849)) ([9e68bd1](https://github.com/defenseunicorns/uds-identity-config/commit/9e68bd1a6322ff42a3eb6d8fbcf90279a1ce4118))


### Bug Fixes

* update codeowners to foundation ([#851](https://github.com/defenseunicorns/uds-identity-config/issues/851)) ([c82cddb](https://github.com/defenseunicorns/uds-identity-config/commit/c82cddb9a0fdd1276467cba824cbb8ebddfe4acc))


### Miscellaneous

* **deps:** update all dependencies ([#852](https://github.com/defenseunicorns/uds-identity-config/issues/852)) ([da9dcc6](https://github.com/defenseunicorns/uds-identity-config/commit/da9dcc6fc4a3d23cb5f86a5b07c20cec4dd100a0))
* **deps:** update gha-deps ([#850](https://github.com/defenseunicorns/uds-identity-config/issues/850)) ([894a435](https://github.com/defenseunicorns/uds-identity-config/commit/894a4358d4758f041f44f84fc2f091486d106604))

## [0.26.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.26.0...v0.26.1) (2026-04-27)


### Miscellaneous

* **deps:** update all dependencies ([#833](https://github.com/defenseunicorns/uds-identity-config/issues/833)) ([cb7e38d](https://github.com/defenseunicorns/uds-identity-config/commit/cb7e38d4663a559b9932ec4c536c01cf7a96398d))
* **deps:** update all dependencies ([#837](https://github.com/defenseunicorns/uds-identity-config/issues/837)) ([94baec8](https://github.com/defenseunicorns/uds-identity-config/commit/94baec8a0ad0158f551bbc34f183c28ccd91067a))
* **deps:** update dependency cypress to v15.14.1 ([#844](https://github.com/defenseunicorns/uds-identity-config/issues/844)) ([8c9de18](https://github.com/defenseunicorns/uds-identity-config/commit/8c9de18c6c07e7a7209ca7aa9553b64702122c82))
* **deps:** update dependency defenseunicorns/uds-cli to v0.30.3 ([#839](https://github.com/defenseunicorns/uds-identity-config/issues/839)) ([bb065b8](https://github.com/defenseunicorns/uds-identity-config/commit/bb065b84727b0a2a9d256c2d10ccd3c6fcb7287c))
* **deps:** update gha-deps ([#834](https://github.com/defenseunicorns/uds-identity-config/issues/834)) ([911c72b](https://github.com/defenseunicorns/uds-identity-config/commit/911c72be1bba03010d4b45d8b0de3dfc3a2ecd6e))
* **deps:** update gha-deps ([#842](https://github.com/defenseunicorns/uds-identity-config/issues/842)) ([e6e159f](https://github.com/defenseunicorns/uds-identity-config/commit/e6e159fd6f48e6d987f22dae03a8771da50aec6f))
* **deps:** update googleapis/release-please-action action to v5 ([#846](https://github.com/defenseunicorns/uds-identity-config/issues/846)) ([080f1ea](https://github.com/defenseunicorns/uds-identity-config/commit/080f1ea4fcc00f022e9feae2ffb3c1eac332e7b5))

## [0.26.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.25.0...v0.26.0) (2026-04-13)


### Features

* inactive user disabled account workflow ([#828](https://github.com/defenseunicorns/uds-identity-config/issues/828)) ([040352d](https://github.com/defenseunicorns/uds-identity-config/commit/040352db0af259b4c880ebebe483aa2b0cb873be))
* signed jwts for the uds operator ([#830](https://github.com/defenseunicorns/uds-identity-config/issues/830)) ([e158d15](https://github.com/defenseunicorns/uds-identity-config/commit/e158d15694ac0fb4c44fedb3cd41642a8b615aff))


### Bug Fixes

* **deps:** update plugin-deps to v26.5.6 ([#822](https://github.com/defenseunicorns/uds-identity-config/issues/822)) ([e26b9e2](https://github.com/defenseunicorns/uds-identity-config/commit/e26b9e2610fbdd0d7c279a73ff6c7dfaa18091cf))
* **deps:** update plugin-deps to v26.5.7 ([#827](https://github.com/defenseunicorns/uds-identity-config/issues/827)) ([55bee5b](https://github.com/defenseunicorns/uds-identity-config/commit/55bee5bb92c27b092379e006527313e43f91a168))


### Miscellaneous

* **deps:** update all dependencies ([#823](https://github.com/defenseunicorns/uds-identity-config/issues/823)) ([46351e4](https://github.com/defenseunicorns/uds-identity-config/commit/46351e40f656fc53b00a2be1553f983ec2f562f9))
* **deps:** update all dependencies ([#831](https://github.com/defenseunicorns/uds-identity-config/issues/831)) ([3442178](https://github.com/defenseunicorns/uds-identity-config/commit/3442178b75316229769565952a439a23b0f81726))
* **deps:** update dependency defenseunicorns/uds-cli to v0.30.0 ([#824](https://github.com/defenseunicorns/uds-identity-config/issues/824)) ([6017c7b](https://github.com/defenseunicorns/uds-identity-config/commit/6017c7b6cf0380509b0b9c73eb3383a7db9123dc))
* **deps:** update dependency defenseunicorns/uds-cli to v0.30.2 ([#832](https://github.com/defenseunicorns/uds-identity-config/issues/832)) ([2b39e0d](https://github.com/defenseunicorns/uds-identity-config/commit/2b39e0da3b995c0662e503129174490c85bffa22))
* **docs:** remove migrated docs and add migration link dev doc ([#825](https://github.com/defenseunicorns/uds-identity-config/issues/825)) ([25a87a6](https://github.com/defenseunicorns/uds-identity-config/commit/25a87a680b940c4ce118da1ee98b06a607194343))

## [0.25.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.24.0...v0.25.0) (2026-03-19)


### Features

* add override for keycloak display name ([#820](https://github.com/defenseunicorns/uds-identity-config/issues/820)) ([5a3a457](https://github.com/defenseunicorns/uds-identity-config/commit/5a3a457a8086596a696554925856fcc8274f2909))


### Miscellaneous

* **deps:** update dependency cypress to v15.12.0 ([#818](https://github.com/defenseunicorns/uds-identity-config/issues/818)) ([385bc8f](https://github.com/defenseunicorns/uds-identity-config/commit/385bc8f54e85d88edc0dd86b6cfba6bdcbd8332b))
* **deps:** update gha-deps to v20.4.4 ([#816](https://github.com/defenseunicorns/uds-identity-config/issues/816)) ([2ab0f01](https://github.com/defenseunicorns/uds-identity-config/commit/2ab0f01222f5052e0fe476d410f2abfcd34b0f84))
* **deps:** update gha-deps to v20.5.0 ([#819](https://github.com/defenseunicorns/uds-identity-config/issues/819)) ([1fbf2bb](https://github.com/defenseunicorns/uds-identity-config/commit/1fbf2bb286616acebc3a5374ded9f9848ef2c0b5))
* **deps:** update opentofu/setup-opentofu action to v2 ([#821](https://github.com/defenseunicorns/uds-identity-config/issues/821)) ([f808875](https://github.com/defenseunicorns/uds-identity-config/commit/f808875c89e93743304f62f4701eae8754085f7e))
* **deps:** update plugin-deps to v5.23.0 ([#814](https://github.com/defenseunicorns/uds-identity-config/issues/814)) ([6bbc270](https://github.com/defenseunicorns/uds-identity-config/commit/6bbc270f082817360a081201030b04bfe1acc2b9))

## [0.24.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.23.0...v0.24.0) (2026-03-06)


### Features

* adr on future evolution ([#748](https://github.com/defenseunicorns/uds-identity-config/issues/748)) ([df04f73](https://github.com/defenseunicorns/uds-identity-config/commit/df04f736625a51c0ca8f93cf49ddc15d5a2a80df))
* expose x509 crl realm configurations ([#802](https://github.com/defenseunicorns/uds-identity-config/issues/802)) ([d4ff548](https://github.com/defenseunicorns/uds-identity-config/commit/d4ff548b46fab6ae8db67f5ba1521a6116a9fbcc))
* new Doug logo ([#777](https://github.com/defenseunicorns/uds-identity-config/issues/777)) ([553dc39](https://github.com/defenseunicorns/uds-identity-config/commit/553dc3963e17e0e9be82c624a098faa7b749d414))


### Bug Fixes

* cac detection when using bcustom back button ([#792](https://github.com/defenseunicorns/uds-identity-config/issues/792)) ([6d3078a](https://github.com/defenseunicorns/uds-identity-config/commit/6d3078ae1126f65d07433bd66b91811b1eb67e50))
* **deps:** update plugin-deps ([#800](https://github.com/defenseunicorns/uds-identity-config/issues/800)) ([17c9386](https://github.com/defenseunicorns/uds-identity-config/commit/17c93861e46875408635bdbb79d3f87ffc312d0a))
* **deps:** update plugin-deps to v26.5.2 ([#779](https://github.com/defenseunicorns/uds-identity-config/issues/779)) ([6f6d879](https://github.com/defenseunicorns/uds-identity-config/commit/6f6d879150e31e6a9141e65a43c0aa993c15b59b))
* **deps:** update plugin-deps to v26.5.3 ([#793](https://github.com/defenseunicorns/uds-identity-config/issues/793)) ([2ab83ba](https://github.com/defenseunicorns/uds-identity-config/commit/2ab83bafb665df12c63209fdc7988fdd6f2ad74e))
* **deps:** update plugin-deps to v26.5.5 ([#810](https://github.com/defenseunicorns/uds-identity-config/issues/810)) ([9519237](https://github.com/defenseunicorns/uds-identity-config/commit/9519237951a272d788bba32464c25188ab74a227))


### Miscellaneous

* **deps:** update actions/upload-artifact action to v7 ([#806](https://github.com/defenseunicorns/uds-identity-config/issues/806)) ([4b75342](https://github.com/defenseunicorns/uds-identity-config/commit/4b75342c43e85ecda643b5a7a0f704ed2f5f4d8f))
* **deps:** update all dependencies ([#794](https://github.com/defenseunicorns/uds-identity-config/issues/794)) ([ee454b8](https://github.com/defenseunicorns/uds-identity-config/commit/ee454b8435533f5e33a141e5851433cb334b9593))
* **deps:** update all dependencies ([#805](https://github.com/defenseunicorns/uds-identity-config/issues/805)) ([7b84f8b](https://github.com/defenseunicorns/uds-identity-config/commit/7b84f8bcbe92579192e2b023fe2902330558f064))
* **deps:** update all dependencies ([#809](https://github.com/defenseunicorns/uds-identity-config/issues/809)) ([501f800](https://github.com/defenseunicorns/uds-identity-config/commit/501f8003987ea0c0b3703e02606d116c669af6f4))
* **deps:** update dependency defenseunicorns/lula to v0.9.3 ([#786](https://github.com/defenseunicorns/uds-identity-config/issues/786)) ([0157c3c](https://github.com/defenseunicorns/uds-identity-config/commit/0157c3c3263b18c30f5e5043fa23eb64d3d165ef))
* **deps:** update dependency defenseunicorns/lula to v0.9.5 ([#801](https://github.com/defenseunicorns/uds-identity-config/issues/801)) ([6f5cf0a](https://github.com/defenseunicorns/uds-identity-config/commit/6f5cf0ad8e0d8148c6baf478df5b80e633549328))
* **deps:** update dependency defenseunicorns/uds-cli to v0.28.3 ([#803](https://github.com/defenseunicorns/uds-identity-config/issues/803)) ([ad1c14d](https://github.com/defenseunicorns/uds-identity-config/commit/ad1c14de632a714669e19315a2958d4579493b90))
* **deps:** update dependency defenseunicorns/uds-cli to v0.29.0 ([#812](https://github.com/defenseunicorns/uds-identity-config/issues/812)) ([52290c1](https://github.com/defenseunicorns/uds-identity-config/commit/52290c1ee29ac483de85e78606017e5a0cda3de5))
* **deps:** update dependency zarf-dev/zarf to v0.70.1 ([#778](https://github.com/defenseunicorns/uds-identity-config/issues/778)) ([9b41dec](https://github.com/defenseunicorns/uds-identity-config/commit/9b41dec798d44ad3323d028881dd21ba087cbf57))
* **deps:** update dependency zarf-dev/zarf to v0.73.0 ([#799](https://github.com/defenseunicorns/uds-identity-config/issues/799)) ([509f99d](https://github.com/defenseunicorns/uds-identity-config/commit/509f99d89c4239fc2618e946d8c04a8d00986ed4))
* **deps:** update gha-deps ([#795](https://github.com/defenseunicorns/uds-identity-config/issues/795)) ([07da6c1](https://github.com/defenseunicorns/uds-identity-config/commit/07da6c1303c0360c22f771bcd4605172ff475768))
* **deps:** update gha-deps ([#808](https://github.com/defenseunicorns/uds-identity-config/issues/808)) ([8eca34d](https://github.com/defenseunicorns/uds-identity-config/commit/8eca34d10963cb81c351a53aee589cd87757c302))
* **deps:** update gha-deps to v20.4.0 ([#787](https://github.com/defenseunicorns/uds-identity-config/issues/787)) ([137827b](https://github.com/defenseunicorns/uds-identity-config/commit/137827b2c15f3f5c3f0d23cf481413b9fea11ad1))
* **deps:** update gha-deps to v20.4.1 ([#790](https://github.com/defenseunicorns/uds-identity-config/issues/790)) ([0576273](https://github.com/defenseunicorns/uds-identity-config/commit/05762732fea3c0fa20a15740104018515cff8911))
* **deps:** update plugin-deps to v5.22.0 ([#807](https://github.com/defenseunicorns/uds-identity-config/issues/807)) ([688a837](https://github.com/defenseunicorns/uds-identity-config/commit/688a83794437cdb5989525b01aac23dda8d02ffd))

## [0.23.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.22.1...v0.23.0) (2026-01-22)


### Features

* keycloak logout confirmation additional testing ([#768](https://github.com/defenseunicorns/uds-identity-config/issues/768)) ([8763876](https://github.com/defenseunicorns/uds-identity-config/commit/876387623820e06b1e7a731d8ab17d458314a5d2))


### Bug Fixes

* **deps:** update plugin-deps to v26.5.1 ([#771](https://github.com/defenseunicorns/uds-identity-config/issues/771)) ([69cc136](https://github.com/defenseunicorns/uds-identity-config/commit/69cc1367007ef676d38042d0e9122ec6c59f8684))
* proceed with action message ([#773](https://github.com/defenseunicorns/uds-identity-config/issues/773)) ([3fcaf40](https://github.com/defenseunicorns/uds-identity-config/commit/3fcaf401a507366dd5e6b0cc1a6ac17bcf8a698b))


### Miscellaneous

* **deps:** update all dependencies ([#770](https://github.com/defenseunicorns/uds-identity-config/issues/770)) ([090b73d](https://github.com/defenseunicorns/uds-identity-config/commit/090b73d8d3420bc741531bc4554f0ecf115df122))
* **deps:** update dependency opentofu/opentofu to v1.11.4 ([#774](https://github.com/defenseunicorns/uds-identity-config/issues/774)) ([192c810](https://github.com/defenseunicorns/uds-identity-config/commit/192c8103d8948a3c2e8aea54daff71664b558066))
* **deps:** update dependency prettier to v3.8.1 ([#775](https://github.com/defenseunicorns/uds-identity-config/issues/775)) ([8aa922c](https://github.com/defenseunicorns/uds-identity-config/commit/8aa922cbcc6a2037737a155d268efb2e1b24f8a4))
* **deps:** update gha-deps ([#769](https://github.com/defenseunicorns/uds-identity-config/issues/769)) ([4226a13](https://github.com/defenseunicorns/uds-identity-config/commit/4226a135fe635899b3900f6dc0a8d4da11e3806a))
* **deps:** update gha-deps ([#776](https://github.com/defenseunicorns/uds-identity-config/issues/776)) ([e736629](https://github.com/defenseunicorns/uds-identity-config/commit/e736629eb34dffbcb0def47805e99db75e6fc2a8))

## [0.22.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.22.0...v0.22.1) (2026-01-12)


### Bug Fixes

* **deps:** update plugin-deps to v26.5.0 ([#757](https://github.com/defenseunicorns/uds-identity-config/issues/757)) ([ef647d8](https://github.com/defenseunicorns/uds-identity-config/commit/ef647d80673fc77be54f5bc8451e60962afe75c9))


### Miscellaneous

* add lula mapping ([#753](https://github.com/defenseunicorns/uds-identity-config/issues/753)) ([d0200fe](https://github.com/defenseunicorns/uds-identity-config/commit/d0200fe2d9ad9ae5862b596ce2d8350052eb755a))
* add lula mapping ([#754](https://github.com/defenseunicorns/uds-identity-config/issues/754)) ([9e6420a](https://github.com/defenseunicorns/uds-identity-config/commit/9e6420aced158d539fa07d007367af43aab4f9b3))
* **deps:** update actions/checkout digest to 0c366fd ([#763](https://github.com/defenseunicorns/uds-identity-config/issues/763)) ([0649d16](https://github.com/defenseunicorns/uds-identity-config/commit/0649d16f2707d98156b35a1a1ee6307fcaed2ccc))
* **deps:** update all dependencies ([#752](https://github.com/defenseunicorns/uds-identity-config/issues/752)) ([71d9eb5](https://github.com/defenseunicorns/uds-identity-config/commit/71d9eb5dc3dd56fc62cbb9b6abed95d7b7098919))
* **deps:** update dependency cypress to v15.8.2 ([#759](https://github.com/defenseunicorns/uds-identity-config/issues/759)) ([3538f2c](https://github.com/defenseunicorns/uds-identity-config/commit/3538f2c416b37bacefc119dde5ae7b992a4da87d))
* **deps:** update dependency defenseunicorns/lula to v0.9.1 ([#758](https://github.com/defenseunicorns/uds-identity-config/issues/758)) ([523d930](https://github.com/defenseunicorns/uds-identity-config/commit/523d930f5ab2afbcf7f5b19cdd745f9f79039c0e))
* **deps:** update dependency defenseunicorns/uds-cli to v0.27.21 ([#760](https://github.com/defenseunicorns/uds-identity-config/issues/760)) ([e9efb69](https://github.com/defenseunicorns/uds-identity-config/commit/e9efb69a380fc414151e7085c281b004af496e55))
* **deps:** update dependency defenseunicorns/uds-common to v1.22.1 ([#756](https://github.com/defenseunicorns/uds-identity-config/issues/756)) ([d2b0f35](https://github.com/defenseunicorns/uds-identity-config/commit/d2b0f357b43e0c626843d1babe4861f74ceee6c7))
* **deps:** update dependency zarf-dev/zarf to v0.69.0 ([#762](https://github.com/defenseunicorns/uds-identity-config/issues/762)) ([0f72761](https://github.com/defenseunicorns/uds-identity-config/commit/0f727615e1d54fba23940661ea4ce8fb9e86c359))
* **deps:** update gha-deps ([#749](https://github.com/defenseunicorns/uds-identity-config/issues/749)) ([89e712e](https://github.com/defenseunicorns/uds-identity-config/commit/89e712e4b7c63c544e181360c6b82651327de2b1))
* **deps:** update gha-deps ([#751](https://github.com/defenseunicorns/uds-identity-config/issues/751)) ([0cafa7c](https://github.com/defenseunicorns/uds-identity-config/commit/0cafa7c55bea18cfff131d5034c0588bdf4c2ea6))
* **deps:** update gha-deps ([#755](https://github.com/defenseunicorns/uds-identity-config/issues/755)) ([f479046](https://github.com/defenseunicorns/uds-identity-config/commit/f479046b5c72084010f301c2fe426b2ce354858b))
* **deps:** update gha-deps ([#761](https://github.com/defenseunicorns/uds-identity-config/issues/761)) ([6bd7edf](https://github.com/defenseunicorns/uds-identity-config/commit/6bd7edfee068a4ffed4b51af7c424dd4f2495f3f))

## [0.22.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.21.0...v0.22.0) (2025-12-12)


### Bug Fixes

* **deps:** update plugin-deps to v26.4.7 ([#733](https://github.com/defenseunicorns/uds-identity-config/issues/733)) ([038b65c](https://github.com/defenseunicorns/uds-identity-config/commit/038b65c5e48c69d1a32ac9c31c710e03c145c81d))
* updated passkey credential screens ([#740](https://github.com/defenseunicorns/uds-identity-config/issues/740)) ([5e1e5cb](https://github.com/defenseunicorns/uds-identity-config/commit/5e1e5cb872f2231ef106e3b94c1a3d14c73a5e5e))


### Miscellaneous

* add broken link checker for docs ([#735](https://github.com/defenseunicorns/uds-identity-config/issues/735)) ([0ac6121](https://github.com/defenseunicorns/uds-identity-config/commit/0ac612167c8120f1c2eeb14f0318166a706b301c))
* **deps:** update all dependencies ([#734](https://github.com/defenseunicorns/uds-identity-config/issues/734)) ([c795eac](https://github.com/defenseunicorns/uds-identity-config/commit/c795eac48e8dfd6bd962035958ea9997007e0359))
* **deps:** update dependency defenseunicorns/uds-common to v1.21.5 ([#742](https://github.com/defenseunicorns/uds-identity-config/issues/742)) ([7839114](https://github.com/defenseunicorns/uds-identity-config/commit/7839114b918af2bb27e2c30e3699b9ef5d20367f))
* **deps:** update dependency zarf-dev/zarf to v0.67.0 ([#739](https://github.com/defenseunicorns/uds-identity-config/issues/739)) ([75731f4](https://github.com/defenseunicorns/uds-identity-config/commit/75731f4990c140549f328322f722bd6dc1db3161))
* **deps:** update gha-deps ([#736](https://github.com/defenseunicorns/uds-identity-config/issues/736)) ([dcd57e1](https://github.com/defenseunicorns/uds-identity-config/commit/dcd57e1d966719a1ab2bfd33c7167c6a775d5c6b))
* **deps:** update gha-deps ([#741](https://github.com/defenseunicorns/uds-identity-config/issues/741)) ([4ab83eb](https://github.com/defenseunicorns/uds-identity-config/commit/4ab83ebfe072fb7fc6de64c13c361298cdfd7ac2))
* **deps:** update gha-deps ([#743](https://github.com/defenseunicorns/uds-identity-config/issues/743)) ([d36d0cf](https://github.com/defenseunicorns/uds-identity-config/commit/d36d0cfb0ab8dfd5399d360636848c36549fdfcf))
* **deps:** update gha-deps ([#744](https://github.com/defenseunicorns/uds-identity-config/issues/744)) ([7f0e3d4](https://github.com/defenseunicorns/uds-identity-config/commit/7f0e3d435e3bdeb069de52ac3172e00a22aa6428))
* **deps:** update gha-deps to v20.2.0 ([#738](https://github.com/defenseunicorns/uds-identity-config/issues/738)) ([d4a4413](https://github.com/defenseunicorns/uds-identity-config/commit/d4a4413acc3802806429e25f6be17e5216db99e5))
* release 0.22.0 ([#747](https://github.com/defenseunicorns/uds-identity-config/issues/747)) ([a091652](https://github.com/defenseunicorns/uds-identity-config/commit/a0916520a164157427a9c95cb89172a4e1bbcce3))

## [0.21.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.20.0...v0.21.0) (2025-12-01)


### Features

* configurable uds hardening ([#725](https://github.com/defenseunicorns/uds-identity-config/issues/725)) ([2470571](https://github.com/defenseunicorns/uds-identity-config/commit/247057157c0aa2c245ae27700e420859c2c828f7))
* configurable username in user self-registration ([#714](https://github.com/defenseunicorns/uds-identity-config/issues/714)) ([0c16bf1](https://github.com/defenseunicorns/uds-identity-config/commit/0c16bf173bc4fd55872843169aa2499929b67b66))
* expose temporary lockouts and document ([#723](https://github.com/defenseunicorns/uds-identity-config/issues/723)) ([92a597c](https://github.com/defenseunicorns/uds-identity-config/commit/92a597c047e675e36fc31ef709315947f37d6bc3))
* group protection for service accounts ([#715](https://github.com/defenseunicorns/uds-identity-config/issues/715)) ([0fd8b5f](https://github.com/defenseunicorns/uds-identity-config/commit/0fd8b5f0a5727021bdd6e6cd874fbc7cec04ca81))
* new saml mapper for aws sp ([#720](https://github.com/defenseunicorns/uds-identity-config/issues/720)) ([ce1a305](https://github.com/defenseunicorns/uds-identity-config/commit/ce1a3052241b8769f2876de58a6118606f43eaca))
* pre-filling user registration with CAC information ([#707](https://github.com/defenseunicorns/uds-identity-config/issues/707)) ([fe6c23a](https://github.com/defenseunicorns/uds-identity-config/commit/fe6c23a5119592eb533c9a6901282782c6795248))


### Bug Fixes

* **deps:** update plugin-deps to v26.4.5 ([#712](https://github.com/defenseunicorns/uds-identity-config/issues/712)) ([aaa29ed](https://github.com/defenseunicorns/uds-identity-config/commit/aaa29ed7107252b782f54ed32781938ba65416b8))
* **deps:** update plugin-deps to v26.4.6 ([#731](https://github.com/defenseunicorns/uds-identity-config/issues/731)) ([a8dcc96](https://github.com/defenseunicorns/uds-identity-config/commit/a8dcc964b3bceef60ebb3305732ec53ea536d9c7))


### Miscellaneous

* **deps:** update actions/checkout action to v5.0.1 ([#724](https://github.com/defenseunicorns/uds-identity-config/issues/724)) ([5c98cd6](https://github.com/defenseunicorns/uds-identity-config/commit/5c98cd64629dea8db52fd551a20e8bb7144c049d))
* **deps:** update actions/checkout digest to c2d88d3 ([#730](https://github.com/defenseunicorns/uds-identity-config/issues/730)) ([8b534a2](https://github.com/defenseunicorns/uds-identity-config/commit/8b534a20e4ed6649f47a82562e462c4403a38bc8))
* **deps:** update dependency cypress to v15.7.0 ([#728](https://github.com/defenseunicorns/uds-identity-config/issues/728)) ([a7bd509](https://github.com/defenseunicorns/uds-identity-config/commit/a7bd5097f583e6ac7d6eabbe1f09e3ea0824ecdd))
* **deps:** update dependency org.apache.maven.plugins:maven-jar-plugin to v3.5.0 ([#718](https://github.com/defenseunicorns/uds-identity-config/issues/718)) ([e963ae9](https://github.com/defenseunicorns/uds-identity-config/commit/e963ae9a1973225b98e59a697df26c79cd0434f4))
* **deps:** update dependency prettier to v3.7.3 ([#732](https://github.com/defenseunicorns/uds-identity-config/issues/732)) ([20dea19](https://github.com/defenseunicorns/uds-identity-config/commit/20dea19ed8a9e6b70cc722ce446c1324c78903d5))
* **deps:** update dependency zarf-dev/zarf to v0.66.0 ([#716](https://github.com/defenseunicorns/uds-identity-config/issues/716)) ([788bb3c](https://github.com/defenseunicorns/uds-identity-config/commit/788bb3c4ab620f0b0b85b9af39f16e05d96f739a))
* **deps:** update gha-deps ([#717](https://github.com/defenseunicorns/uds-identity-config/issues/717)) ([fdc2d53](https://github.com/defenseunicorns/uds-identity-config/commit/fdc2d53215e4de74c732b25aec8668d6c9ec2fec))
* **deps:** update gha-deps ([#729](https://github.com/defenseunicorns/uds-identity-config/issues/729)) ([c553597](https://github.com/defenseunicorns/uds-identity-config/commit/c5535977ce2450daf2d6246f40b0d55d97252163))
* switch to airgap uds-k3d ([#727](https://github.com/defenseunicorns/uds-identity-config/issues/727)) ([bcc7c52](https://github.com/defenseunicorns/uds-identity-config/commit/bcc7c52b90f7a892b49f04ff593799c03463ba08))

## [0.20.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.19.1...v0.20.0) (2025-11-07)


### Features

* cac registration moved to the top of the login page ([#699](https://github.com/defenseunicorns/uds-identity-config/issues/699)) ([b8dcd02](https://github.com/defenseunicorns/uds-identity-config/commit/b8dcd02bc11ab8420c6a86bde05701331efebcda))
* conditional access request notes ([#704](https://github.com/defenseunicorns/uds-identity-config/issues/704)) ([6ac1c81](https://github.com/defenseunicorns/uds-identity-config/commit/6ac1c817c18985767e9a5d3b2f3f72e50cbb30ad))


### Bug Fixes

* add oidc group membership mapper ([#692](https://github.com/defenseunicorns/uds-identity-config/issues/692)) ([4758be8](https://github.com/defenseunicorns/uds-identity-config/commit/4758be8101cbb8a68b54a32dbdfc85be4cc050f8))
* **deps:** update plugin-deps to v26.4.2 ([#680](https://github.com/defenseunicorns/uds-identity-config/issues/680)) ([d4e4e4f](https://github.com/defenseunicorns/uds-identity-config/commit/d4e4e4fc36f619364a302bf73ea4818ecfc17a09))
* **deps:** update plugin-deps to v26.4.4 ([#706](https://github.com/defenseunicorns/uds-identity-config/issues/706)) ([bc3efe2](https://github.com/defenseunicorns/uds-identity-config/commit/bc3efe2c04113112de0dd2e72a41dacdac60047a))
* group authenticator doesn't count towards failure attempts ([#702](https://github.com/defenseunicorns/uds-identity-config/issues/702)) ([aa57602](https://github.com/defenseunicorns/uds-identity-config/commit/aa5760264984c8c089da17c3d02fe2cef27b5fe2))
* remove hardcoded claim mapper ([#703](https://github.com/defenseunicorns/uds-identity-config/issues/703)) ([d6477e2](https://github.com/defenseunicorns/uds-identity-config/commit/d6477e2a83717a33ead57696359631b959ea3930))
* use newer release-please-action ([#695](https://github.com/defenseunicorns/uds-identity-config/issues/695)) ([357a630](https://github.com/defenseunicorns/uds-identity-config/commit/357a630fc186d42bcf8391ed8287ceb827db5f9c))


### Miscellaneous

* **config:** migrate config renovate.json ([#693](https://github.com/defenseunicorns/uds-identity-config/issues/693)) ([e181b79](https://github.com/defenseunicorns/uds-identity-config/commit/e181b7998bb12640fb105ebdecee52e6033fec05))
* **deps:** update all dependencies ([#684](https://github.com/defenseunicorns/uds-identity-config/issues/684)) ([5c321e0](https://github.com/defenseunicorns/uds-identity-config/commit/5c321e09e10d8106aab0025a8299bcce0e598ded))
* **deps:** update all dependencies ([#687](https://github.com/defenseunicorns/uds-identity-config/issues/687)) ([08ff36c](https://github.com/defenseunicorns/uds-identity-config/commit/08ff36c8cc3733190a1062c52fffd4cd539e2983))
* **deps:** update dependency defenseunicorns/uds-common to v1.21.1 ([#686](https://github.com/defenseunicorns/uds-identity-config/issues/686)) ([d2c1850](https://github.com/defenseunicorns/uds-identity-config/commit/d2c18507b9a91c2da0a91794eec5fe7ab559f51d))
* **deps:** update dependency defenseunicorns/uds-common to v1.21.3 ([#701](https://github.com/defenseunicorns/uds-identity-config/issues/701)) ([44ad41a](https://github.com/defenseunicorns/uds-identity-config/commit/44ad41a46778d2272005a1db0ff321abf05b9865))
* **deps:** update dependency opentofu/opentofu to v1.10.7 ([#705](https://github.com/defenseunicorns/uds-identity-config/issues/705)) ([ddb3946](https://github.com/defenseunicorns/uds-identity-config/commit/ddb394620d99f7f45e970fe35e1fe17c42ed1c38))
* **deps:** update gha-deps ([#696](https://github.com/defenseunicorns/uds-identity-config/issues/696)) ([262170c](https://github.com/defenseunicorns/uds-identity-config/commit/262170cc17de3869e163b749a998b7fe3e0dfe40))
* renovate unlimited PRs and case on group name ([#694](https://github.com/defenseunicorns/uds-identity-config/issues/694)) ([37a6ed6](https://github.com/defenseunicorns/uds-identity-config/commit/37a6ed69da4535d561e47ae0fb454fd4a68a2ce2))

## [0.19.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.19.0...v0.19.1) (2025-10-21)


### Bug Fixes

* **deps:** update plugin-deps to v26.4.1 ([#673](https://github.com/defenseunicorns/uds-identity-config/issues/673)) ([25a7283](https://github.com/defenseunicorns/uds-identity-config/commit/25a7283fe7b1a01dd2fb09dacbfaaa92edc5fe2a))
* logic to display 'or sign in with' ([#666](https://github.com/defenseunicorns/uds-identity-config/issues/666)) ([2fca2cc](https://github.com/defenseunicorns/uds-identity-config/commit/2fca2cc392ee4036e4d6e9f2e5f470d77c346307))


### Miscellaneous

* add compliance mapping ([#665](https://github.com/defenseunicorns/uds-identity-config/issues/665)) ([7493a52](https://github.com/defenseunicorns/uds-identity-config/commit/7493a52268040885f8a05b6819bba087460a251c))
* **deps:** update all dependencies ([#671](https://github.com/defenseunicorns/uds-identity-config/issues/671)) ([1446f8b](https://github.com/defenseunicorns/uds-identity-config/commit/1446f8b2bf6637d1dd9cfae3dceba3cc8db53870))
* **deps:** update gha-deps ([#667](https://github.com/defenseunicorns/uds-identity-config/issues/667)) ([a4c1dd7](https://github.com/defenseunicorns/uds-identity-config/commit/a4c1dd74ec6c34157bef4ad67d0167d0bc28cd3d))
* fix mapping placement ([#679](https://github.com/defenseunicorns/uds-identity-config/issues/679)) ([2edc25b](https://github.com/defenseunicorns/uds-identity-config/commit/2edc25b48c80a721e276df03abaefc4630cf4cde))
* uds-compliance-66 ([#664](https://github.com/defenseunicorns/uds-identity-config/issues/664)) ([d15ff75](https://github.com/defenseunicorns/uds-identity-config/commit/d15ff756a35133a04f7692aacbdff758f293ca83))

## [0.19.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.18.0...v0.19.0) (2025-10-14)


### ⚠ BREAKING CHANGES

* Keycloak 26.4.0 introduced a breaking chance in the Realm Permission model by enforcing additional `view-system` permissions in the `realm-management` Client. Check https://uds.defenseunicorns.com/reference/uds-core/idam/upgrading-versions/ for further details on the upgrade procedure.

### Features

* always log groups in Admin Events related to users ([#652](https://github.com/defenseunicorns/uds-identity-config/issues/652)) ([1f4463a](https://github.com/defenseunicorns/uds-identity-config/commit/1f4463ae82c1aac47d0fac99f07d3c36af32a21a))


### Bug Fixes

* **deps:** update plugin-deps to v26.4.0 ([#641](https://github.com/defenseunicorns/uds-identity-config/issues/641)) ([5a27942](https://github.com/defenseunicorns/uds-identity-config/commit/5a27942ff9acf8c67c92801a78635c56fb4a93ae))
* view-system role fix for tofu (https://github.com/defenseunicorns/uds-identity-config/pull/663) ([e14007c](https://github.com/defenseunicorns/uds-identity-config/commit/e14007c171870725f77210801fc70696575e63a2))


### Miscellaneous

* add lula compliance mapping ([#657](https://github.com/defenseunicorns/uds-identity-config/issues/657)) ([eb5d57a](https://github.com/defenseunicorns/uds-identity-config/commit/eb5d57a0b025de2292efc4e0a1207038acd98646))
* add mapping ([#654](https://github.com/defenseunicorns/uds-identity-config/issues/654)) ([658340b](https://github.com/defenseunicorns/uds-identity-config/commit/658340b2c196eed15ee0ff75772e700cfd9fdfcc))
* convert realm.json to realm.json5 to support comments ([#651](https://github.com/defenseunicorns/uds-identity-config/issues/651)) ([848aa04](https://github.com/defenseunicorns/uds-identity-config/commit/848aa04015b4269d70225e668e8f50d5bdd7e8c9))
* **deps:** update all dependencies ([#650](https://github.com/defenseunicorns/uds-identity-config/issues/650)) ([95dfc8e](https://github.com/defenseunicorns/uds-identity-config/commit/95dfc8ebeaa7e54381fc51ee274f1826df85c344))
* **deps:** update dependency @commitlint/cli to v20.1.0 ([#640](https://github.com/defenseunicorns/uds-identity-config/issues/640)) ([0ee83b6](https://github.com/defenseunicorns/uds-identity-config/commit/0ee83b67dbd2b2b145e3f32400dda13a9104178d))
* **deps:** update dependency typescript to v5.9.3 ([#643](https://github.com/defenseunicorns/uds-identity-config/issues/643)) ([d856590](https://github.com/defenseunicorns/uds-identity-config/commit/d856590f1a9040ddd083fbbec66866e6185fb12f))
* **deps:** update gha-deps ([#653](https://github.com/defenseunicorns/uds-identity-config/issues/653)) ([39c1228](https://github.com/defenseunicorns/uds-identity-config/commit/39c12286c0b4c66521ac347a4b0d309367b55feb))
* **deps:** update gha-deps ([#658](https://github.com/defenseunicorns/uds-identity-config/issues/658)) ([857d68c](https://github.com/defenseunicorns/uds-identity-config/commit/857d68c7173c8acc4062a3f9b91ca6c82659cbd1))
* update docs reference to realm.json5 file ([#655](https://github.com/defenseunicorns/uds-identity-config/issues/655)) ([df1b0f3](https://github.com/defenseunicorns/uds-identity-config/commit/df1b0f3ca18a4477c3abc41001df1a5f4002fb0f))

## [0.18.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.17.0...v0.18.0) (2025-09-30)


### Features

* always tests against UDS Core main ([#614](https://github.com/defenseunicorns/uds-identity-config/issues/614)) ([b6b2e24](https://github.com/defenseunicorns/uds-identity-config/commit/b6b2e24b11cd0d09aca9943eaee59cafccb70692))


### Bug Fixes

* **deps:** update plugin-deps ([#624](https://github.com/defenseunicorns/uds-identity-config/issues/624)) ([776ce3a](https://github.com/defenseunicorns/uds-identity-config/commit/776ce3a3dfa70e0bc929e3143b83fe8bcdcef078))
* **deps:** update plugin-deps to v26.3.5 ([#634](https://github.com/defenseunicorns/uds-identity-config/issues/634)) ([dfaa33f](https://github.com/defenseunicorns/uds-identity-config/commit/dfaa33f955e027c4e372ea2b3f39b97cd1289931))
* disable self-registration at the Realm level ([#627](https://github.com/defenseunicorns/uds-identity-config/issues/627)) ([c874c3d](https://github.com/defenseunicorns/uds-identity-config/commit/c874c3da47dac7e8775391aa13887389848723cb))
* hide the 'Or sign in with' in social login block when password login is disabled ([#621](https://github.com/defenseunicorns/uds-identity-config/issues/621)) ([09d08d4](https://github.com/defenseunicorns/uds-identity-config/commit/09d08d498f1ec84c63fbcd24398ddcf3d17b77a0))


### Miscellaneous

* **deps:** update all dependencies ([#613](https://github.com/defenseunicorns/uds-identity-config/issues/613)) ([cd0d803](https://github.com/defenseunicorns/uds-identity-config/commit/cd0d8032ff24e09b3cda41633622319f27a674bf))
* **deps:** update all dependencies ([#616](https://github.com/defenseunicorns/uds-identity-config/issues/616)) ([a7b3c3c](https://github.com/defenseunicorns/uds-identity-config/commit/a7b3c3cd362cc8696c9c553fb208b0e83c7181e4))
* **deps:** update all dependencies ([#619](https://github.com/defenseunicorns/uds-identity-config/issues/619)) ([95d19e8](https://github.com/defenseunicorns/uds-identity-config/commit/95d19e805ee68780f7ca17803166dc36ed04fb1a))
* **deps:** update all dependencies ([#630](https://github.com/defenseunicorns/uds-identity-config/issues/630)) ([3607289](https://github.com/defenseunicorns/uds-identity-config/commit/3607289436f82f978df263ddb8c7f58a57ade608))
* **deps:** update dependency cross-env to v10.1.0 ([#639](https://github.com/defenseunicorns/uds-identity-config/issues/639)) ([76c5ada](https://github.com/defenseunicorns/uds-identity-config/commit/76c5adaa2d8df71ca21e9fa2f437df1817ddc21c))
* **deps:** update dependency cypress to v15.3.0 ([#633](https://github.com/defenseunicorns/uds-identity-config/issues/633)) ([e79353e](https://github.com/defenseunicorns/uds-identity-config/commit/e79353ebcd220684910e575f0e155f5e6a394ad2))
* **deps:** update dependency defenseunicorns/lula to v0.5.0 ([#638](https://github.com/defenseunicorns/uds-identity-config/issues/638)) ([b1c66cb](https://github.com/defenseunicorns/uds-identity-config/commit/b1c66cb1ca0303661d190da74f43029901ee0a66))
* **deps:** update dependency defenseunicorns/uds-common to v1.20.1 ([#623](https://github.com/defenseunicorns/uds-identity-config/issues/623)) ([54ede8a](https://github.com/defenseunicorns/uds-identity-config/commit/54ede8a3ae77538e819c5a4f87b97ce85f8de31c))
* **deps:** update dependency defenseunicorns/uds-common to v1.20.2 ([#628](https://github.com/defenseunicorns/uds-identity-config/issues/628)) ([ddeef48](https://github.com/defenseunicorns/uds-identity-config/commit/ddeef48738711b4fd9fbff7127147710b97e90bf))
* **deps:** update gha-deps ([#603](https://github.com/defenseunicorns/uds-identity-config/issues/603)) ([d7b8c14](https://github.com/defenseunicorns/uds-identity-config/commit/d7b8c1409a127982fa0c4b7fc439142dca0fa5fe))
* **deps:** update gha-deps ([#617](https://github.com/defenseunicorns/uds-identity-config/issues/617)) ([42076c7](https://github.com/defenseunicorns/uds-identity-config/commit/42076c7fa8ed649507e72e22d5b73edef23244b9))
* lula workflow ([#632](https://github.com/defenseunicorns/uds-identity-config/issues/632)) ([4ab1253](https://github.com/defenseunicorns/uds-identity-config/commit/4ab12532ea3d32fc63b06c50f03aff965bed3967))

## [0.17.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.16.3...v0.17.0) (2025-09-02)


### Features

* keycloak tofu client implementation ([#595](https://github.com/defenseunicorns/uds-identity-config/issues/595)) ([ea8a381](https://github.com/defenseunicorns/uds-identity-config/commit/ea8a38131895b923bde84cf4b8d33ee690a634b8))
* limit the number of concurrent sessions ([#591](https://github.com/defenseunicorns/uds-identity-config/issues/591)) ([07be3d8](https://github.com/defenseunicorns/uds-identity-config/commit/07be3d80a602e0adcab2557a9e79429342b0ac64))


### Bug Fixes

* bump username length maximum ([#601](https://github.com/defenseunicorns/uds-identity-config/issues/601)) ([ff65cad](https://github.com/defenseunicorns/uds-identity-config/commit/ff65cad35b364461f687005b4620066d5a285919))
* **deps:** update plugin-deps to v26.3.3 ([#596](https://github.com/defenseunicorns/uds-identity-config/issues/596)) ([6de068f](https://github.com/defenseunicorns/uds-identity-config/commit/6de068fa669204019b2b999f8872a2e7747e84c8))
* docs link ([#599](https://github.com/defenseunicorns/uds-identity-config/issues/599)) ([08ec1fc](https://github.com/defenseunicorns/uds-identity-config/commit/08ec1fc95d98d10f823d509a486b2afaa4ccbcfc))


### Miscellaneous

* **deps:** update actions/setup-java action to v5 ([#598](https://github.com/defenseunicorns/uds-identity-config/issues/598)) ([55ac0a9](https://github.com/defenseunicorns/uds-identity-config/commit/55ac0a963a1f571e8f614a87cb1d39fe83172cd7))
* **deps:** update all dependencies ([#597](https://github.com/defenseunicorns/uds-identity-config/issues/597)) ([684b273](https://github.com/defenseunicorns/uds-identity-config/commit/684b27341d878f9829f0691f1704a8a1d57bed04))
* **deps:** update dependency defenseunicorns/uds-core to v0.50.0 ([#592](https://github.com/defenseunicorns/uds-identity-config/issues/592)) ([2f27c46](https://github.com/defenseunicorns/uds-identity-config/commit/2f27c464bcaf2bbb57a816d70bbd18310f4a8ed7))


### Documentation

* fix link for auth flows ([#602](https://github.com/defenseunicorns/uds-identity-config/issues/602)) ([8c01c99](https://github.com/defenseunicorns/uds-identity-config/commit/8c01c99ac56884f7f19656611046c2affd809f70))

## [0.16.3](https://github.com/defenseunicorns/uds-identity-config/compare/v0.16.2...v0.16.3) (2025-08-18)


### Bug Fixes

* pin actions, use common setup ([#590](https://github.com/defenseunicorns/uds-identity-config/issues/590)) ([d9c4afa](https://github.com/defenseunicorns/uds-identity-config/commit/d9c4afa3390da9c54433374363452278508acf77))
* update login banner ([#580](https://github.com/defenseunicorns/uds-identity-config/issues/580)) ([327ed8b](https://github.com/defenseunicorns/uds-identity-config/commit/327ed8b5df9bfa61c557948e7f19936ac63f3baa))


### Miscellaneous

* **deps:** update all dependencies ([#571](https://github.com/defenseunicorns/uds-identity-config/issues/571)) ([a2bd630](https://github.com/defenseunicorns/uds-identity-config/commit/a2bd630ee7d4d4f7537bf12a243332b9fd55057a))
* **deps:** update all dependencies ([#576](https://github.com/defenseunicorns/uds-identity-config/issues/576)) ([039137b](https://github.com/defenseunicorns/uds-identity-config/commit/039137bbe432435fe7bdcb25948e8a1de981ca04))
* **deps:** update dependency defenseunicorns/uds-core to v0.48.0 ([#570](https://github.com/defenseunicorns/uds-identity-config/issues/570)) ([9e1cb71](https://github.com/defenseunicorns/uds-identity-config/commit/9e1cb71024fad3823c1760889a180a1b1effef09))
* **deps:** update dependency defenseunicorns/uds-core to v0.49.0 ([#579](https://github.com/defenseunicorns/uds-identity-config/issues/579)) ([a9a9955](https://github.com/defenseunicorns/uds-identity-config/commit/a9a99556b92a08a72f4a7300472429053dceb616))
* **deps:** update dependency node to v22 ([#572](https://github.com/defenseunicorns/uds-identity-config/issues/572)) ([6519d04](https://github.com/defenseunicorns/uds-identity-config/commit/6519d046cb3ba55c99a26bade7bc9191935640df))
* **deps:** update dependency typescript to v5.9.2 ([#565](https://github.com/defenseunicorns/uds-identity-config/issues/565)) ([26c421d](https://github.com/defenseunicorns/uds-identity-config/commit/26c421defee6511e7ef8f35637521e1f904f358c))
* **deps:** update docker/login-action action to v3.5.0 ([#567](https://github.com/defenseunicorns/uds-identity-config/issues/567)) ([eb5450d](https://github.com/defenseunicorns/uds-identity-config/commit/eb5450d42ae74bd0486efac92d95eef8c3e95fef))
* **deps:** update gha-deps ([#573](https://github.com/defenseunicorns/uds-identity-config/issues/573)) ([ec952a3](https://github.com/defenseunicorns/uds-identity-config/commit/ec952a38b8c021979bfeb8f57b3ef618642968b1))
* **docs:** fix broken link to EventListenerProvider ([#569](https://github.com/defenseunicorns/uds-identity-config/issues/569)) ([98f2dff](https://github.com/defenseunicorns/uds-identity-config/commit/98f2dffd3af8b3dece04dda866c6af71fbb55fe6))
* **docs:** fix broken link to image customizations ([#568](https://github.com/defenseunicorns/uds-identity-config/issues/568)) ([dc16520](https://github.com/defenseunicorns/uds-identity-config/commit/dc165208d3f5860bbe96b87718f3a406fc92caac))
* remove grafana group auth task ([#577](https://github.com/defenseunicorns/uds-identity-config/issues/577)) ([28224ae](https://github.com/defenseunicorns/uds-identity-config/commit/28224ae89bf011786a37e7f9a6731a832675a170))

## [0.16.2](https://github.com/defenseunicorns/uds-identity-config/compare/v0.16.1...v0.16.2) (2025-07-31)


### Bug Fixes

* **deps:** update plugin-deps to v26.3.2 ([#559](https://github.com/defenseunicorns/uds-identity-config/issues/559)) ([65aa01f](https://github.com/defenseunicorns/uds-identity-config/commit/65aa01fbde61b60600c45c5e7c9147f72960ae81))


### Miscellaneous

* **deps:** update all dependencies ([#560](https://github.com/defenseunicorns/uds-identity-config/issues/560)) ([dddd396](https://github.com/defenseunicorns/uds-identity-config/commit/dddd396e91efa8378c9fcd65843d3cb92de5ebdd))
* **deps:** update all dependencies ([#562](https://github.com/defenseunicorns/uds-identity-config/issues/562)) ([938cd65](https://github.com/defenseunicorns/uds-identity-config/commit/938cd657c018654a9fd5b85bc1fc4a0a89643d6c))
* **deps:** update dependency defenseunicorns/uds-core to v0.47.0 ([#557](https://github.com/defenseunicorns/uds-identity-config/issues/557)) ([d04d6db](https://github.com/defenseunicorns/uds-identity-config/commit/d04d6db3a4bfd8cf60ecc5ae6bc94016c83f2761))
* **deps:** update gha-deps to v0.27.10 ([#563](https://github.com/defenseunicorns/uds-identity-config/issues/563)) ([9058860](https://github.com/defenseunicorns/uds-identity-config/commit/9058860ff3a78c4c4d5f183211deb0e01ddc5f53))

## [0.16.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.16.0...v0.16.1) (2025-07-21)


### Bug Fixes

* task naming ([#553](https://github.com/defenseunicorns/uds-identity-config/issues/553)) ([d92edcf](https://github.com/defenseunicorns/uds-identity-config/commit/d92edcff4d78d3f0663cd2a30f93ac719c85da82))

## [0.16.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.15.2...v0.16.0) (2025-07-21)


### Features

* aws alb support ([#541](https://github.com/defenseunicorns/uds-identity-config/issues/541)) ([5f3fc0c](https://github.com/defenseunicorns/uds-identity-config/commit/5f3fc0c8f9c0524671892a70cff2b7d209c6c924))


### Bug Fixes

* **deps:** update plugin-deps ([#537](https://github.com/defenseunicorns/uds-identity-config/issues/537)) ([a85a1f9](https://github.com/defenseunicorns/uds-identity-config/commit/a85a1f98c0d69bcc8ec5e78addf0932b6cbd76cc))


### Miscellaneous

* **deps:** update all dependencies ([#542](https://github.com/defenseunicorns/uds-identity-config/issues/542)) ([6ef6bc7](https://github.com/defenseunicorns/uds-identity-config/commit/6ef6bc72ddb841329cdff581518d868829aeed26))
* **deps:** update dependency cypress to v14.5.2 ([#546](https://github.com/defenseunicorns/uds-identity-config/issues/546)) ([9507a0a](https://github.com/defenseunicorns/uds-identity-config/commit/9507a0a69dc37d26094a68f3d2e364e86b245d5b))
* **deps:** update gha-deps to v0.27.9 ([#543](https://github.com/defenseunicorns/uds-identity-config/issues/543)) ([05c2bca](https://github.com/defenseunicorns/uds-identity-config/commit/05c2bcaf3271b2899e1126149f0ace14b77c9077))

## [0.15.2](https://github.com/defenseunicorns/uds-identity-config/compare/v0.15.1...v0.15.2) (2025-07-03)


### Bug Fixes

* theming updates for mobile/desktop ([#533](https://github.com/defenseunicorns/uds-identity-config/issues/533)) ([8be09b2](https://github.com/defenseunicorns/uds-identity-config/commit/8be09b2088515c5f743af5cf5a5fc2acae151f52))


### Miscellaneous

* **deps:** update all dependencies ([#526](https://github.com/defenseunicorns/uds-identity-config/issues/526)) ([42f0a63](https://github.com/defenseunicorns/uds-identity-config/commit/42f0a631d92ec093633dd2003922713491471db1))
* **deps:** update all dependencies ([#535](https://github.com/defenseunicorns/uds-identity-config/issues/535)) ([228e107](https://github.com/defenseunicorns/uds-identity-config/commit/228e10775dbbf0d45aa32c793e3bb848d4896673))
* **deps:** update gha-deps to v0.27.8 ([#538](https://github.com/defenseunicorns/uds-identity-config/issues/538)) ([4a2004a](https://github.com/defenseunicorns/uds-identity-config/commit/4a2004aa63324cbdfc85622309d403d754502ad7))
* remove renovate-readiness, remove chainguard ref, break up integration test task ([#539](https://github.com/defenseunicorns/uds-identity-config/issues/539)) ([5e0201f](https://github.com/defenseunicorns/uds-identity-config/commit/5e0201f1cfa56fcf6587cba2be20bfa081dc6d28))

## [0.15.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.15.0...v0.15.1) (2025-06-27)


### Bug Fixes

* mobile responsiveness for kc theme ([#531](https://github.com/defenseunicorns/uds-identity-config/issues/531)) ([b614ebb](https://github.com/defenseunicorns/uds-identity-config/commit/b614ebb42db88e7f7955630d55d353d03c23eb4d))


### Miscellaneous

* add docs to release-please config ([#524](https://github.com/defenseunicorns/uds-identity-config/issues/524)) ([acda595](https://github.com/defenseunicorns/uds-identity-config/commit/acda59516b82b03caae2d01f34a4f5cfac910500))


### Documentation

* update t&c doc ([#523](https://github.com/defenseunicorns/uds-identity-config/issues/523)) ([f051503](https://github.com/defenseunicorns/uds-identity-config/commit/f051503ba7cbbdbe361ad67c9d4b5fc6f528c825))
* update theme documentation, add doc shim ([#527](https://github.com/defenseunicorns/uds-identity-config/issues/527)) ([beabe41](https://github.com/defenseunicorns/uds-identity-config/commit/beabe416ea5ddf65055d9f97e80fefa825a799d1))

## [0.15.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.14.1...v0.15.0) (2025-06-23)


### ⚠ BREAKING CHANGES

* The new Keycloak Theme provided by the UDS Identity config changes the template pages (and images it uses) in a non-compatible way. If you're using a forked version of the UDS Identity Config, you might want to either re-introduce your changes on top of the existing ones or completely replace the theme with your own.

### Features

* new Keycloak theme (https://github.com/defenseunicorns/uds-identity-config/pull/497) ([cd656f7](https://github.com/defenseunicorns/uds-identity-config/commit/cd656f753e984b92080ef34fc64bf5b252d98178))


### Bug Fixes

* **deps:** update plugin-deps to v26.2.5 ([#498](https://github.com/defenseunicorns/uds-identity-config/issues/498)) ([cbeff00](https://github.com/defenseunicorns/uds-identity-config/commit/cbeff0073781d69928df4244e0db5f155845fdbf))
* version in upgrade docs ([#499](https://github.com/defenseunicorns/uds-identity-config/issues/499)) ([69ff8b3](https://github.com/defenseunicorns/uds-identity-config/commit/69ff8b3c9ae19f6aa1d2f0482995229565a946eb))


### Miscellaneous

* **deps:** update all dependencies ([#490](https://github.com/defenseunicorns/uds-identity-config/issues/490)) ([d3b346f](https://github.com/defenseunicorns/uds-identity-config/commit/d3b346fe7f086c6ef703316fe4c408822dce325a))
* **deps:** update all dependencies ([#506](https://github.com/defenseunicorns/uds-identity-config/issues/506)) ([c9630c2](https://github.com/defenseunicorns/uds-identity-config/commit/c9630c24967f3770fb6803cc4d2b5de642a2587a))
* **deps:** update all dependencies ([#510](https://github.com/defenseunicorns/uds-identity-config/issues/510)) ([38b00aa](https://github.com/defenseunicorns/uds-identity-config/commit/38b00aa7e409f99facfd5e6ca6cc217cd69c5ee0))
* **deps:** update all dependencies ([#515](https://github.com/defenseunicorns/uds-identity-config/issues/515)) ([2202796](https://github.com/defenseunicorns/uds-identity-config/commit/2202796b112593544a0a799a0d02dc23f90bca56))
* **deps:** update dependency cypress to v14.4.1 ([#503](https://github.com/defenseunicorns/uds-identity-config/issues/503)) ([f014a1c](https://github.com/defenseunicorns/uds-identity-config/commit/f014a1cd1de4443a6480681ed9123c9b80874cc9))
* **deps:** update dependency defenseunicorns/uds-common to v1.16.2 ([#520](https://github.com/defenseunicorns/uds-identity-config/issues/520)) ([9139aac](https://github.com/defenseunicorns/uds-identity-config/commit/9139aaccd5268f667be267b36c2736c258b9ed82))
* **deps:** update dependency prettier to v3.6.0 ([#516](https://github.com/defenseunicorns/uds-identity-config/issues/516)) ([01a4a83](https://github.com/defenseunicorns/uds-identity-config/commit/01a4a83e8726f6ee935fc47d2313f7a1663d03f6))
* **deps:** update docker image ghcr.io/zarf-dev/packages/init to v0.55.6 ([#501](https://github.com/defenseunicorns/uds-identity-config/issues/501)) ([81c14ea](https://github.com/defenseunicorns/uds-identity-config/commit/81c14ea9abccdd94d9b7eb72bfa3813c4189e662))
* **deps:** update gha-deps ([#514](https://github.com/defenseunicorns/uds-identity-config/issues/514)) ([6bec032](https://github.com/defenseunicorns/uds-identity-config/commit/6bec0327627cd6796ff6bf29c34922e3a4332ef3))
* **deps:** update gha-deps to v0.27.6 ([#504](https://github.com/defenseunicorns/uds-identity-config/issues/504)) ([c821bd7](https://github.com/defenseunicorns/uds-identity-config/commit/c821bd7beae21bf9a46e5b8384c9106a637c21e8))
* **docs:** sanitize doc naming schemes ([#494](https://github.com/defenseunicorns/uds-identity-config/issues/494)) ([61061d4](https://github.com/defenseunicorns/uds-identity-config/commit/61061d40246c27d8c585b38be874e640e56caeaa))
* **docs:** value is a YAML sequence ([#512](https://github.com/defenseunicorns/uds-identity-config/issues/512)) ([f1cd32b](https://github.com/defenseunicorns/uds-identity-config/commit/f1cd32b6d710626f96a999c9224456899909b362))

## [0.14.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.14.0...v0.14.1) (2025-05-27)


### Bug Fixes

* **deps:** update plugin-deps to v26.2.4 ([#467](https://github.com/defenseunicorns/uds-identity-config/issues/467)) ([9e8f2c2](https://github.com/defenseunicorns/uds-identity-config/commit/9e8f2c2010a6d1d63c0f939976ba16854bef2f94))
* require ssl set to none ([#492](https://github.com/defenseunicorns/uds-identity-config/issues/492)) ([7d7b43f](https://github.com/defenseunicorns/uds-identity-config/commit/7d7b43f60c63045fae498dae60a9826d9818a4d5))


### Miscellaneous

* cleanup cacert tasks in identity-config ([#480](https://github.com/defenseunicorns/uds-identity-config/issues/480)) ([1c493d8](https://github.com/defenseunicorns/uds-identity-config/commit/1c493d809bc41a1bc98825d3cb89ee9115c3e9d4))
* **deps:** update all dependencies ([#479](https://github.com/defenseunicorns/uds-identity-config/issues/479)) ([be7926f](https://github.com/defenseunicorns/uds-identity-config/commit/be7926f2c6ff2523a62471a23a89e527ef07bded))
* **deps:** update all dependencies ([#488](https://github.com/defenseunicorns/uds-identity-config/issues/488)) ([9d9edb8](https://github.com/defenseunicorns/uds-identity-config/commit/9d9edb8ba77b57a573a727c0840b37d721937d6c))
* **deps:** update dependency defenseunicorns/uds-common to v1.14.4 ([#486](https://github.com/defenseunicorns/uds-identity-config/issues/486)) ([de5a366](https://github.com/defenseunicorns/uds-identity-config/commit/de5a36691f94282b1e8e78dfc0d13ded13f22783))
* **deps:** update dependency defenseunicorns/uds-core to v0.42.0 ([#477](https://github.com/defenseunicorns/uds-identity-config/issues/477)) ([1e50836](https://github.com/defenseunicorns/uds-identity-config/commit/1e50836d33e4e4375811b03445c5dd3ccfb66ee1))
* **deps:** update docker image ghcr.io/zarf-dev/packages/init to v0.55.4 ([#491](https://github.com/defenseunicorns/uds-identity-config/issues/491)) ([e393886](https://github.com/defenseunicorns/uds-identity-config/commit/e393886af1a503441e9991dfe08e296193881743))
* **deps:** update docker image ghcr.io/zarf-dev/packages/init to v0.55.5 ([#493](https://github.com/defenseunicorns/uds-identity-config/issues/493)) ([3232fc7](https://github.com/defenseunicorns/uds-identity-config/commit/3232fc74363caa44a6c0e4120cc834d1c8fbea1e))
* **deps:** update gha-deps to v0.27.5 ([#489](https://github.com/defenseunicorns/uds-identity-config/issues/489)) ([5ece3e8](https://github.com/defenseunicorns/uds-identity-config/commit/5ece3e8a37495e0e7580e40c75c6315031264736))
* **deps:** update gha-deps to v19.8.1 ([#466](https://github.com/defenseunicorns/uds-identity-config/issues/466)) ([089742a](https://github.com/defenseunicorns/uds-identity-config/commit/089742a7e45f32e956e16e0634c5d7d7b866f7bd))
* **docs:** move branding customiation under theme section ([#476](https://github.com/defenseunicorns/uds-identity-config/issues/476)) ([40ba177](https://github.com/defenseunicorns/uds-identity-config/commit/40ba177bdf1c8660f05447b7bd39b8110bcf105d))
* **docs:** upgrade doc update ([#482](https://github.com/defenseunicorns/uds-identity-config/issues/482)) ([33f1757](https://github.com/defenseunicorns/uds-identity-config/commit/33f17570599cb87a881622133f794966c9f8b82d))

## [0.14.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.13.1...v0.14.0) (2025-05-12)


### Features

* fail the UDS Core Package on validation errors ([#465](https://github.com/defenseunicorns/uds-identity-config/issues/465)) ([8913073](https://github.com/defenseunicorns/uds-identity-config/commit/89130738f3b38506eb956faa9879d0d38d9a0bd5))
* keycloak FIPS docs ([#468](https://github.com/defenseunicorns/uds-identity-config/issues/468)) ([8e4df8e](https://github.com/defenseunicorns/uds-identity-config/commit/8e4df8e4e0565c8989e907fd5693d7135abd9a83))


### Bug Fixes

* **deps:** update plugin-deps to v26.2.3 ([#459](https://github.com/defenseunicorns/uds-identity-config/issues/459)) ([737ce09](https://github.com/defenseunicorns/uds-identity-config/commit/737ce0974d16ba59cd8dce48a41f6e439d4c572d))


### Miscellaneous

* **deps:** update all dependencies to v0.54.0 ([#457](https://github.com/defenseunicorns/uds-identity-config/issues/457)) ([e8cad6c](https://github.com/defenseunicorns/uds-identity-config/commit/e8cad6c5ffa5eb328420c58763cd2140735b3aa8))
* **deps:** update gha-deps to v0.27.2 ([#463](https://github.com/defenseunicorns/uds-identity-config/issues/463)) ([4e17564](https://github.com/defenseunicorns/uds-identity-config/commit/4e175641deefcd9f28d434232249501614459c50))
* docker image fix ([#471](https://github.com/defenseunicorns/uds-identity-config/issues/471)) ([d6336d9](https://github.com/defenseunicorns/uds-identity-config/commit/d6336d9b73b51cb8cc8bf86b9bbede0d54a1a2f7))
* **docs:** fix warning block in docs ([#474](https://github.com/defenseunicorns/uds-identity-config/issues/474)) ([21d03d1](https://github.com/defenseunicorns/uds-identity-config/commit/21d03d1e8ec1cceb017f8961403be52df350cea7))

## [0.13.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.13.0...v0.13.1) (2025-05-06)


### Bug Fixes

* add grouplist to default allowed mappers ([#461](https://github.com/defenseunicorns/uds-identity-config/issues/461)) ([a52cc5b](https://github.com/defenseunicorns/uds-identity-config/commit/a52cc5b308fb64604aac53fd74367597df3fe47e))
* commitlint action ([#456](https://github.com/defenseunicorns/uds-identity-config/issues/456)) ([a6ae430](https://github.com/defenseunicorns/uds-identity-config/commit/a6ae430cdb9b1c34fb8e4af60fb6601bf85f467f))
* **deps:** update plugin-deps to v26.2.2 ([#449](https://github.com/defenseunicorns/uds-identity-config/issues/449)) ([d38744f](https://github.com/defenseunicorns/uds-identity-config/commit/d38744feb88e4e8b532a3e7acb0cf231a3665fb2))
* remove dynamic client registration ([#441](https://github.com/defenseunicorns/uds-identity-config/issues/441)) ([e69f1d4](https://github.com/defenseunicorns/uds-identity-config/commit/e69f1d4db60b2b02542ddb5744660dd2e6b62a69))
* update upgrading-versions.md ([#453](https://github.com/defenseunicorns/uds-identity-config/issues/453)) ([406e0fc](https://github.com/defenseunicorns/uds-identity-config/commit/406e0fc20383a632fc820e401fe11fb1af450779))
* upgrade docs ([#454](https://github.com/defenseunicorns/uds-identity-config/issues/454)) ([367a8bb](https://github.com/defenseunicorns/uds-identity-config/commit/367a8bb524fb48b6627dddd4235c1054fe6291dc))


### Miscellaneous

* **deps:** update dependency defenseunicorns/uds-core to v0.41.0 ([#451](https://github.com/defenseunicorns/uds-identity-config/issues/451)) ([e912748](https://github.com/defenseunicorns/uds-identity-config/commit/e912748dde4b62dc1831b7cc286065f27052b3a9))
* **deps:** update dependency defenseunicorns/uds-core to v0.41.1 ([#455](https://github.com/defenseunicorns/uds-identity-config/issues/455)) ([d204115](https://github.com/defenseunicorns/uds-identity-config/commit/d204115440c95264318397f36f4843406182e897))

## [0.13.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.12.1...v0.13.0) (2025-04-25)


### Features

* fips mode ([#434](https://github.com/defenseunicorns/uds-identity-config/issues/434)) ([b524962](https://github.com/defenseunicorns/uds-identity-config/commit/b5249620e21c9a27575e4fc0b89380e8ee7e9171))
* uds policy hardening ([#428](https://github.com/defenseunicorns/uds-identity-config/issues/428)) ([69b3388](https://github.com/defenseunicorns/uds-identity-config/commit/69b3388080d06ac7e61b361eea46f44244e4e435))


### Bug Fixes

* **deps:** update plugin-deps to v26.2.0 ([#426](https://github.com/defenseunicorns/uds-identity-config/issues/426)) ([66f3f19](https://github.com/defenseunicorns/uds-identity-config/commit/66f3f19bd0a83c7d99a9c1fd4ac1902f97364792))
* **deps:** update plugin-deps to v26.2.1 ([#443](https://github.com/defenseunicorns/uds-identity-config/issues/443)) ([cadbcdd](https://github.com/defenseunicorns/uds-identity-config/commit/cadbcddf62b4b50621a8b275b23ec0d1db9d8683))
* remove test from New DoD PKI Detected banner ([#447](https://github.com/defenseunicorns/uds-identity-config/issues/447)) ([51a3366](https://github.com/defenseunicorns/uds-identity-config/commit/51a336602db68fc9ecf9f0aa2989ca544d16834c))


### Miscellaneous

* **deps:** update all dependencies ([#432](https://github.com/defenseunicorns/uds-identity-config/issues/432)) ([3965791](https://github.com/defenseunicorns/uds-identity-config/commit/3965791a7dfeb2fde17f2f13a94161fb1c1cdaa8))
* **deps:** update all dependencies ([#437](https://github.com/defenseunicorns/uds-identity-config/issues/437)) ([fceb07f](https://github.com/defenseunicorns/uds-identity-config/commit/fceb07f8740a0cea071fa713b05716cdc90e3154))
* **deps:** update dependency cypress to v14.3.2 ([#439](https://github.com/defenseunicorns/uds-identity-config/issues/439)) ([f524e98](https://github.com/defenseunicorns/uds-identity-config/commit/f524e98c937998bbee6baa4e4f9cb61bbe369c07))
* **deps:** update dependency defenseunicorns/uds-common to v1.14.2 ([#448](https://github.com/defenseunicorns/uds-identity-config/issues/448)) ([2656408](https://github.com/defenseunicorns/uds-identity-config/commit/2656408473dbe675eb84134b23e3f4169c783722))
* **deps:** update dependency defenseunicorns/uds-k3d to v0.12.3 ([#436](https://github.com/defenseunicorns/uds-identity-config/issues/436)) ([4642278](https://github.com/defenseunicorns/uds-identity-config/commit/4642278286e30cac36126a251f2c8b246dca0d6e))
* **deps:** update dependency zarf-dev/zarf to v0.53.0 ([#444](https://github.com/defenseunicorns/uds-identity-config/issues/444)) ([7b85772](https://github.com/defenseunicorns/uds-identity-config/commit/7b8577239a2683fc9ffbef02b7b1aefbcc380be2))
* **deps:** update docker image ghcr.io/zarf-dev/packages/init to v0.52.1 ([#440](https://github.com/defenseunicorns/uds-identity-config/issues/440)) ([41037e0](https://github.com/defenseunicorns/uds-identity-config/commit/41037e081d5a13e2c5198747a1d097aa600ebe0d))
* **deps:** update gha-deps to v0.26.2 ([#435](https://github.com/defenseunicorns/uds-identity-config/issues/435)) ([403c0dc](https://github.com/defenseunicorns/uds-identity-config/commit/403c0dc1443a34191da4ea599d4b9300712d6b08))
* **deps:** update gha-deps to v0.27.0 ([#442](https://github.com/defenseunicorns/uds-identity-config/issues/442)) ([fae7a13](https://github.com/defenseunicorns/uds-identity-config/commit/fae7a13da94ecce6cd151eb06a9eddb93430a35a))
* **deps:** update gha-deps to v0.27.1 ([#445](https://github.com/defenseunicorns/uds-identity-config/issues/445)) ([4e99c75](https://github.com/defenseunicorns/uds-identity-config/commit/4e99c755efc697744fd32fd95a98dd5c461e9df8))
* small doc change ([#438](https://github.com/defenseunicorns/uds-identity-config/issues/438)) ([8645f4b](https://github.com/defenseunicorns/uds-identity-config/commit/8645f4b12bb85c6ebe71259e3984af79ee0a7e70))

## [0.12.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.12.0...v0.12.1) (2025-04-14)


### Miscellaneous

* rename task ([#430](https://github.com/defenseunicorns/uds-identity-config/issues/430)) ([bd9db31](https://github.com/defenseunicorns/uds-identity-config/commit/bd9db31bd485ebe79815720ebb95f2074809f3c1))

## [0.12.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.11.1...v0.12.0) (2025-04-14)


### Features

* configurable Terms and Conditions ([#400](https://github.com/defenseunicorns/uds-identity-config/issues/400)) ([00d9f37](https://github.com/defenseunicorns/uds-identity-config/commit/00d9f370a01fd860fda546a4d4703403c13d926c))
* escape slashes in Keycloak Group names ([#416](https://github.com/defenseunicorns/uds-identity-config/issues/416)) ([a5ed8bc](https://github.com/defenseunicorns/uds-identity-config/commit/a5ed8bc5b57688c6f777dc41eefae23d6c027a3d))
* remove test realm.json ([#422](https://github.com/defenseunicorns/uds-identity-config/issues/422)) ([0b98a6f](https://github.com/defenseunicorns/uds-identity-config/commit/0b98a6f09728c1b70040b806b409bc019e940b80))


### Bug Fixes

* **deps:** update dependency org.projectlombok:lombok to v1.18.38 ([#401](https://github.com/defenseunicorns/uds-identity-config/issues/401)) ([24cdc5c](https://github.com/defenseunicorns/uds-identity-config/commit/24cdc5cd094aff63baeeaf9357f68c0cc144c7b0))
* rename disable registration fields ([#396](https://github.com/defenseunicorns/uds-identity-config/issues/396)) ([1e7c874](https://github.com/defenseunicorns/uds-identity-config/commit/1e7c874657ff364cb7d763cfbc2ececa4466fc7b))
* update cypress cac certs ([#418](https://github.com/defenseunicorns/uds-identity-config/issues/418)) ([54eb0ff](https://github.com/defenseunicorns/uds-identity-config/commit/54eb0ffaa92b2a1b9bdac64d7787f3cab805776c))


### Miscellaneous

* cleanup misc code ([#425](https://github.com/defenseunicorns/uds-identity-config/issues/425)) ([18dd745](https://github.com/defenseunicorns/uds-identity-config/commit/18dd745096978d841b9264e3e4b286306b9b7a23))
* **deps:** update actions/setup-node action to v4.4.0 ([#427](https://github.com/defenseunicorns/uds-identity-config/issues/427)) ([4b707ed](https://github.com/defenseunicorns/uds-identity-config/commit/4b707edff6a8753075ed81467132e3356db4aa8b))
* **deps:** update all dependencies ([#406](https://github.com/defenseunicorns/uds-identity-config/issues/406)) ([781404c](https://github.com/defenseunicorns/uds-identity-config/commit/781404cdad6346e062e31866793d9e443eebc0f5))
* **deps:** update all dependencies ([#420](https://github.com/defenseunicorns/uds-identity-config/issues/420)) ([15821d1](https://github.com/defenseunicorns/uds-identity-config/commit/15821d10aaa43e7d4a016c019d25a4183912fa02))
* **deps:** update all dependencies to v0.51.0 ([#414](https://github.com/defenseunicorns/uds-identity-config/issues/414)) ([42f54f7](https://github.com/defenseunicorns/uds-identity-config/commit/42f54f7be68516f33b97da1a31c41df38ec4e18f))
* **deps:** update dependency defenseunicorns/uds-common to v1.14.0 ([#429](https://github.com/defenseunicorns/uds-identity-config/issues/429)) ([0f97879](https://github.com/defenseunicorns/uds-identity-config/commit/0f978790c491a8a4a7b3eaf2f89989a01da3d45b))
* **deps:** update dependency defenseunicorns/uds-k3d to v0.12.2 ([#423](https://github.com/defenseunicorns/uds-identity-config/issues/423)) ([ef9abc3](https://github.com/defenseunicorns/uds-identity-config/commit/ef9abc3141a7bc1ef517c4696d8cd1da7ce5eff8))
* **deps:** update dependency org.jacoco:jacoco-maven-plugin to v0.8.13 ([#410](https://github.com/defenseunicorns/uds-identity-config/issues/410)) ([bc86e96](https://github.com/defenseunicorns/uds-identity-config/commit/bc86e9698950616b5060bddb36ee7295facb4fff))
* **deps:** update dependency typescript to v5.8.3 ([#415](https://github.com/defenseunicorns/uds-identity-config/issues/415)) ([9911e23](https://github.com/defenseunicorns/uds-identity-config/commit/9911e23050f46bff3e12315539c0ae920d344a7a))
* **deps:** update gha-deps ([#421](https://github.com/defenseunicorns/uds-identity-config/issues/421)) ([51cb6a5](https://github.com/defenseunicorns/uds-identity-config/commit/51cb6a59dc647ec335df9a53f5033e5acfc7bda1))
* **docs:** update air gapped limitations for x509 ([#413](https://github.com/defenseunicorns/uds-identity-config/issues/413)) ([ce63e8a](https://github.com/defenseunicorns/uds-identity-config/commit/ce63e8ae7b8784fa3eee2c5a74668ce869f3c585))
* revert to latest core for tasks ([#408](https://github.com/defenseunicorns/uds-identity-config/issues/408)) ([ab84e94](https://github.com/defenseunicorns/uds-identity-config/commit/ab84e94ba263eadf14945216a3421142cca6b991))

## [0.11.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.11.0...v0.11.1) (2025-03-31)


### Bug Fixes

* rename auth flow ([#404](https://github.com/defenseunicorns/uds-identity-config/issues/404)) ([a3e19e1](https://github.com/defenseunicorns/uds-identity-config/commit/a3e19e1693f5ddc797eee74b8749681a1453ff55))

## [0.11.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.10.2...v0.11.0) (2025-03-31)


### ⚠ BREAKING CHANGES

* AWS has a character limit that is applied to the Tag value, which is where the groups are mapped from when utilizing the UDS Core AWS Group Mapper. This fix filters groups to only include groups containing a `-aws-` string.

### Features

* add alternative subflow for idp redirector ([#383](https://github.com/defenseunicorns/uds-identity-config/issues/383)) ([eb70131](https://github.com/defenseunicorns/uds-identity-config/commit/eb70131dacda763bc71625dbbf6d076dd7198ca0))
* pepr Keycloak Client management ([#358](https://github.com/defenseunicorns/uds-identity-config/issues/358)) ([70cdb8a](https://github.com/defenseunicorns/uds-identity-config/commit/70cdb8a20ebcfc977a5036f135f0555f2d2524ab))
* theme customization ([#387](https://github.com/defenseunicorns/uds-identity-config/issues/387)) ([12a46f0](https://github.com/defenseunicorns/uds-identity-config/commit/12a46f08f89f7c67502887fd5e97ee751968605d))
* webauthn and mfa everywhere ([#380](https://github.com/defenseunicorns/uds-identity-config/issues/380)) ([aaf0d39](https://github.com/defenseunicorns/uds-identity-config/commit/aaf0d3991af0b0e6313ded65b0dda8af42202fc7))


### Bug Fixes

* add credential deletion configuration ([#398](https://github.com/defenseunicorns/uds-identity-config/issues/398)) ([83bc044](https://github.com/defenseunicorns/uds-identity-config/commit/83bc044f4597f4405a45fd020df3332c945234f1))
* broken cypress tests ([#360](https://github.com/defenseunicorns/uds-identity-config/issues/360)) ([efa7ffe](https://github.com/defenseunicorns/uds-identity-config/commit/efa7ffeca1286683131e934d34296e2415c7d254))
* broken docs link ([#355](https://github.com/defenseunicorns/uds-identity-config/issues/355)) ([45067dd](https://github.com/defenseunicorns/uds-identity-config/commit/45067dd2b8c141d186bc557c575504202787640a))
* **deps:** update plugin-deps ([#357](https://github.com/defenseunicorns/uds-identity-config/issues/357)) ([54f74a7](https://github.com/defenseunicorns/uds-identity-config/commit/54f74a78444a173341d27723eec2f016e2087ef4))
* **deps:** update plugin-deps to v26.1.4 ([#370](https://github.com/defenseunicorns/uds-identity-config/issues/370)) ([4a089d8](https://github.com/defenseunicorns/uds-identity-config/commit/4a089d8f01f4411835a18907d8b9773072ee30f5))
* limit aws groups mapper to only groups with -aws- in name (https://github.com/defenseunicorns/uds-identity-config/pull/378) ([6141004](https://github.com/defenseunicorns/uds-identity-config/commit/6141004359187bc8be3de488fe7c0260f7993542))


### Miscellaneous

* **deps:** update actions/setup-node action to v4.3.0 ([#377](https://github.com/defenseunicorns/uds-identity-config/issues/377)) ([e54e416](https://github.com/defenseunicorns/uds-identity-config/commit/e54e4164e9a7d6ff3d5b2dba4aa63db95910d18e))
* **deps:** update actions/upload-artifact action to v4.6.2 ([#391](https://github.com/defenseunicorns/uds-identity-config/issues/391)) ([ba20f23](https://github.com/defenseunicorns/uds-identity-config/commit/ba20f230eba4c758054862a49f72b735b7ae19e2))
* **deps:** update all dependencies ([#349](https://github.com/defenseunicorns/uds-identity-config/issues/349)) ([ab852f8](https://github.com/defenseunicorns/uds-identity-config/commit/ab852f8d380ceff0f46f1fe77c42c8276a18fdd3))
* **deps:** update all dependencies ([#361](https://github.com/defenseunicorns/uds-identity-config/issues/361)) ([0f293f5](https://github.com/defenseunicorns/uds-identity-config/commit/0f293f5d8148dfef42d3882ac8047a45e5afab1a))
* **deps:** update all dependencies ([#382](https://github.com/defenseunicorns/uds-identity-config/issues/382)) ([018e74f](https://github.com/defenseunicorns/uds-identity-config/commit/018e74f6ef82ce372df919f1b21297a7a2bfbdaa))
* **deps:** update all dependencies ([#388](https://github.com/defenseunicorns/uds-identity-config/issues/388)) ([fb1e21b](https://github.com/defenseunicorns/uds-identity-config/commit/fb1e21b09f0a83539671b66a1ddc6c036696969e))
* **deps:** update dependency cypress to v14.2.0 ([#371](https://github.com/defenseunicorns/uds-identity-config/issues/371)) ([e7f8593](https://github.com/defenseunicorns/uds-identity-config/commit/e7f859368e0c9aba68677c37daa845e056936205))
* **deps:** update dependency defenseunicorns/uds-common to v1.10.2 ([#366](https://github.com/defenseunicorns/uds-identity-config/issues/366)) ([dc7ab7d](https://github.com/defenseunicorns/uds-identity-config/commit/dc7ab7d53a5e662ddae36b8ebfc842516bcf2e52))
* **deps:** update dependency defenseunicorns/uds-common to v1.10.3 ([#367](https://github.com/defenseunicorns/uds-identity-config/issues/367)) ([fe4c7f7](https://github.com/defenseunicorns/uds-identity-config/commit/fe4c7f7abf437850281ad3f7b65d6e95b074969b))
* **deps:** update dependency defenseunicorns/uds-common to v1.11.2 ([#392](https://github.com/defenseunicorns/uds-identity-config/issues/392)) ([cb43062](https://github.com/defenseunicorns/uds-identity-config/commit/cb4306205121e5265fb8d15dedc943b81c924f21))
* **deps:** update dependency zarf-dev/zarf to v0.49.1 ([#362](https://github.com/defenseunicorns/uds-identity-config/issues/362)) ([b320ec2](https://github.com/defenseunicorns/uds-identity-config/commit/b320ec2ba1ad1fdfaea629ca28d5aadb62b778a1))
* **deps:** update docker image ghcr.io/defenseunicorns/packages/uds-k3d to v0.12.1 ([#393](https://github.com/defenseunicorns/uds-identity-config/issues/393)) ([763752d](https://github.com/defenseunicorns/uds-identity-config/commit/763752da6ade329f9288fe01d468360cdbd3543a))
* **deps:** update docker image ghcr.io/zarf-dev/packages/init to v0.49.1 ([#363](https://github.com/defenseunicorns/uds-identity-config/issues/363)) ([361b0b8](https://github.com/defenseunicorns/uds-identity-config/commit/361b0b87fed70a3b13b633737125c6a8dbf4b794))
* **deps:** update docker/login-action action to v3.4.0 ([#374](https://github.com/defenseunicorns/uds-identity-config/issues/374)) ([c92956c](https://github.com/defenseunicorns/uds-identity-config/commit/c92956cfd7d072cbb9c67c53e47236d688145aa9))
* **deps:** update gha-deps ([#356](https://github.com/defenseunicorns/uds-identity-config/issues/356)) ([4af68da](https://github.com/defenseunicorns/uds-identity-config/commit/4af68dae52c87cd0f36bbe1f48523a5ee5b0beed))
* **deps:** update gha-deps to v0.23.0 ([#364](https://github.com/defenseunicorns/uds-identity-config/issues/364)) ([639a77d](https://github.com/defenseunicorns/uds-identity-config/commit/639a77d1a62a169304da6859c4cd1a7507b09265))
* **deps:** update gha-deps to v0.24.0 ([#376](https://github.com/defenseunicorns/uds-identity-config/issues/376)) ([c3bb9f1](https://github.com/defenseunicorns/uds-identity-config/commit/c3bb9f1373dff215c5c62fbe36341e8529e90b84))
* **deps:** update gha-deps to v0.25.0 ([#384](https://github.com/defenseunicorns/uds-identity-config/issues/384)) ([da1dea3](https://github.com/defenseunicorns/uds-identity-config/commit/da1dea3a5eb82af4f10223d8aa497c60376765af))
* **deps:** update gha-deps to v19.8.0 ([#365](https://github.com/defenseunicorns/uds-identity-config/issues/365)) ([be3f7c7](https://github.com/defenseunicorns/uds-identity-config/commit/be3f7c778c67e8ba0071c96b5c9a33d1c61d65af))
* **deps:** update plugin-deps to v3.5.3 ([#399](https://github.com/defenseunicorns/uds-identity-config/issues/399)) ([b0e3d52](https://github.com/defenseunicorns/uds-identity-config/commit/b0e3d52e3a5249053d645ae78724de7c67aee662))
* **doc:** add new section about upgrading identity config ([#353](https://github.com/defenseunicorns/uds-identity-config/issues/353)) ([67c99a8](https://github.com/defenseunicorns/uds-identity-config/commit/67c99a8d711382a73737a585149a0d18cd4153fb))
* update doc for custom image ([#375](https://github.com/defenseunicorns/uds-identity-config/issues/375)) ([2cd4955](https://github.com/defenseunicorns/uds-identity-config/commit/2cd4955b4044a1c557cbf5500b3992ddf9c5f721))

## [0.10.2](https://github.com/defenseunicorns/uds-identity-config/compare/v0.10.1...v0.10.2) (2025-02-21)


### Bug Fixes

* realm saml mappers ([#352](https://github.com/defenseunicorns/uds-identity-config/issues/352)) ([954dac4](https://github.com/defenseunicorns/uds-identity-config/commit/954dac47ede3f1fa0d9a7d8923177a91a1069402))


### Miscellaneous

* **docs:** update overrides for auth flows ([#350](https://github.com/defenseunicorns/uds-identity-config/issues/350)) ([2a3ec95](https://github.com/defenseunicorns/uds-identity-config/commit/2a3ec95c9f45eb2be45347dedb954b4d637ceeab))

## [0.10.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.10.0...v0.10.1) (2025-02-18)


### Bug Fixes

* react paths ([#347](https://github.com/defenseunicorns/uds-identity-config/issues/347)) ([196452b](https://github.com/defenseunicorns/uds-identity-config/commit/196452b653ff64ef8b0aa675024b26d171115711))


### Miscellaneous

* **deps:** update dependency k3d-io/k3d to v5.8.3 ([#343](https://github.com/defenseunicorns/uds-identity-config/issues/343)) ([ca3e5ca](https://github.com/defenseunicorns/uds-identity-config/commit/ca3e5cad00939604c31a37127562578e6d79167f))

## [0.10.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.9.1...v0.10.0) (2025-02-13)


### Features

* added trusted hosts necessary for istio ambient ([#299](https://github.com/defenseunicorns/uds-identity-config/issues/299)) ([3093b41](https://github.com/defenseunicorns/uds-identity-config/commit/3093b41061410f0c0f52332d36c0b946bf0508c6))
* force re-login after changing credentials ([#336](https://github.com/defenseunicorns/uds-identity-config/issues/336)) ([6b4a035](https://github.com/defenseunicorns/uds-identity-config/commit/6b4a0357060888077c61ced26734b107135700ef))


### Bug Fixes

* **deps:** update plugin-deps ([#327](https://github.com/defenseunicorns/uds-identity-config/issues/327)) ([26cf9d0](https://github.com/defenseunicorns/uds-identity-config/commit/26cf9d03f9d02739a7326fe28e454a625e5d12ff))
* **deps:** update plugin-deps to v26.1.2 ([#335](https://github.com/defenseunicorns/uds-identity-config/issues/335)) ([b8e4b0a](https://github.com/defenseunicorns/uds-identity-config/commit/b8e4b0ae347fe74538c6273767fb52e16b4f39a5))


### Miscellaneous

* **deps:** update actions/setup-java digest to 3a4f6e1 ([#323](https://github.com/defenseunicorns/uds-identity-config/issues/323)) ([a5a35bc](https://github.com/defenseunicorns/uds-identity-config/commit/a5a35bc9cf9bb5286cb9035524c2287676091683))
* **deps:** update actions/setup-node action to v4.2.0 ([#321](https://github.com/defenseunicorns/uds-identity-config/issues/321)) ([06d20d6](https://github.com/defenseunicorns/uds-identity-config/commit/06d20d6763bda5736f98ee225b4a2c9cefc945d9))
* **deps:** update all dependencies ([#315](https://github.com/defenseunicorns/uds-identity-config/issues/315)) ([3dac820](https://github.com/defenseunicorns/uds-identity-config/commit/3dac8201307438cd4af4bb2cfa124a5e50c71140))
* **deps:** update all dependencies ([#326](https://github.com/defenseunicorns/uds-identity-config/issues/326)) ([39d3e3a](https://github.com/defenseunicorns/uds-identity-config/commit/39d3e3ac07d4dc7c1e905a3fff839a789f50edcb))
* **deps:** update all dependencies ([#334](https://github.com/defenseunicorns/uds-identity-config/issues/334)) ([bce9840](https://github.com/defenseunicorns/uds-identity-config/commit/bce9840a3348072f8011a3256a0f2e5c1cbe8270))
* **deps:** update all dependencies to v0.47.0 ([#318](https://github.com/defenseunicorns/uds-identity-config/issues/318)) ([21b41b4](https://github.com/defenseunicorns/uds-identity-config/commit/21b41b4e32bd056eccf6b8c4e1617251c0de188f))
* **deps:** update all dependencies to v0.48.0 ([#324](https://github.com/defenseunicorns/uds-identity-config/issues/324)) ([b1dbd55](https://github.com/defenseunicorns/uds-identity-config/commit/b1dbd55bc651a1cb8018d8e1b063582d8fb8648f))
* **deps:** update dependency cypress to v14.0.1 ([#322](https://github.com/defenseunicorns/uds-identity-config/issues/322)) ([17cd0a1](https://github.com/defenseunicorns/uds-identity-config/commit/17cd0a1bb5daf2aa7affe97e81f932f6549dec7e))
* **deps:** update dependency cypress to v14.0.2 ([#328](https://github.com/defenseunicorns/uds-identity-config/issues/328)) ([f69836e](https://github.com/defenseunicorns/uds-identity-config/commit/f69836e382886c8774b5f6eef9303dafde455027))
* **deps:** update dependency cypress to v14.0.3 ([#337](https://github.com/defenseunicorns/uds-identity-config/issues/337)) ([437165a](https://github.com/defenseunicorns/uds-identity-config/commit/437165a92e2702890ed7d8cfaee33063d8eaa6a3))
* **deps:** update dependency defenseunicorns/uds-common to v1.7.2 ([#317](https://github.com/defenseunicorns/uds-identity-config/issues/317)) ([235ede9](https://github.com/defenseunicorns/uds-identity-config/commit/235ede9502f75bd286de207ee73824e7aeef1e4e))
* **deps:** update dependency defenseunicorns/uds-common to v1.7.3 ([#320](https://github.com/defenseunicorns/uds-identity-config/issues/320)) ([b3d4a5a](https://github.com/defenseunicorns/uds-identity-config/commit/b3d4a5ab78585870d8fd9c6d099ca9a862367cb7))
* **deps:** update dependency k3d-io/k3d to v5.8.2 ([#339](https://github.com/defenseunicorns/uds-identity-config/issues/339)) ([b950add](https://github.com/defenseunicorns/uds-identity-config/commit/b950add481b3860cc613f98555c1a25f26c94ee9))
* **deps:** update dependency prettier to v3.5.1 ([#342](https://github.com/defenseunicorns/uds-identity-config/issues/342)) ([e126a64](https://github.com/defenseunicorns/uds-identity-config/commit/e126a644869e27c6e66516afafb38ef08bda5073))
* **deps:** update dependency zarf-dev/zarf to v0.48.1 ([#331](https://github.com/defenseunicorns/uds-identity-config/issues/331)) ([8eb66d3](https://github.com/defenseunicorns/uds-identity-config/commit/8eb66d3b060a1db043f5933e571d53c3211d51fa))
* **deps:** update docker/setup-buildx-action action to v3.9.0 ([#330](https://github.com/defenseunicorns/uds-identity-config/issues/330)) ([b05ec92](https://github.com/defenseunicorns/uds-identity-config/commit/b05ec92c7ab445abad5611c1efb9c5bb5f924b46))
* **deps:** update gha-deps to v0.21.0 ([#333](https://github.com/defenseunicorns/uds-identity-config/issues/333)) ([4fe3e4d](https://github.com/defenseunicorns/uds-identity-config/commit/4fe3e4decc31c1c3cf4493abf38be2e7f1d242a9))
* **deps:** update gha-deps to v19.7.1 ([#325](https://github.com/defenseunicorns/uds-identity-config/issues/325)) ([a3f51de](https://github.com/defenseunicorns/uds-identity-config/commit/a3f51de04d3cf8e107dea7b5099f8c0b201438e0))

## [0.9.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.9.0...v0.9.1) (2025-01-21)


### Bug Fixes

* add dev docs task ([#306](https://github.com/defenseunicorns/uds-identity-config/issues/306)) ([2c2a526](https://github.com/defenseunicorns/uds-identity-config/commit/2c2a52620f5374f2f7b2cca58f2eff4a171819ec))
* admin ui login theme bug fix ([#294](https://github.com/defenseunicorns/uds-identity-config/issues/294)) ([4988e05](https://github.com/defenseunicorns/uds-identity-config/commit/4988e05a0caa58a81678d3f67c7e8535dac9b62a))
* **deps:** update plugin-deps to v26.0.8 ([#305](https://github.com/defenseunicorns/uds-identity-config/issues/305)) ([79032f6](https://github.com/defenseunicorns/uds-identity-config/commit/79032f620f94c3c8dbe9de6e49f2d682e9828e3d))
* **deps:** update plugin-deps to v26.1.0 ([#308](https://github.com/defenseunicorns/uds-identity-config/issues/308)) ([48d08d3](https://github.com/defenseunicorns/uds-identity-config/commit/48d08d3e76d7c1ff2b56187f50d90b1c45bf0c59))


### Miscellaneous

* add action to check readiness on renovate PRs before running CI ([#296](https://github.com/defenseunicorns/uds-identity-config/issues/296)) ([c3155ee](https://github.com/defenseunicorns/uds-identity-config/commit/c3155ee9cea04b800099be5020448d1fb6e6d605))
* **deps:** update actions/setup-java digest to 7a6d8a8 ([#293](https://github.com/defenseunicorns/uds-identity-config/issues/293)) ([fa8f752](https://github.com/defenseunicorns/uds-identity-config/commit/fa8f7522f7add384bec9a67dafb4fb8e1247aefe))
* **deps:** update all dependencies ([#290](https://github.com/defenseunicorns/uds-identity-config/issues/290)) ([1fc7cb1](https://github.com/defenseunicorns/uds-identity-config/commit/1fc7cb12c1dd9214895e9c62c5bb65c12726fb5e))
* **deps:** update all dependencies ([#301](https://github.com/defenseunicorns/uds-identity-config/issues/301)) ([8ab34bf](https://github.com/defenseunicorns/uds-identity-config/commit/8ab34bf4da3f50bec5d9bc50d1e8a30c1982565e))
* **deps:** update all dependencies to v0.11.0 ([#295](https://github.com/defenseunicorns/uds-identity-config/issues/295)) ([c324d05](https://github.com/defenseunicorns/uds-identity-config/commit/c324d05524ac8db8d3f795dfe70c821bbd6fd849))
* **deps:** update all dependencies to v0.12.0 ([#307](https://github.com/defenseunicorns/uds-identity-config/issues/307)) ([024d175](https://github.com/defenseunicorns/uds-identity-config/commit/024d17590b4b7bb5fc1bd60e8d954d8f15aeb895))
* **deps:** update dependency cypress to v14 ([#312](https://github.com/defenseunicorns/uds-identity-config/issues/312)) ([cf907ba](https://github.com/defenseunicorns/uds-identity-config/commit/cf907baeec74f54ea9edb8b0f1c9f85e7db9898e))
* **deps:** update dependency defenseunicorns/uds-common to v1.6.3 ([#311](https://github.com/defenseunicorns/uds-identity-config/issues/311)) ([f787a1e](https://github.com/defenseunicorns/uds-identity-config/commit/f787a1ea2d1c86a7f3fa32f575136f71eb5c8a03))
* **deps:** update dependency defenseunicorns/uds-common to v1.7.0 ([#314](https://github.com/defenseunicorns/uds-identity-config/issues/314)) ([60806dd](https://github.com/defenseunicorns/uds-identity-config/commit/60806dddbf7cddf87d96746aacf63855c82336d3))
* **deps:** update dependency defenseunicorns/uds-core to v0.33.1 ([#297](https://github.com/defenseunicorns/uds-identity-config/issues/297)) ([bce8a37](https://github.com/defenseunicorns/uds-identity-config/commit/bce8a3721a0d610d04f16f8da46ac02bf7091eff))
* **deps:** update dependency defenseunicorns/uds-core to v0.34.0 ([#310](https://github.com/defenseunicorns/uds-identity-config/issues/310)) ([83b8161](https://github.com/defenseunicorns/uds-identity-config/commit/83b81611fbc5e57311a129fa20492a45d994b6a8))
* **deps:** update dependency k3d-io/k3d to v5.8.1 ([#313](https://github.com/defenseunicorns/uds-identity-config/issues/313)) ([c6afccc](https://github.com/defenseunicorns/uds-identity-config/commit/c6afccc25c2f2f294d8401028d79d37d75f9b4f4))
* **deps:** update dependency typescript to v5.7.3 ([#300](https://github.com/defenseunicorns/uds-identity-config/issues/300)) ([0f9ad7d](https://github.com/defenseunicorns/uds-identity-config/commit/0f9ad7ddc412c3d5246140e09669b5db651bcaf5))
* **deps:** update gha-deps ([#289](https://github.com/defenseunicorns/uds-identity-config/issues/289)) ([1d27f67](https://github.com/defenseunicorns/uds-identity-config/commit/1d27f673eccc7168e30fdd94ad77bf664924005f))
* **docs:** customization doc refactor and auth diagrams ([#303](https://github.com/defenseunicorns/uds-identity-config/issues/303)) ([54febec](https://github.com/defenseunicorns/uds-identity-config/commit/54febeceeced3c52f2d43cebd9ab9ebeda39513b))
* **docs:** update existing diagrams ([#309](https://github.com/defenseunicorns/uds-identity-config/issues/309)) ([1431c14](https://github.com/defenseunicorns/uds-identity-config/commit/1431c147bc86e21d3e37c9127b9ec55739244ea1))

## [0.9.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.8.0...v0.9.0) (2024-12-16)


### Features

* configurable authentication flows ([#282](https://github.com/defenseunicorns/uds-identity-config/issues/282)) ([47bad07](https://github.com/defenseunicorns/uds-identity-config/commit/47bad072d57e2474cc648bf1b42cb69552b66197))


### Bug Fixes

* add favicon to login theme ([#288](https://github.com/defenseunicorns/uds-identity-config/issues/288)) ([13ff6cf](https://github.com/defenseunicorns/uds-identity-config/commit/13ff6cf95af2dfe615208801803f645dc5cd74f5))
* link ([#276](https://github.com/defenseunicorns/uds-identity-config/issues/276)) ([4254754](https://github.com/defenseunicorns/uds-identity-config/commit/42547541bab11718415bc5458cc06cc049ae5329))
* passkey support ([#277](https://github.com/defenseunicorns/uds-identity-config/issues/277)) ([f0a198e](https://github.com/defenseunicorns/uds-identity-config/commit/f0a198edf4111fc3398d992b8acd9392f9658df3))
* remove deprecated encryption on renovate config ([#281](https://github.com/defenseunicorns/uds-identity-config/issues/281)) ([80dbfe7](https://github.com/defenseunicorns/uds-identity-config/commit/80dbfe788240bbbe725ea6ad3a89bf0d89bf35b1))


### Miscellaneous

* add support for configurable admin domain ([#284](https://github.com/defenseunicorns/uds-identity-config/issues/284)) ([03f8561](https://github.com/defenseunicorns/uds-identity-config/commit/03f8561128af268876506c7b097681fa1b2f2d5e))
* **deps:** update all dependencies ([#278](https://github.com/defenseunicorns/uds-identity-config/issues/278)) ([e23c7d0](https://github.com/defenseunicorns/uds-identity-config/commit/e23c7d03fdd7bbd9919b2a9254383f6564e37e97))
* **deps:** update all dependencies to v0.45.0 ([#285](https://github.com/defenseunicorns/uds-identity-config/issues/285)) ([9e6111c](https://github.com/defenseunicorns/uds-identity-config/commit/9e6111c8dc6b469f02508cda595d3e3e8e5cfb72))
* **deps:** update dependency defenseunicorns/uds-common to v1.5.1 ([#283](https://github.com/defenseunicorns/uds-identity-config/issues/283)) ([c314991](https://github.com/defenseunicorns/uds-identity-config/commit/c314991ed8feb795f7ff09aab65df101696a856e))
* **deps:** update dependency defenseunicorns/uds-common to v1.6.0 ([#286](https://github.com/defenseunicorns/uds-identity-config/issues/286)) ([8654954](https://github.com/defenseunicorns/uds-identity-config/commit/86549549aa4cdf34e08d7e9b18279fdb6df1d7d8))
* **deps:** update dependency prettier to v3.4.2 ([#274](https://github.com/defenseunicorns/uds-identity-config/issues/274)) ([dc56209](https://github.com/defenseunicorns/uds-identity-config/commit/dc56209d6e056a4b057105520e717c9117f9a424))
* **deps:** update gha-deps ([#287](https://github.com/defenseunicorns/uds-identity-config/issues/287)) ([bc82d3a](https://github.com/defenseunicorns/uds-identity-config/commit/bc82d3ae1911daba731ab199b77af69f0d711e45))

## [0.8.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.7.0...v0.8.0) (2024-12-03)


### Features

* expose timeouts ([#271](https://github.com/defenseunicorns/uds-identity-config/issues/271)) ([89cfcba](https://github.com/defenseunicorns/uds-identity-config/commit/89cfcbac8a8603e9c85d4f386bf206008d3196ae))


### Bug Fixes

* **deps:** update dependency org.projectlombok:lombok to v1.18.36 ([#259](https://github.com/defenseunicorns/uds-identity-config/issues/259)) ([e0de144](https://github.com/defenseunicorns/uds-identity-config/commit/e0de1442ec34e4646b6298a22d05b7699ba0c54f))
* **deps:** update plugin-deps ([#262](https://github.com/defenseunicorns/uds-identity-config/issues/262)) ([9dfb078](https://github.com/defenseunicorns/uds-identity-config/commit/9dfb07822c4968f3ff98e1cd3eb13c495477391e))
* **deps:** update plugin-deps to v26.0.7 ([#272](https://github.com/defenseunicorns/uds-identity-config/issues/272)) ([3e7b8b9](https://github.com/defenseunicorns/uds-identity-config/commit/3e7b8b9b81fb92d093efb5e6dea797c25e8d17ce))


### Miscellaneous

* **deps:** update all dependencies ([#258](https://github.com/defenseunicorns/uds-identity-config/issues/258)) ([5ad57fc](https://github.com/defenseunicorns/uds-identity-config/commit/5ad57fc15abcedd28f0a3ef00d943b476f5f04dd))
* **deps:** update all dependencies ([#263](https://github.com/defenseunicorns/uds-identity-config/issues/263)) ([fb90de6](https://github.com/defenseunicorns/uds-identity-config/commit/fb90de663b2d998d58af2e04829ae0e2c5cc3dba))
* **deps:** update all dependencies ([#270](https://github.com/defenseunicorns/uds-identity-config/issues/270)) ([2a88368](https://github.com/defenseunicorns/uds-identity-config/commit/2a88368fa5239b4aa5262847f349a32e4dba6efb))
* **deps:** update dependency defenseunicorns/uds-core to v0.31.0 ([#256](https://github.com/defenseunicorns/uds-identity-config/issues/256)) ([2534d5d](https://github.com/defenseunicorns/uds-identity-config/commit/2534d5d64a9eca550371b9596761ce98116781ee))
* **deps:** update dependency k3d-io/k3d to v5.7.5 ([#268](https://github.com/defenseunicorns/uds-identity-config/issues/268)) ([3861b77](https://github.com/defenseunicorns/uds-identity-config/commit/3861b7770a6ff45f4cd77a3dfc580ba7cb1c2367))
* **deps:** update gha-deps to v0.19.0 ([#255](https://github.com/defenseunicorns/uds-identity-config/issues/255)) ([a6fd674](https://github.com/defenseunicorns/uds-identity-config/commit/a6fd6748568079a20d9e74addadbeeb846d04c3f))
* **deps:** update gha-deps to v0.19.1 ([#269](https://github.com/defenseunicorns/uds-identity-config/issues/269)) ([680a516](https://github.com/defenseunicorns/uds-identity-config/commit/680a51671b4e5116bd1b16033eba5f2c1e649b59))
* **deps:** update gha-deps to v0.19.2 ([#273](https://github.com/defenseunicorns/uds-identity-config/issues/273)) ([719a1d1](https://github.com/defenseunicorns/uds-identity-config/commit/719a1d14a3ba96d3e89ef9e2160000827bc9fd30))
* **deps:** update gha-deps to v19.6.0 ([#260](https://github.com/defenseunicorns/uds-identity-config/issues/260)) ([3065168](https://github.com/defenseunicorns/uds-identity-config/commit/30651685febbc42177320e8a0b73c01fa7077cd7))

## [0.7.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.6.3...v0.7.0) (2024-11-08)


### Bug Fixes

* **deps:** update plugin-deps to v26 ([#225](https://github.com/defenseunicorns/uds-identity-config/issues/225)) ([29a85cf](https://github.com/defenseunicorns/uds-identity-config/commit/29a85cf9e2a09475bb2da4bceef3782b46f8338f))


### Miscellaneous

* **deps:** bump org.keycloak:keycloak-saml-core in /src/plugin ([#220](https://github.com/defenseunicorns/uds-identity-config/issues/220)) ([ecd7fca](https://github.com/defenseunicorns/uds-identity-config/commit/ecd7fcaf8aecc50e886dfc33936b0ca94841cbe0))
* **deps:** update actions/checkout action to v4.2.0 ([#230](https://github.com/defenseunicorns/uds-identity-config/issues/230)) ([b26b648](https://github.com/defenseunicorns/uds-identity-config/commit/b26b648696eedcabf7e8d08bfe306f4fdcab57e7))
* **deps:** update actions/checkout action to v4.2.2 ([#247](https://github.com/defenseunicorns/uds-identity-config/issues/247)) ([e4646de](https://github.com/defenseunicorns/uds-identity-config/commit/e4646de36e7ebc1a451282482074c3c52ddda22f))
* **deps:** update actions/setup-java digest to b36c23c ([#229](https://github.com/defenseunicorns/uds-identity-config/issues/229)) ([c81c115](https://github.com/defenseunicorns/uds-identity-config/commit/c81c115b77ef59eaf68b5c811158b168eb0db428))
* **deps:** update all dependencies ([#216](https://github.com/defenseunicorns/uds-identity-config/issues/216)) ([e6e060e](https://github.com/defenseunicorns/uds-identity-config/commit/e6e060e9b0b0199d9248eaffe71992cf8a8bb789))
* **deps:** update all dependencies ([#224](https://github.com/defenseunicorns/uds-identity-config/issues/224)) ([a4108da](https://github.com/defenseunicorns/uds-identity-config/commit/a4108dac8da91e3895e412935eb0ba18cf505b89))
* **deps:** update all dependencies ([#245](https://github.com/defenseunicorns/uds-identity-config/issues/245)) ([0318b55](https://github.com/defenseunicorns/uds-identity-config/commit/0318b552e6379cbd1a26428fba003bff746541b3))
* **deps:** update all dependencies ([#250](https://github.com/defenseunicorns/uds-identity-config/issues/250)) ([50ab42d](https://github.com/defenseunicorns/uds-identity-config/commit/50ab42d6f9197929d9de853fcae55ad55d89fb9e))
* **deps:** update all dependencies to v0.10.1([#252](https://github.com/defenseunicorns/uds-identity-config/issues/252)) ([a495e08](https://github.com/defenseunicorns/uds-identity-config/commit/a495e08e084fc00df979729fc6654e9c144deba4))
* **deps:** update all dependencies to v0.41.0 ([#233](https://github.com/defenseunicorns/uds-identity-config/issues/233)) ([46d8fc4](https://github.com/defenseunicorns/uds-identity-config/commit/46d8fc47285f3b8ad228a7bb01e51df6d6562e1e))
* **deps:** update all dependencies to v0.42.0 ([#243](https://github.com/defenseunicorns/uds-identity-config/issues/243)) ([81d5cda](https://github.com/defenseunicorns/uds-identity-config/commit/81d5cda2f9d577f878532e5220a26f651ecd263b))
* **deps:** update defenseunicorns/uds-common action to v0.13.1 ([#228](https://github.com/defenseunicorns/uds-identity-config/issues/228)) ([7c43b8d](https://github.com/defenseunicorns/uds-identity-config/commit/7c43b8d14f0ab2009af7118fedb5a0a0c7b93158))
* **deps:** update dependency defenseunicorns/uds-common to v1.1.2 ([#246](https://github.com/defenseunicorns/uds-identity-config/issues/246)) ([5b57c62](https://github.com/defenseunicorns/uds-identity-config/commit/5b57c62ae811d2c8148de487a5e42b12826849ad))
* **deps:** update dependency defenseunicorns/uds-core to v0.28.0 ([#231](https://github.com/defenseunicorns/uds-identity-config/issues/231)) ([105ca8e](https://github.com/defenseunicorns/uds-identity-config/commit/105ca8e72604cb84ffda30cd34885e64a63760b8))
* **deps:** update dependency defenseunicorns/uds-core to v0.29.0 ([#238](https://github.com/defenseunicorns/uds-identity-config/issues/238)) ([e216d34](https://github.com/defenseunicorns/uds-identity-config/commit/e216d34b4f84a516ce6a8828dd7c161dfe26ef35))
* **deps:** update docker image ghcr.io/zarf-dev/packages/init to v0.42.1 ([#251](https://github.com/defenseunicorns/uds-identity-config/issues/251)) ([d687b3e](https://github.com/defenseunicorns/uds-identity-config/commit/d687b3ea12600d1b0a28959a6646059f7d05ee10))
* **deps:** update docker image ghcr.io/zarf-dev/packages/init to v0.42.2 ([#253](https://github.com/defenseunicorns/uds-identity-config/issues/253)) ([7d8d28b](https://github.com/defenseunicorns/uds-identity-config/commit/7d8d28bd9b8fd00b1eefd6b5d0d66aa3b390bb15))
* **deps:** update docker/setup-buildx-action action to v3.7.0 ([#232](https://github.com/defenseunicorns/uds-identity-config/issues/232)) ([46272d3](https://github.com/defenseunicorns/uds-identity-config/commit/46272d38ad3457e909cc0d2a777029c2b8c2b8e4))
* **deps:** update docker/setup-buildx-action action to v3.7.1 ([#234](https://github.com/defenseunicorns/uds-identity-config/issues/234)) ([1b1bd44](https://github.com/defenseunicorns/uds-identity-config/commit/1b1bd440de0bb068b45339b38c01ba7d2049a70c))
* **deps:** update gha-deps ([#219](https://github.com/defenseunicorns/uds-identity-config/issues/219)) ([0ca9193](https://github.com/defenseunicorns/uds-identity-config/commit/0ca919302b6bcc8f839bde3856830472861b5fa5))
* **deps:** update gha-deps ([#237](https://github.com/defenseunicorns/uds-identity-config/issues/237)) ([fb8bd9c](https://github.com/defenseunicorns/uds-identity-config/commit/fb8bd9c53026932ed37f1e3c96a3a840a2786f57))
* **deps:** update gha-deps ([#248](https://github.com/defenseunicorns/uds-identity-config/issues/248)) ([667f8bd](https://github.com/defenseunicorns/uds-identity-config/commit/667f8bd1bf01b86e28c082831c4fc5b09bc56cfa))
* **deps:** update gha-deps to v0.16.0 ([#227](https://github.com/defenseunicorns/uds-identity-config/issues/227)) ([0bb83ee](https://github.com/defenseunicorns/uds-identity-config/commit/0bb83eef260cb943340bf1e374f4ef1aab5dbc61))
* **deps:** update gha-deps to v0.17.0 ([#235](https://github.com/defenseunicorns/uds-identity-config/issues/235)) ([2109c73](https://github.com/defenseunicorns/uds-identity-config/commit/2109c733d14424154482fe383dd2d17d5354dbed))
* **deps:** update gha-deps to v0.18.0 ([#244](https://github.com/defenseunicorns/uds-identity-config/issues/244)) ([a7e0641](https://github.com/defenseunicorns/uds-identity-config/commit/a7e06416a85dfd543d0bc3e5740d909bde1079dd))
* **deps:** update plugin-deps ([#254](https://github.com/defenseunicorns/uds-identity-config/issues/254)) ([a770a0e](https://github.com/defenseunicorns/uds-identity-config/commit/a770a0ec16fe4ced863270c3077de5aa3eefdd2c))
* update license headers ([#240](https://github.com/defenseunicorns/uds-identity-config/issues/240)) ([817cc9d](https://github.com/defenseunicorns/uds-identity-config/commit/817cc9d8bc6db4b5000c20649afaff8ae6888810))
* update licensing, codeowner files ([#241](https://github.com/defenseunicorns/uds-identity-config/issues/241)) ([111958d](https://github.com/defenseunicorns/uds-identity-config/commit/111958da7bf8c5a5a5ac15383cf0163628689034))

## [0.6.3](https://github.com/defenseunicorns/uds-identity-config/compare/v0.6.2...v0.6.3) (2024-09-17)

### Bug Fixes

* fix: ensure premade saml idp config validates signatures ([d04a7bc](https://github.com/defenseunicorns/uds-identity-config/commit/227f942508bb37d390ebc39340a6a67e9d08cad2))


### Miscellaneous

* **deps:** update dependency defenseunicorns/uds-core to v0.27.0 ([#215](https://github.com/defenseunicorns/uds-identity-config/issues/215)) ([cc7774d](https://github.com/defenseunicorns/uds-identity-config/commit/cc7774dcb6ae11703c8f6a4b2a60d67da5b7f123))
* **deps:** update gha-deps to v19.5.0 ([#213](https://github.com/defenseunicorns/uds-identity-config/issues/213)) ([bd4b1c3](https://github.com/defenseunicorns/uds-identity-config/commit/bd4b1c3df8135a6ec313cef4258e13fbca13c774))

## [0.6.2](https://github.com/defenseunicorns/uds-identity-config/compare/v0.6.1...v0.6.2) (2024-09-10)


### Bug Fixes

* **deps:** update plugin-deps to v25.0.5 ([#212](https://github.com/defenseunicorns/uds-identity-config/issues/212)) ([d04a7bc](https://github.com/defenseunicorns/uds-identity-config/commit/d04a7bc3260cd65cd01cf5e1c2de365a595550d5))


### Miscellaneous

* **deps:** update actions/setup-java digest to 2dfa201 ([#211](https://github.com/defenseunicorns/uds-identity-config/issues/211)) ([73cf4db](https://github.com/defenseunicorns/uds-identity-config/commit/73cf4db3f6ca8ec4372764a3db8d3896ed36b9cb))
* **deps:** update all dependencies to v0.39.0 ([#208](https://github.com/defenseunicorns/uds-identity-config/issues/208)) ([81afac0](https://github.com/defenseunicorns/uds-identity-config/commit/81afac0e179f12f095ffdee563dc8db19d61cb7a))
* **deps:** update gha-deps to v0.15.0 ([#210](https://github.com/defenseunicorns/uds-identity-config/issues/210)) ([7498c65](https://github.com/defenseunicorns/uds-identity-config/commit/7498c6586278f2813b3bef8b83600448cd2faebe))

## [0.6.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.6.0...v0.6.1) (2024-09-05)


### Bug Fixes

* restrict colon in group ([#205](https://github.com/defenseunicorns/uds-identity-config/issues/205)) ([314424e](https://github.com/defenseunicorns/uds-identity-config/commit/314424eb626cee6bee4fd99d5246da28e8fdcaf6))


### Miscellaneous

* broken link ([#193](https://github.com/defenseunicorns/uds-identity-config/issues/193)) ([6568276](https://github.com/defenseunicorns/uds-identity-config/commit/6568276743c9c6dd406d65f20b01dfaf4c3f83c9))
* **deps:** update all dependencies ([#195](https://github.com/defenseunicorns/uds-identity-config/issues/195)) ([6fd6a08](https://github.com/defenseunicorns/uds-identity-config/commit/6fd6a08d10451378b23cce0dd643b38c516a2887))
* **deps:** update dependency defenseunicorns/uds-core to v0.26.0 ([#198](https://github.com/defenseunicorns/uds-identity-config/issues/198)) ([22def81](https://github.com/defenseunicorns/uds-identity-config/commit/22def814233e3ae79c4fe983b628b21b7fed901b))
* **deps:** update dependency defenseunicorns/uds-core to v0.26.1 ([#203](https://github.com/defenseunicorns/uds-identity-config/issues/203)) ([1b6b3c9](https://github.com/defenseunicorns/uds-identity-config/commit/1b6b3c9e118e54f37194999ecf91db4f2f9bb325))
* **deps:** update dependency zarf-dev/zarf to v0.38.3 ([#200](https://github.com/defenseunicorns/uds-identity-config/issues/200)) ([fdd1738](https://github.com/defenseunicorns/uds-identity-config/commit/fdd1738078d77bcfd2ab963ab18905e52375f0f6))
* **deps:** update gha-deps ([#199](https://github.com/defenseunicorns/uds-identity-config/issues/199)) ([0afbd9a](https://github.com/defenseunicorns/uds-identity-config/commit/0afbd9aa3f9119a473a789667caaf8e1e4a47bf4))
* **deps:** update gha-deps to v0.14.1 ([#197](https://github.com/defenseunicorns/uds-identity-config/issues/197)) ([cc38861](https://github.com/defenseunicorns/uds-identity-config/commit/cc3886117d0493b3877c0b842a2943c2fc2aadb5))
* **deps:** update gha-deps to v19.4.1 ([#204](https://github.com/defenseunicorns/uds-identity-config/issues/204)) ([b9a6aa5](https://github.com/defenseunicorns/uds-identity-config/commit/b9a6aa52615b68195afc7d07433c7e6a3d20f265))
* **deps:** update plugin-deps ([#147](https://github.com/defenseunicorns/uds-identity-config/issues/147)) ([4bfcf1a](https://github.com/defenseunicorns/uds-identity-config/commit/4bfcf1a4552fbb2412c7d5efcae9d9a89d8d19d5))
* update to keycloak 25 ([#207](https://github.com/defenseunicorns/uds-identity-config/issues/207)) ([a2b86bd](https://github.com/defenseunicorns/uds-identity-config/commit/a2b86bd9e3e411d2539c34b262f3b4c25d196c7f))

## [0.6.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.5.2...v0.6.0) (2024-08-08)


### Features

* add x509 cn user attribute ([#178](https://github.com/defenseunicorns/uds-identity-config/issues/178)) ([c0e2d17](https://github.com/defenseunicorns/uds-identity-config/commit/c0e2d176baf68a9b9847e2a6b7548a2139f3f350))
* new aws mapper ([#185](https://github.com/defenseunicorns/uds-identity-config/issues/185)) ([fabf14c](https://github.com/defenseunicorns/uds-identity-config/commit/fabf14c56ed649fa63251c47d06f7a61be947d36))


### Miscellaneous

* add upgrade notes for release ([#180](https://github.com/defenseunicorns/uds-identity-config/issues/180)) ([83dce9a](https://github.com/defenseunicorns/uds-identity-config/commit/83dce9a8014b07f302c29fe1d03fa197acf89f48))
* adjust versioning config ([#192](https://github.com/defenseunicorns/uds-identity-config/issues/192)) ([cdf3977](https://github.com/defenseunicorns/uds-identity-config/commit/cdf3977c93ee99f5972a114547059c34140c9b92))
* **deps:** update all dependencies to v0.38.0 ([#191](https://github.com/defenseunicorns/uds-identity-config/issues/191)) ([a5004fe](https://github.com/defenseunicorns/uds-identity-config/commit/a5004fe18a7db53f2f9466a5be4e8fcdef0488f7))
* **deps:** update defenseunicorns/uds-common action to v0.11.2 ([#189](https://github.com/defenseunicorns/uds-identity-config/issues/189)) ([92e2f4b](https://github.com/defenseunicorns/uds-identity-config/commit/92e2f4bca011d8aee8388f03699593228d7b7706))
* **deps:** update dependency defenseunicorns/uds-core to v0.25.0 ([#169](https://github.com/defenseunicorns/uds-identity-config/issues/169)) ([01a430d](https://github.com/defenseunicorns/uds-identity-config/commit/01a430da6d3346b256f32f1a0aff0af8ad52a10b))
* **deps:** update dependency defenseunicorns/uds-core to v0.25.1 ([#186](https://github.com/defenseunicorns/uds-identity-config/issues/186)) ([5e68d9c](https://github.com/defenseunicorns/uds-identity-config/commit/5e68d9c3bf09876f4d6273b5bcf462d70df056b8))
* **deps:** update gha-deps ([#179](https://github.com/defenseunicorns/uds-identity-config/issues/179)) ([6d3fc5b](https://github.com/defenseunicorns/uds-identity-config/commit/6d3fc5b2099513ce1b332f4c35c7f314385f24d6))
* **deps:** update gha-deps ([#187](https://github.com/defenseunicorns/uds-identity-config/issues/187)) ([625f4e5](https://github.com/defenseunicorns/uds-identity-config/commit/625f4e5af906a3850e7bd4ecdf5613ec2eb556a8))
* fix codeowners ([#182](https://github.com/defenseunicorns/uds-identity-config/issues/182)) ([c4bd324](https://github.com/defenseunicorns/uds-identity-config/commit/c4bd324320cb27f745d4d903d10fb19dfe193583))
* update docs ([#184](https://github.com/defenseunicorns/uds-identity-config/issues/184)) ([74ac2f3](https://github.com/defenseunicorns/uds-identity-config/commit/74ac2f38569783e5410834f2090a005106da7956))

## [0.5.2](https://github.com/defenseunicorns/uds-identity-config/compare/v0.5.1...v0.5.2) (2024-08-02)


### Features

* creation of event listener ([#171](https://github.com/defenseunicorns/uds-identity-config/issues/171)) ([f91d484](https://github.com/defenseunicorns/uds-identity-config/commit/f91d4842c040d211594f2eb7bbb48a19d1ff3137))


### Bug Fixes

* cleanup validation to use user management ([#166](https://github.com/defenseunicorns/uds-identity-config/issues/166)) ([75da5e6](https://github.com/defenseunicorns/uds-identity-config/commit/75da5e6ba4d0fdd66d4105d6a5d68f9418c446ae))
* create custom group path mapper ([#175](https://github.com/defenseunicorns/uds-identity-config/issues/175)) ([d33d453](https://github.com/defenseunicorns/uds-identity-config/commit/d33d4533acd0ea655b0aacd90d1ec3576314171a))
* toc bug causing refresh issues ([#172](https://github.com/defenseunicorns/uds-identity-config/issues/172)) ([d3bd699](https://github.com/defenseunicorns/uds-identity-config/commit/d3bd699823d9b0b96cd1377250d29609c9841bc5))
* unrequired extra registration fields ([#177](https://github.com/defenseunicorns/uds-identity-config/issues/177)) ([42157e5](https://github.com/defenseunicorns/uds-identity-config/commit/42157e51691c36e477fcbfa735eccb5501d16404))
* zarf location ([#176](https://github.com/defenseunicorns/uds-identity-config/issues/176)) ([7fb2520](https://github.com/defenseunicorns/uds-identity-config/commit/7fb25209000b5941422d9b7a2d088d95fb1f7624))


### Miscellaneous

* **deps:** update defenseunicorns/uds-common action to v0.8.1 ([#157](https://github.com/defenseunicorns/uds-identity-config/issues/157)) ([6f86a38](https://github.com/defenseunicorns/uds-identity-config/commit/6f86a38c55e1721be566a87f97d2236f015584bd))
* **deps:** update defenseunicorns/uds-common action to v0.8.2 ([#162](https://github.com/defenseunicorns/uds-identity-config/issues/162)) ([bc4c84f](https://github.com/defenseunicorns/uds-identity-config/commit/bc4c84fdf5aada32cf48404cd00f246b23e7302e))
* **deps:** update defenseunicorns/uds-common action to v0.9.0 ([#163](https://github.com/defenseunicorns/uds-identity-config/issues/163)) ([2fd4c90](https://github.com/defenseunicorns/uds-identity-config/commit/2fd4c90e9d1931dcacb67641fd4215513ede4f98))
* **deps:** update dependency defenseunicorns/uds-core to v0.24.1 ([#154](https://github.com/defenseunicorns/uds-identity-config/issues/154)) ([4f1f5a3](https://github.com/defenseunicorns/uds-identity-config/commit/4f1f5a3be29254d94b8f92a23041f19de16040c2))
* **deps:** update docker image ghcr.io/defenseunicorns/packages/init to v0.36.1 ([#155](https://github.com/defenseunicorns/uds-identity-config/issues/155)) ([2265284](https://github.com/defenseunicorns/uds-identity-config/commit/2265284f5caddaf3fc560c686d481f3617402189))
* **deps:** update gha-deps ([#159](https://github.com/defenseunicorns/uds-identity-config/issues/159)) ([4cf9cd6](https://github.com/defenseunicorns/uds-identity-config/commit/4cf9cd6465516c29c8db3b03b8748352f1b9d136))
* **deps:** update gha-deps ([#170](https://github.com/defenseunicorns/uds-identity-config/issues/170)) ([8326800](https://github.com/defenseunicorns/uds-identity-config/commit/83268003315ced8b0d60641bc5d8ea7fb11bb13d))
* **deps:** update gha-deps to v0.13.1 ([#158](https://github.com/defenseunicorns/uds-identity-config/issues/158)) ([455713b](https://github.com/defenseunicorns/uds-identity-config/commit/455713b2c21f2b9e0fde20831c22edc7bc1b1475))
* **deps:** update gha-deps to v0.14.0 ([#167](https://github.com/defenseunicorns/uds-identity-config/issues/167)) ([6f95ad8](https://github.com/defenseunicorns/uds-identity-config/commit/6f95ad87e3f020f017b6d09b750cb295c28d221e))
* **docs:** update docs and readme ([#161](https://github.com/defenseunicorns/uds-identity-config/issues/161)) ([c0c7a32](https://github.com/defenseunicorns/uds-identity-config/commit/c0c7a3206fd1ffc55eeb3af2db0c880030b72560))
* update readme ([#160](https://github.com/defenseunicorns/uds-identity-config/issues/160)) ([84954a6](https://github.com/defenseunicorns/uds-identity-config/commit/84954a62a2d441ee93aa3ad3f232c50637670c1c))

## [0.5.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.5.0...v0.5.1) (2024-07-17)


### Bug Fixes

* add group authz e2e tests ([#112](https://github.com/defenseunicorns/uds-identity-config/issues/112)) ([658d90d](https://github.com/defenseunicorns/uds-identity-config/commit/658d90d621a54dfcb5e6c402ff3a7292233568a9))
* escape client name ([#138](https://github.com/defenseunicorns/uds-identity-config/issues/138)) ([a26c4ab](https://github.com/defenseunicorns/uds-identity-config/commit/a26c4ab53fd2ee7e912a7b9e8d493decabb82fc9))
* login image not loading ([#131](https://github.com/defenseunicorns/uds-identity-config/issues/131)) ([24003b8](https://github.com/defenseunicorns/uds-identity-config/commit/24003b875a4aebf0e0a29f89e8017a6d9d295845))
* registration validation ([#141](https://github.com/defenseunicorns/uds-identity-config/issues/141)) ([9f6ca45](https://github.com/defenseunicorns/uds-identity-config/commit/9f6ca455c7987d1dbe9ef0f96174b86c68800854))
* registration validation ([#144](https://github.com/defenseunicorns/uds-identity-config/issues/144)) ([b3b4784](https://github.com/defenseunicorns/uds-identity-config/commit/b3b4784aa2e4d7feb42eb506fb0d9e74f9bde9dc))
* update test realm to stig compliance ([#143](https://github.com/defenseunicorns/uds-identity-config/issues/143)) ([03bbbbf](https://github.com/defenseunicorns/uds-identity-config/commit/03bbbbfeae9c3a1555e3742169d431c0ef62caeb))
* x509 bug fixes ([#136](https://github.com/defenseunicorns/uds-identity-config/issues/136)) ([8d3fe5f](https://github.com/defenseunicorns/uds-identity-config/commit/8d3fe5f56eb35affd7ed5b0327bc8b241cac2a3d))


### Miscellaneous

* **deps:** update actions/checkout action to v4 ([#127](https://github.com/defenseunicorns/uds-identity-config/issues/127)) ([1bbe152](https://github.com/defenseunicorns/uds-identity-config/commit/1bbe152203f6c573ed1436944bf12d06ee5d2daf))
* **deps:** update actions/setup-node action to v4.0.3 ([#134](https://github.com/defenseunicorns/uds-identity-config/issues/134)) ([808b585](https://github.com/defenseunicorns/uds-identity-config/commit/808b585a170f94080b095c19d137286e16e12683))
* **deps:** update all dependencies ([#102](https://github.com/defenseunicorns/uds-identity-config/issues/102)) ([d3e8a9e](https://github.com/defenseunicorns/uds-identity-config/commit/d3e8a9e3d089ff40cae5b1ebb148645ecac6c969))
* **deps:** update defenseunicorns/uds-common action to v0.7.1 ([#129](https://github.com/defenseunicorns/uds-identity-config/issues/129)) ([3878c00](https://github.com/defenseunicorns/uds-identity-config/commit/3878c007fc7d11cada221a7404ada928d6e7d11f))
* **deps:** update docker/setup-buildx-action action to v3.4.0 ([#130](https://github.com/defenseunicorns/uds-identity-config/issues/130)) ([23fc6f6](https://github.com/defenseunicorns/uds-identity-config/commit/23fc6f67d298bc272249182bd5cee4a823996408))
* **deps:** update gha-deps ([#123](https://github.com/defenseunicorns/uds-identity-config/issues/123)) ([47c73b1](https://github.com/defenseunicorns/uds-identity-config/commit/47c73b1d17eff7ecbd6aaba16e790824c8b1fc30))
* **deps:** update gha-deps ([#142](https://github.com/defenseunicorns/uds-identity-config/issues/142)) ([bd6e271](https://github.com/defenseunicorns/uds-identity-config/commit/bd6e2713bf2e936ef23519d68708a4999cb12a58))
* **deps:** update gha-deps to v0.12.0 ([#121](https://github.com/defenseunicorns/uds-identity-config/issues/121)) ([af57ca9](https://github.com/defenseunicorns/uds-identity-config/commit/af57ca9e432ddfa18859cd4aa5229fcaa840259e))
* **deps:** update uds core ([#145](https://github.com/defenseunicorns/uds-identity-config/issues/145)) ([d12ee75](https://github.com/defenseunicorns/uds-identity-config/commit/d12ee7532f693ebd6b8dabec0bb9e812bc862390))
* **deps:** update zarf v0.35.0 ([#120](https://github.com/defenseunicorns/uds-identity-config/issues/120)) ([34fa8e1](https://github.com/defenseunicorns/uds-identity-config/commit/34fa8e1597a59153490b25193fb27305667bbde7))
* show terms and conditions on every login if enabled ([#151](https://github.com/defenseunicorns/uds-identity-config/issues/151)) ([035e519](https://github.com/defenseunicorns/uds-identity-config/commit/035e519c6275dd74c11a2a0a5faa86776a316931))
* update renovate config ([#146](https://github.com/defenseunicorns/uds-identity-config/issues/146)) ([442a667](https://github.com/defenseunicorns/uds-identity-config/commit/442a667b81d8b362fcc69c7fe9fd74e7a316b5b1))
* update uds core version ([#133](https://github.com/defenseunicorns/uds-identity-config/issues/133)) ([68629f0](https://github.com/defenseunicorns/uds-identity-config/commit/68629f0b91c3601ab1a192234727e11953395741))

## [0.5.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.4.5...v0.5.0) (2024-06-28)


### Features

* group authorization plugin ([#111](https://github.com/defenseunicorns/uds-identity-config/issues/111)) ([96cc3d6](https://github.com/defenseunicorns/uds-identity-config/commit/96cc3d65432c7636db8ab66f3d97da82c4a45e0f))


### Bug Fixes

* uds-cli version in vscode/settings.json captured with other uds-cli version in gha-deps ([#104](https://github.com/defenseunicorns/uds-identity-config/issues/104)) ([2d148bd](https://github.com/defenseunicorns/uds-identity-config/commit/2d148bd1c9ccd3723ff3517e26f3a3e8240fb1b5))
* update uds-core version ([#108](https://github.com/defenseunicorns/uds-identity-config/issues/108)) ([64e6a02](https://github.com/defenseunicorns/uds-identity-config/commit/64e6a02d741588403d3f88a4635b8b5c8cce88fb))


### Miscellaneous

* **deps:** update defenseunicorns/uds-common action to v0.5.0 ([#105](https://github.com/defenseunicorns/uds-identity-config/issues/105)) ([cbe4db7](https://github.com/defenseunicorns/uds-identity-config/commit/cbe4db731b0d47078916a9646f8b1af161420bbf))
* **deps:** update defenseunicorns/uds-common action to v0.6.0 ([#109](https://github.com/defenseunicorns/uds-identity-config/issues/109)) ([dbccda3](https://github.com/defenseunicorns/uds-identity-config/commit/dbccda3cc857fb38aba4d45aba14a1fecee2f30f))
* **deps:** update defenseunicorns/uds-common action to v0.6.1 ([#110](https://github.com/defenseunicorns/uds-identity-config/issues/110)) ([8a6516c](https://github.com/defenseunicorns/uds-identity-config/commit/8a6516c2bd9e6286544ec53ccc020c74a98f03d7))
* **deps:** update dependency defenseunicorns/uds-core to v0.22.1 ([#100](https://github.com/defenseunicorns/uds-identity-config/issues/100)) ([c5bfbce](https://github.com/defenseunicorns/uds-identity-config/commit/c5bfbce384e5e12ed46c37ec14da805a0ae952e2))
* **deps:** update gha-deps ([#103](https://github.com/defenseunicorns/uds-identity-config/issues/103)) ([aa308b4](https://github.com/defenseunicorns/uds-identity-config/commit/aa308b46d5c19e4c8120e8c7989c8b89cd0787ec))
* **deps:** update gha-deps ([#106](https://github.com/defenseunicorns/uds-identity-config/issues/106)) ([52f6608](https://github.com/defenseunicorns/uds-identity-config/commit/52f6608f2e20c91cbf6feb471db90c222152acd5))
* docs linting fixes ([#113](https://github.com/defenseunicorns/uds-identity-config/issues/113)) ([8ddd223](https://github.com/defenseunicorns/uds-identity-config/commit/8ddd2230814c0664202ed2c12582c61d4f41aa4f))

## [0.4.5](https://github.com/defenseunicorns/uds-identity-config/compare/v0.4.4...v0.4.5) (2024-06-06)


### Bug Fixes

* force sync to ensure copy occurs ([#98](https://github.com/defenseunicorns/uds-identity-config/issues/98)) ([d0cc071](https://github.com/defenseunicorns/uds-identity-config/commit/d0cc071cadd36a98aadb11d997edbe75393ba19a))

## [0.4.4](https://github.com/defenseunicorns/uds-identity-config/compare/v0.4.3...v0.4.4) (2024-06-05)


### Features

* integrated docs setup ([#90](https://github.com/defenseunicorns/uds-identity-config/issues/90)) ([4d2d596](https://github.com/defenseunicorns/uds-identity-config/commit/4d2d5964c50d5d5bd22a5d58d639b87dbba2ac8f))


### Bug Fixes

* **deps:** update all dependencies to v24.0.5 ([#94](https://github.com/defenseunicorns/uds-identity-config/issues/94)) ([b678437](https://github.com/defenseunicorns/uds-identity-config/commit/b67843791bf49326a918b7c421bc6df262c86d75))
* expose environment variables ([#95](https://github.com/defenseunicorns/uds-identity-config/issues/95)) ([21fccd2](https://github.com/defenseunicorns/uds-identity-config/commit/21fccd2fe1af1bc7c5564ec4d01ab99d3b9f4a80))
* idp sync mode force ([#97](https://github.com/defenseunicorns/uds-identity-config/issues/97)) ([f162c10](https://github.com/defenseunicorns/uds-identity-config/commit/f162c104b78c50da067b8d01f7cd65ac46a61741))


### Miscellaneous

* **deps:** update actions/checkout action to v4.1.6 ([#85](https://github.com/defenseunicorns/uds-identity-config/issues/85)) ([a01304d](https://github.com/defenseunicorns/uds-identity-config/commit/a01304d70336d2684757e7b6b23dbbc1907feef5))
* **deps:** update all dependencies ([#86](https://github.com/defenseunicorns/uds-identity-config/issues/86)) ([2e8a0ed](https://github.com/defenseunicorns/uds-identity-config/commit/2e8a0ed90fd312441e6b69be94de796414191a82))
* **deps:** update defenseunicorns/uds-common action to v0.4.3 ([#87](https://github.com/defenseunicorns/uds-identity-config/issues/87)) ([21c6f0f](https://github.com/defenseunicorns/uds-identity-config/commit/21c6f0fb0045d2a680dd8b9ca9896794b6f65ff5))
* **deps:** update defenseunicorns/uds-common action to v0.4.4 ([#89](https://github.com/defenseunicorns/uds-identity-config/issues/89)) ([68ceba7](https://github.com/defenseunicorns/uds-identity-config/commit/68ceba7b958709c94e74a9947c302eb005951e27))
* **deps:** update defenseunicorns/uds-common action to v0.4.5 ([#93](https://github.com/defenseunicorns/uds-identity-config/issues/93)) ([d531c51](https://github.com/defenseunicorns/uds-identity-config/commit/d531c519eeb0241010f63d44dfb895644b21e7fe))
* **deps:** update dependency defenseunicorns/uds-cli to v0.11.0 ([#91](https://github.com/defenseunicorns/uds-identity-config/issues/91)) ([15df92e](https://github.com/defenseunicorns/uds-identity-config/commit/15df92eb48a433795fd8be69971df636999f0ae3))
* **deps:** update dependency defenseunicorns/uds-cli to v0.11.0 ([#92](https://github.com/defenseunicorns/uds-identity-config/issues/92)) ([38b4939](https://github.com/defenseunicorns/uds-identity-config/commit/38b49399f7dc3929fa06a2f7e7971ea27bbb8149))
* **deps:** update dependency defenseunicorns/zarf to v0.33.2 ([#81](https://github.com/defenseunicorns/uds-identity-config/issues/81)) ([0429a6f](https://github.com/defenseunicorns/uds-identity-config/commit/0429a6f9c980118894c490cf763be51e66b0085a))
* **deps:** update docker/login-action action to v3.2.0 ([#88](https://github.com/defenseunicorns/uds-identity-config/issues/88)) ([455e0f6](https://github.com/defenseunicorns/uds-identity-config/commit/455e0f6fe031e8d7b17e911a950ca5036dc276b8))
* **deps:** update google-github-actions/release-please-action action to v4.1.1 ([#84](https://github.com/defenseunicorns/uds-identity-config/issues/84)) ([de67ff4](https://github.com/defenseunicorns/uds-identity-config/commit/de67ff479c9fd38f9bebe8ec63c3658d8552cf54))

## [0.4.3](https://github.com/defenseunicorns/uds-identity-config/compare/v0.4.2...v0.4.3) (2024-05-09)


### Features

* google saml sso ([#79](https://github.com/defenseunicorns/uds-identity-config/issues/79)) ([be8024d](https://github.com/defenseunicorns/uds-identity-config/commit/be8024d2c390e26fe4305b9cb5b9d44a7e3bb7ca))


### Bug Fixes

* **deps:** update all dependencies to v24.0.4 ([#78](https://github.com/defenseunicorns/uds-identity-config/issues/78)) ([575b77e](https://github.com/defenseunicorns/uds-identity-config/commit/575b77e92b74d674e41f7e9333312fe65fa24b26))
* plugin unit test cleanup and jacoco reporting ([#62](https://github.com/defenseunicorns/uds-identity-config/issues/62)) ([c6c3e57](https://github.com/defenseunicorns/uds-identity-config/commit/c6c3e570c6125e328020858ee8db7a760c05b867))


### Miscellaneous

* add additional saml scopes and mappers for gitlab ([#77](https://github.com/defenseunicorns/uds-identity-config/issues/77)) ([6dcc557](https://github.com/defenseunicorns/uds-identity-config/commit/6dcc557c12c9c40a903527689082fd14babe8392))
* **deps:** update actions/checkout action to v4.1.5 ([#80](https://github.com/defenseunicorns/uds-identity-config/issues/80)) ([b37630d](https://github.com/defenseunicorns/uds-identity-config/commit/b37630df6863398efcf043aebbcdc44306aeabf3))
* **deps:** update all dependencies ([#72](https://github.com/defenseunicorns/uds-identity-config/issues/72)) ([6b31373](https://github.com/defenseunicorns/uds-identity-config/commit/6b313730568d6b7d76f37211d555c68d13dee6ec))
* **deps:** update defenseunicorns/uds-common action to v0.4.1 ([#71](https://github.com/defenseunicorns/uds-identity-config/issues/71)) ([0a16a39](https://github.com/defenseunicorns/uds-identity-config/commit/0a16a39da4a4da77730472651de75338b7aaedfa))
* **deps:** update defenseunicorns/uds-common action to v0.4.2 ([#74](https://github.com/defenseunicorns/uds-identity-config/issues/74)) ([ee7bf69](https://github.com/defenseunicorns/uds-identity-config/commit/ee7bf6998ffd67fb19f49e728d1687febee40e52))
* **deps:** update dependency defenseunicorns/uds-core to v0.21.0 ([#11](https://github.com/defenseunicorns/uds-identity-config/issues/11)) ([c921359](https://github.com/defenseunicorns/uds-identity-config/commit/c9213590bb543ec78bbe91cb07af1a088f8291dc))
* **deps:** update dependency defenseunicorns/uds-core to v0.21.1 ([#75](https://github.com/defenseunicorns/uds-identity-config/issues/75)) ([d99f4ff](https://github.com/defenseunicorns/uds-identity-config/commit/d99f4ff052b75c2a0d2c40a78104757ed55f9aab))

## [0.4.2](https://github.com/defenseunicorns/uds-identity-config/compare/v0.4.1...v0.4.2) (2024-04-30)


### Bug Fixes

* custom attribute plugin ([#65](https://github.com/defenseunicorns/uds-identity-config/issues/65)) ([9c6c974](https://github.com/defenseunicorns/uds-identity-config/commit/9c6c9743ed8d4a97dac311b5f09e935d40d6af77))


### Miscellaneous

* **deps:** update actions/checkout action to v4.1.3 ([#25](https://github.com/defenseunicorns/uds-identity-config/issues/25)) ([e26f541](https://github.com/defenseunicorns/uds-identity-config/commit/e26f5413c2ffd749a17e612299722b6a6fa64b8c))
* **deps:** update actions/checkout action to v4.1.4 ([#66](https://github.com/defenseunicorns/uds-identity-config/issues/66)) ([267641d](https://github.com/defenseunicorns/uds-identity-config/commit/267641d3acf28ec9a4958a1479d0c82bda623fdd))
* **deps:** update dependency @commitlint/cli to v19.3.0 ([#64](https://github.com/defenseunicorns/uds-identity-config/issues/64)) ([66ae563](https://github.com/defenseunicorns/uds-identity-config/commit/66ae5635c099c50cf9b6da91f31f9e46311e8acb))
* **deps:** update docker image ghcr.io/defenseunicorns/packages/init to v0.33.1 ([#67](https://github.com/defenseunicorns/uds-identity-config/issues/67)) ([1e7f108](https://github.com/defenseunicorns/uds-identity-config/commit/1e7f10852e9c5cede497ad66ee1a29d4c0f1330d))
* renovate fixes ([#47](https://github.com/defenseunicorns/uds-identity-config/issues/47)) ([b6ab9e0](https://github.com/defenseunicorns/uds-identity-config/commit/b6ab9e05b7629ab525c091bd482179b57ef25460))

## [0.4.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.4.0...v0.4.1) (2024-04-19)


### Features

* added mappers to realm ([53f2660](https://github.com/defenseunicorns/uds-identity-config/commit/53f2660bc2a9a5b920dbe0e20cd90bf9ed07eb1d))
* optional idp configuration ([#58](https://github.com/defenseunicorns/uds-identity-config/issues/58)) ([70324df](https://github.com/defenseunicorns/uds-identity-config/commit/70324df2f26c456669c30da56b8b65c02da22a02))


### Miscellaneous

* update to integration test against main uds-core ([#59](https://github.com/defenseunicorns/uds-identity-config/issues/59)) ([9244b6b](https://github.com/defenseunicorns/uds-identity-config/commit/9244b6bffcf9856f445cdeccab30f1ac4d7151b9))

## [0.4.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.3.6...v0.4.0) (2024-04-16)


### ⚠ BREAKING CHANGES

* depend on keycloak 24

### Features

* cypress integration tests ([#42](https://github.com/defenseunicorns/uds-identity-config/issues/42)) ([12ea0cc](https://github.com/defenseunicorns/uds-identity-config/commit/12ea0ccb0e410f6cc35a2b158bf01dd60f39fa96))
* depend on keycloak 24 ([ed91427](https://github.com/defenseunicorns/uds-identity-config/commit/ed914270395bdce2cd0320a9abacb0501d871309))
* plugin unit tests ([#33](https://github.com/defenseunicorns/uds-identity-config/issues/33)) ([47651d9](https://github.com/defenseunicorns/uds-identity-config/commit/47651d9192cfbaff88a024a6598f1e1bcc989fcd))
* zarf file ([#39](https://github.com/defenseunicorns/uds-identity-config/issues/39)) ([3cc2ee7](https://github.com/defenseunicorns/uds-identity-config/commit/3cc2ee7c065c4acbd6447d0b5ea506300e85fbf3))


### Bug Fixes

* create default openid client scope ([#43](https://github.com/defenseunicorns/uds-identity-config/issues/43)) ([c604d15](https://github.com/defenseunicorns/uds-identity-config/commit/c604d156abb2ddb24bca40747607cb65c3bf5d6e))


### Miscellaneous

* please release config ([#54](https://github.com/defenseunicorns/uds-identity-config/issues/54)) ([b0cab96](https://github.com/defenseunicorns/uds-identity-config/commit/b0cab962a77de56eab6593c21fa526d0248ae63c))
* update codeowners ([#46](https://github.com/defenseunicorns/uds-identity-config/issues/46)) ([bade26d](https://github.com/defenseunicorns/uds-identity-config/commit/bade26dab6f626e10ff6f994c64bab8344ccc534))

## [0.3.6](https://github.com/defenseunicorns/uds-identity-config/compare/v0.3.5...v0.3.6) (2024-03-18)


### Bug Fixes

* register form id robot check ([#34](https://github.com/defenseunicorns/uds-identity-config/issues/34)) ([0007ec1](https://github.com/defenseunicorns/uds-identity-config/commit/0007ec15fb177f99703e5d728bdcd2eb37c0fc5d))

## [0.3.5](https://github.com/defenseunicorns/uds-identity-config/compare/v0.3.4...v0.3.5) (2024-03-14)


### Bug Fixes

* fail if ocsp response fails, get ocsp from cert ([#31](https://github.com/defenseunicorns/uds-identity-config/issues/31)) ([90bc2b1](https://github.com/defenseunicorns/uds-identity-config/commit/90bc2b1e5ed998d71de01be1018b7cade8fcb0d1))


### Miscellaneous

* cleanup misc baby-yoda references ([#28](https://github.com/defenseunicorns/uds-identity-config/issues/28)) ([898505b](https://github.com/defenseunicorns/uds-identity-config/commit/898505b76a80734488edf09a3769b1ac42470072))
* document processes ([#26](https://github.com/defenseunicorns/uds-identity-config/issues/26)) ([33b848e](https://github.com/defenseunicorns/uds-identity-config/commit/33b848e135ff30b27c484abc8462377dcd795b1f))

## [0.3.4](https://github.com/defenseunicorns/uds-identity-config/compare/v0.3.3...v0.3.4) (2024-03-04)


### Bug Fixes

* set -e on sync ([#22](https://github.com/defenseunicorns/uds-identity-config/issues/22)) ([38f3526](https://github.com/defenseunicorns/uds-identity-config/commit/38f352687b31dc6ab76bb32fcc562da8f9cce11f))

## [0.3.3](https://github.com/defenseunicorns/uds-identity-config/compare/v0.3.2...v0.3.3) (2024-03-04)


### Bug Fixes

* account header username ([#19](https://github.com/defenseunicorns/uds-identity-config/issues/19)) ([a05fe97](https://github.com/defenseunicorns/uds-identity-config/commit/a05fe974d7ff8e68dc945f3885e236560de45f85))
* update link ([#20](https://github.com/defenseunicorns/uds-identity-config/issues/20)) ([24f5a01](https://github.com/defenseunicorns/uds-identity-config/commit/24f5a01fa509a522986c69a167c4387c8a2a350c))


### Miscellaneous

* **deps:** update defenseunicorns/uds-common digest to fc12e3a ([#17](https://github.com/defenseunicorns/uds-identity-config/issues/17)) ([ceb5cd1](https://github.com/defenseunicorns/uds-identity-config/commit/ceb5cd1ebe9eb5b01cd9f85321c1f393912245e9))

## [0.3.2](https://github.com/defenseunicorns/uds-identity-config/compare/v0.3.1...v0.3.2) (2024-02-29)


### Bug Fixes

* add default ocsp for CACs ([#15](https://github.com/defenseunicorns/uds-identity-config/issues/15)) ([a9bd62a](https://github.com/defenseunicorns/uds-identity-config/commit/a9bd62a72ed45a62f5ded4a88df80eafb20195dd))

## [0.3.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.3.0...v0.3.1) (2024-02-29)


### Miscellaneous

* **deps:** update gha-deps ([#12](https://github.com/defenseunicorns/uds-identity-config/issues/12)) ([ba59e30](https://github.com/defenseunicorns/uds-identity-config/commit/ba59e30693aaeb7ea2d053a6c8f01d2e5af92bd5))

## [0.3.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.2.1...v0.3.0) (2024-02-28)


### Features

* add truststore to config image ([#5](https://github.com/defenseunicorns/uds-identity-config/issues/5)) ([0f94c4e](https://github.com/defenseunicorns/uds-identity-config/commit/0f94c4e084fb9c45da4910d9c6669a6cb2779991))
* generalize plugin & truststore customization ([#7](https://github.com/defenseunicorns/uds-identity-config/issues/7)) ([5993ee2](https://github.com/defenseunicorns/uds-identity-config/commit/5993ee25cc584aa15aed0d8206418cab94ab4928))

## [0.2.1](https://github.com/defenseunicorns/uds-identity-config/compare/v0.2.0...v0.2.1) (2024-02-22)


### Miscellaneous

* add buildx action ([1e7146e](https://github.com/defenseunicorns/uds-identity-config/commit/1e7146e51e5c028ce260c3a973f51f98a12c1a9b))

## [0.2.0](https://github.com/defenseunicorns/uds-identity-config/compare/v0.1.0...v0.2.0) (2024-02-22)


### Features

* initial commit ([e24a266](https://github.com/defenseunicorns/uds-identity-config/commit/e24a266ec2b50274b5205d51c2fde1b2c130bf18))
* **main:** initial release 0.1.0 ([#7](https://github.com/defenseunicorns/uds-identity-config/issues/7)) ([4e5f710](https://github.com/defenseunicorns/uds-identity-config/commit/4e5f710ddb08865e230d922a1c4443b2422f08e4))


### Miscellaneous

* update codeowners ([83d0c92](https://github.com/defenseunicorns/uds-identity-config/commit/83d0c929f448965032fe2656e1274c65bf09637d))

## 0.1.0 (2024-02-22)


### Features

* initial commit ([e24a266](https://github.com/defenseunicorns/uds-identity-config/commit/e24a266ec2b50274b5205d51c2fde1b2c130bf18))
