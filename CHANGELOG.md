# Changelog

## [3.0.5](https://github.com/meysam81/timeframe/compare/v3.0.4...v3.0.5) (2026-12-28)


### Build & Dependencies

* **deps:** update pre-commit hook astral-sh/ruff-pre-commit to v0.17.7 ([#123](https://github.com/meysam81/timeframe/issues/123)) ([456c127](https://github.com/meysam81/timeframe/commit/456c12724b58e04ab61f5cba07a912e182cb3a79))
* **deps:** update zizmorcore/zizmor-action action to v0.9.2 ([#124](https://github.com/meysam81/timeframe/issues/124)) ([6e2365b](https://github.com/meysam81/timeframe/commit/6e2365bc4e6e1b014873855c36e3fdc2a9b9521e))

## [3.0.4](https://github.com/meysam81/timeframe/compare/v3.0.3...v3.0.4) (2026-12-27)


### Bug Fixes

* apply every cut when a batch is subtracted from a frame ([#122](https://github.com/meysam81/timeframe/issues/122)) ([abb2583](https://github.com/meysam81/timeframe/commit/abb25834bf66be3ce71edb28fbab03aab04d520c))
* **deps-security:** update dependency pytest to v9 [security] ([#99](https://github.com/meysam81/timeframe/issues/99)) ([3307662](https://github.com/meysam81/timeframe/commit/3307662c3371a4f634f3ae75b8fc4d7cf1145a33))
* flatten split frames during batch subtraction ([#120](https://github.com/meysam81/timeframe/issues/120)) ([1ef3047](https://github.com/meysam81/timeframe/commit/1ef3047e49c1f8002bbf799f7232922614864f87))


### Build & Dependencies

* **deps:** update actions/checkout action to v7 ([#93](https://github.com/meysam81/timeframe/issues/93)) ([68562e9](https://github.com/meysam81/timeframe/commit/68562e9219c74086fc36b176c512dd01d12ec276))
* **deps:** update actions/dependency-review-action action to v5 ([#91](https://github.com/meysam81/timeframe/issues/91)) ([1a148a3](https://github.com/meysam81/timeframe/commit/1a148a3e0ebadc46289b16095d2417c68f3476f5))
* **deps:** update actions/setup-python action to v7 ([#94](https://github.com/meysam81/timeframe/issues/94)) ([0b2750c](https://github.com/meysam81/timeframe/commit/0b2750ce3ebb094a8c46802e68cd01c94fcccc7f))
* **deps:** update actions/upload-artifact action to v7 ([#105](https://github.com/meysam81/timeframe/issues/105)) ([669acef](https://github.com/meysam81/timeframe/commit/669acefb5ac316fb175e60f6ca95fdab4b0d2b48))
* **deps:** update codecov/codecov-action action to v7 ([#92](https://github.com/meysam81/timeframe/issues/92)) ([585764d](https://github.com/meysam81/timeframe/commit/585764ddf1c5bc57a4d84cfa7e29697080bbaf66))
* **deps:** update endbug/add-and-commit action to v11 ([#96](https://github.com/meysam81/timeframe/issues/96)) ([0e71906](https://github.com/meysam81/timeframe/commit/0e71906c75c8edf4715ea85d9863388e55492dd0))
* **deps:** update github/codeql-action action to v4 ([#82](https://github.com/meysam81/timeframe/issues/82)) ([c4d0608](https://github.com/meysam81/timeframe/commit/c4d06083e2970137081d191b7ebc9f62ad6ae1fb))
* **deps:** update github/codeql-action action to v4.39.6 ([#110](https://github.com/meysam81/timeframe/issues/110)) ([cd11baa](https://github.com/meysam81/timeframe/commit/cd11baa330dec8378823c1475ceaa78a7313213b))
* **deps:** update pre-commit hook pre-commit/pre-commit-hooks to v6 ([#113](https://github.com/meysam81/timeframe/issues/113)) ([6b04710](https://github.com/meysam81/timeframe/commit/6b047101cdd432743fef1501961aa79fcb668109))
* **deps:** update pre-commit hooks ([#108](https://github.com/meysam81/timeframe/issues/108)) ([04ef0db](https://github.com/meysam81/timeframe/commit/04ef0db11d62fc2fbdc519b8ca42efffc488e574))


### Chores

* sponsor through GitHub Sponsors and Buy Me a Coffee only ([#116](https://github.com/meysam81/timeframe/issues/116)) ([668f0c2](https://github.com/meysam81/timeframe/commit/668f0c2f80c7ea06c46afbf3020a1d08d1987222))


### CI

* **pre-commit:** drop check-byte-order-marker, removed in pre-commit-hooks v6 ([#118](https://github.com/meysam81/timeframe/issues/118)) ([8f9da45](https://github.com/meysam81/timeframe/commit/8f9da45268b3515c5de38af3998dfd58e8ad1841))
* renovate on the shared preset, release with release-please instead of semantic-release ([#97](https://github.com/meysam81/timeframe/issues/97)) ([d2463dc](https://github.com/meysam81/timeframe/commit/d2463dc6f935a0457dd52f58fb55988a5b9896a0))
* **renovate:** keep the tests runner on ubuntu-24.04 ([#119](https://github.com/meysam81/timeframe/issues/119)) ([10289a6](https://github.com/meysam81/timeframe/commit/10289a61b113b175bc51f6ee6de3a864a71f5c5d))
* run the tests on ubuntu-24.04 so Python 3.8 and 3.9 still install ([#115](https://github.com/meysam81/timeframe/issues/115)) ([1267d2b](https://github.com/meysam81/timeframe/commit/1267d2b7d56e5129c0a6a20138bb4e474b7bd6f0))
* test every pull request and gate merges on one required check ([#121](https://github.com/meysam81/timeframe/issues/121)) ([2a16848](https://github.com/meysam81/timeframe/commit/2a1684868c50efec8709c115f1db1958cbcbacb9))


### Documentation

* rewrite the README around what TimeFrame does, add CONTRIBUTING and SECURITY ([#114](https://github.com/meysam81/timeframe/issues/114)) ([0a6866c](https://github.com/meysam81/timeframe/commit/0a6866c83d47e65e0dca487e2cbd20fdb628fd3b))
