# Changelog

## [0.0.8](https://github.com/bucketeer-io/openfeature-js-client-sdk/compare/v0.0.7...v0.0.8) (2026-12-15)


### Build System

* **deps:** bump vite to 7.3.8 and vitest to 3.2.7 [SECURITY] ([#41](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/41)) ([bee11ea](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/bee11eaae1aadf233326f2c8296a9178edb94782))

## [0.0.7](https://github.com/bucketeer-io/openfeature-js-client-sdk/compare/v0.0.6...v0.0.7) (2026-12-11)


### Build System

* **deps:** bump @bucketeer/js-client-sdk to v2.8.0 ([#37](https://github.com/bucketeer-io/openfeature-js-client-sdk/issues/37)) ([4d0017d](https://github.com/bucketeer-io/openfeature-js-client-sdk/commit/4d0017d90a1afa13c1f2bc01aad9e30dab10fab2))

<!-- dependency-changes:start -->

### JS Client SDK Changes

This release also brings the following changes from the underlying JavaScript client SDK.

#### JS Client SDK ([v2.6.1...v2.8.0](https://github.com/bucketeer-io/javascript-client-sdk/compare/v2.6.1...v2.8.0))

##### Features

* add the HOLDOUT evaluation reason ([javascript-client-sdk#366](https://github.com/bucketeer-io/javascript-client-sdk/issues/366))
* export BKTException type and exception classes ([javascript-client-sdk#356](https://github.com/bucketeer-io/javascript-client-sdk/issues/356))
* support SSE for update evaluation ([javascript-client-sdk#333](https://github.com/bucketeer-io/javascript-client-sdk/issues/333))

##### Bug Fixes

* catch errors from evaluation update listeners ([javascript-client-sdk#361](https://github.com/bucketeer-io/javascript-client-sdk/issues/361))
* keep the client working when the evaluation storage fails ([javascript-client-sdk#359](https://github.com/bucketeer-io/javascript-client-sdk/issues/359))
* start the stream or poller after the first fetch, like mobile SDKs ([javascript-client-sdk#364](https://github.com/bucketeer-io/javascript-client-sdk/issues/364))
* **streaming:** give up on streams that only send a server error event ([javascript-client-sdk#362](https://github.com/bucketeer-io/javascript-client-sdk/issues/362))
* **client:** clear evaluation update listeners on destroy ([javascript-client-sdk#338](https://github.com/bucketeer-io/javascript-client-sdk/issues/338))
* keep userAttributesUpdated when a poll reply is skipped as stale ([javascript-client-sdk#352](https://github.com/bucketeer-io/javascript-client-sdk/issues/352))
* **lifecycle:** close a destroy-during-init page-lifecycle race ([javascript-client-sdk#336](https://github.com/bucketeer-io/javascript-client-sdk/issues/336))
* **scheduler:** stop event flush loop from resurrecting after stop() ([javascript-client-sdk#337](https://github.com/bucketeer-io/javascript-client-sdk/issues/337))
* **streaming:** correct stream_evaluations endpoint path ([javascript-client-sdk#348](https://github.com/bucketeer-io/javascript-client-sdk/issues/348))
* **streaming:** make polling fallback unconditional ([javascript-client-sdk#347](https://github.com/bucketeer-io/javascript-client-sdk/issues/347))
* **streaming:** reclassify body-dependent 4xx statuses (400, 413, 422) ([javascript-client-sdk#343](https://github.com/bucketeer-io/javascript-client-sdk/issues/343))

##### Miscellaneous

* **example:** add polling/streaming mode toggle and status panel ([javascript-client-sdk#349](https://github.com/bucketeer-io/javascript-client-sdk/issues/349))
* **example:** improve example app for more easy testing ([javascript-client-sdk#321](https://github.com/bucketeer-io/javascript-client-sdk/issues/321))

##### Build System

* **deps:** bump build-patch group to v7.3.7 [SECURITY] ([javascript-client-sdk#353](https://github.com/bucketeer-io/javascript-client-sdk/issues/353))
* **deps:** bump build-patch ([javascript-client-sdk#344](https://github.com/bucketeer-io/javascript-client-sdk/issues/344))
* **deps:** bump build-patch group to v7.3.5 [SECURITY] ([javascript-client-sdk#330](https://github.com/bucketeer-io/javascript-client-sdk/issues/330))

<!-- dependency-changes:end -->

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
