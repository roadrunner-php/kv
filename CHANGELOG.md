# Changelog

## [4.5.3](https://github.com/roadrunner-php/kv/compare/v4.5.2...v4.5.3) (2026-12-16)


### Documentation

* add the Codecov badge ([#68](https://github.com/roadrunner-php/kv/issues/68)) ([256c487](https://github.com/roadrunner-php/kv/commit/256c487cc0ecdea3f6038411f83b3ac75d33ddd6))


### Code Refactoring

* move Psalm to vendor-bin and upgrade to Psalm 7 ([#60](https://github.com/roadrunner-php/kv/issues/60)) ([69ed0e6](https://github.com/roadrunner-php/kv/commit/69ed0e6c675487f4b822c95d17eb618f8c865df8))

## [4.5.2](https://github.com/roadrunner-php/kv/compare/v4.5.1...v4.5.2) (2026-11-03)


### Bug Fixes

* accept digit-only and int cache keys ([#57](https://github.com/roadrunner-php/kv/issues/57)) ([056450d](https://github.com/roadrunner-php/kv/commit/056450d57cccb2f774ce02d2d09c439726a474a2)), closes [#56](https://github.com/roadrunner-php/kv/issues/56)

## [4.5.1](https://github.com/roadrunner-php/kv/compare/v4.5.0...v4.5.1) (2026-10-19)


### Bug Fixes

* require roadrunner/roadrunner instead of spiral/roadrunner ([7c9c18e](https://github.com/roadrunner-php/kv/commit/7c9c18eeebcc127121448ead269206daf18dc69f))

## [4.5.0](https://github.com/roadrunner-php/kv/compare/v4.4.0...v4.5.0) (2026-10-10)


### Features

* rename the package to roadrunner/kv ([eb386a0](https://github.com/roadrunner-php/kv/commit/eb386a0e02febdee1b8c255380968e73fba4d7e4))
* support RoadRunner v3 ([cf9860e](https://github.com/roadrunner-php/kv/commit/cf9860efe1367af6a5a0806ccadb394076aa07a3))

## [4.4.0](https://github.com/roadrunner-php/kv/compare/v4.3.1...v4.4.0) (2026-10-09)


### Features

* migrate tests to Testo, require PHP 8.2 ([#50](https://github.com/roadrunner-php/kv/issues/50)) ([12d1914](https://github.com/roadrunner-php/kv/commit/12d1914a914bbbf7934af24234951a17e48d9331))


### Bug Fixes

* throw SerializationException when ext-igbinary fails to serialize ([63e04e8](https://github.com/roadrunner-php/kv/commit/63e04e80120548d86b05f8972f64797c3baf8f56))


### Documentation

* refresh README header, badges and installation ([#47](https://github.com/roadrunner-php/kv/issues/47)) ([e8ac855](https://github.com/roadrunner-php/kv/commit/e8ac855126fd96c76b0947d3db1c510f9c67c368))


### Code Refactoring

* add #[\Override] to overriding methods ([#53](https://github.com/roadrunner-php/kv/issues/53)) ([63e04e8](https://github.com/roadrunner-php/kv/commit/63e04e80120548d86b05f8972f64797c3baf8f56))
