# Changelog

## [0.0.7](https://github.com/bucketeer-io/openfeature-js-client-sdk/compare/v0.0.6...v0.0.7) (2026-12-11)


### Build System

* **deps:** bump @bucketeer/js-client-sdk to v2.8.0 ([#37](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/37)) ([4d0017d](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/4d0017d90a1afa13c1f2bc01aad9e30dab10fab2))

## [0.0.6](https://github.com/bucketeer-io/openfeature-js-client-sdk/compare/v0.0.5...v0.0.6) (2026-05-26)


### Miscellaneous

* update @bucketeer/js-client-sdk to 2.6.1 ([#28](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/28)) ([5032e2a](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/5032e2a0d3014e03e1810414ffc076ff4fe16c7a))

## [0.0.5](https://github.com/bucketeer-io/openfeature-js-client-sdk/compare/v0.0.4...v0.0.5) (2026-04-06)


### Features

* support react & react native ([#14](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/14)) ([0cd7169](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/0cd71699682512ec4414352ea2522e3b3198f7da))


### Bug Fixes

* can not use defineBKTConfig to setup ReactNative provider ([#25](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/25)) ([c259b1c](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/c259b1c3106976d13b1862dbf9f568dfc2478cea))


### Miscellaneous

* enhancing type safety in resolveObjectEvaluation ([#18](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/18)) ([eb69c86](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/eb69c8611a8436318524bb8222c23c84633a1d74))
* **examples:** add React & React native provider example  ([#15](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/15)) ([21cc286](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/21cc286186e83ef3d9e2d7ce730ecf4ca80d53a9))
* update reason handling ([#19](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/19)) ([848110d](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/848110d55d809a10642aa45bed05a61390776371))

## [0.0.4](https://github.com/bucketeer-io/openfeature-js-client-sdk/compare/v0.0.3...v0.0.4) (2025-12-23)

### Features

* add fixed 5-second evaluation event deduplication ([#298](https://github.com/bucketeer-io/javascript-client-sdk/issues/298)) ([f336314](https://github.com/bucketeer-io/javascript-client-sdk/commit/f3363146275b4f4d67dc1e9b7de6b20a8dbb5270))


### Bug Fixes

* duplicate event submissions when sendEvents is called multiple times concurrently ([#296](https://github.com/bucketeer-io/javascript-client-sdk/issues/296)) ([3d582f8](https://github.com/bucketeer-io/javascript-client-sdk/commit/3d582f8ba308352c918b2668495e59c002017607))


### Build System

* update js sdk to 2.5.0 ([#16](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/16)) ([8c19ff6](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/8c19ff6e0a39d6a279d2162839faa7ad8ff6d809))

## [0.0.3](https://github.com/bucketeer-io/openfeature-js-client-sdk/compare/v0.0.2...v0.0.3) (2025-11-19)


### Features

* add auto page lifecycle for flushing events to prevent data loss ([#271](https://github.com/bucketeer-io/javascript-client-sdk/issues/271)) ([9c4b6e5](https://github.com/bucketeer-io/javascript-client-sdk/commit/9c4b6e550d488c755eeeb639b2b5cc9b3f52fd92))


### Bug Fixes

* cache is not being updated after the second poll in some cases ([#268](https://github.com/bucketeer-io/javascript-client-sdk/issues/268)) ([a190e12](https://github.com/bucketeer-io/javascript-client-sdk/commit/a190e126166bc088d121f0c1f1a79ea841481e0d))


### Miscellaneous

* auto retry on deployment-related 499 errors ([#265](https://github.com/bucketeer-io/javascript-client-sdk/issues/265)) ([e924bff](https://github.com/bucketeer-io/javascript-client-sdk/commit/e924bffd5e35f7461fbff0f27f6e0ed185f999b6))

### Build System

* **deps:** update @bucketeer/js-client-sdk peer dependency range ([#12](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/12)) ([8b6975f](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/8b6975f4c75202db969e59a4b797d4cc5827dd72))

## [0.0.2](https://github.com/bucketeer-io/openfeature-js-client-sdk/compare/v0.0.1...v0.0.2) (2025-11-18)


### Bug Fixes

* uncaught reference error for  __BKT_SDK_VERSION__ in build output ([#8](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/8)) ([58b69ce](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/58b69ce3f91f73d1bf656756ab5f41b83c994e1c))

## [0.0.1](https://github.com/bucketeer-io/openfeature-js-client-sdk/compare/v0.0.1...v0.0.1) (2025-06-17)


### Features

* openfeature provider implementation ([#7](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/7)) ([08c3d6e](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/08c3d6ebe64bc65caafb1dc063c04ba4cda390c4))
