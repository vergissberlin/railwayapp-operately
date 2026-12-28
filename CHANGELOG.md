# Changelog

## [0.2.5](https://github.com/vergissberlin/railwayapp-operately/compare/railwayapp-operately-v0.2.4...railwayapp-operately-v0.2.5) (2026-12-28)


### Chores

* **deps:** update operately/operately docker tag to v1.12.0 ([#16](https://github.com/vergissberlin/railwayapp-operately/issues/16)) ([3fb926a](https://github.com/vergissberlin/railwayapp-operately/commit/3fb926abfa64e3499567b3e896f2987adc1201f6))

## [0.2.4](https://github.com/vergissberlin/railwayapp-operately/compare/railwayapp-operately-v0.2.3...railwayapp-operately-v0.2.4) (2026-11-30)


### Chores

* **deps:** update operately/operately docker tag to v1.11.0 ([#14](https://github.com/vergissberlin/railwayapp-operately/issues/14)) ([0aee272](https://github.com/vergissberlin/railwayapp-operately/commit/0aee27255b86f9acdde7fe45d935a46c00289d06))
* **deps:** update postgres docker tag to v18.7 ([#12](https://github.com/vergissberlin/railwayapp-operately/issues/12)) ([3b25610](https://github.com/vergissberlin/railwayapp-operately/commit/3b25610bb8a6dc4c5165fd76f2b3228424b8c1eb))

## [0.2.3](https://github.com/vergissberlin/railwayapp-operately/compare/railwayapp-operately-v0.2.2...railwayapp-operately-v0.2.3) (2026-10-28)


### Chores

* **deps:** update operately/operately docker tag to v1.10.0 ([#7](https://github.com/vergissberlin/railwayapp-operately/issues/7)) ([8c0b02e](https://github.com/vergissberlin/railwayapp-operately/commit/8c0b02ee6c4526639074c9ddd30b488f61403f59))

## [0.2.2](https://github.com/vergissberlin/railwayapp-operately/compare/railwayapp-operately-v0.2.1...railwayapp-operately-v0.2.2) (2026-10-28)


### Bug Fixes

* bake empty CERT_* defaults into the image so deploys need no CERT variables ([#10](https://github.com/vergissberlin/railwayapp-operately/issues/10)) ([a1ec13e](https://github.com/vergissberlin/railwayapp-operately/commit/a1ec13ed6e99d870c964e878a258ce7000788421))


### Documentation

* add template forum link ([#8](https://github.com/vergissberlin/railwayapp-operately/issues/8)) ([9612e28](https://github.com/vergissberlin/railwayapp-operately/commit/9612e2867edbcb1c3c6af3f92bf8f2cadaa2e787))

## [0.2.1](https://github.com/vergissberlin/railwayapp-operately/compare/railwayapp-operately-v0.2.0...railwayapp-operately-v0.2.1) (2026-08-20)


### Bug Fixes

* run migrations via a real predeploy script, document CERT_* requirement ([8beae65](https://github.com/vergissberlin/railwayapp-operately/commit/8beae65469893aa01d90bcb1d5f9a8cd36ca3987))


### Documentation

* add Railway deploy button code ([56cc5c7](https://github.com/vergissberlin/railwayapp-operately/commit/56cc5c71dbfde32df9fa07095120238f59f3e904))
* trim README under Railway's 10000-char templatePublish limit ([5fe0fa6](https://github.com/vergissberlin/railwayapp-operately/commit/5fe0fa69b6146bc5830c07c1ebf0f83985001bb0))

## [0.2.0](https://github.com/vergissberlin/railwayapp-operately/compare/railwayapp-operately-v0.1.0...railwayapp-operately-v0.2.0) (2026-08-20)


### Features

* add Railway template for Operately ([a96a2f6](https://github.com/vergissberlin/railwayapp-operately/commit/a96a2f622c47dc3a4098eb681edcb12e95411dac))


### Bug Fixes

* add badge metadata, fix local dev compose and README sections ([db6b645](https://github.com/vergissberlin/railwayapp-operately/commit/db6b645a9d0073dbb72b2d5482996462c1e16605))
* create nobody-owned /media/certs for SiteEncrypt's CERT_DB_DIR ([74581fa](https://github.com/vergissberlin/railwayapp-operately/commit/74581fa1e5eb476e946cfa159620dac5982d2ec5))
* move CERT_DB_DIR off the /media volume mount ([e7fd704](https://github.com/vergissberlin/railwayapp-operately/commit/e7fd704ca775a47fc41591c766cffc936fecd468))
* preDeployCommand must be a single array element on Railway ([d5eb272](https://github.com/vergissberlin/railwayapp-operately/commit/d5eb272dc71d7f441c4a13ea5480e4609d03808c))


### Documentation

* add shared template footer ([9a55004](https://github.com/vergissberlin/railwayapp-operately/commit/9a55004eee76669a43a7d7183b04d0933720cd23))


### Chores

* **deps:** update postgres docker tag to v18 ([0d37c77](https://github.com/vergissberlin/railwayapp-operately/commit/0d37c771e338dfd7dcf5c3d56f9136f6547732a7))
* **deps:** update postgres docker tag to v18 ([2309c44](https://github.com/vergissberlin/railwayapp-operately/commit/2309c44b447437adb9237e6787a5908f76d80b1b))

## Changelog

All notable changes to this project will be documented in this file.
