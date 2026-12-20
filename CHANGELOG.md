# Changelog

## [3.0.1](https://github.com/graycoreio/github-actions/compare/v3.0.0...v3.0.1) (2026-12-20)


### Bug Fixes

* **angular-universal-vercel:** upload the deployment as a single tarball ([#46](https://github.com/graycoreio/github-actions/issues/46)) ([9e7b256](https://github.com/graycoreio/github-actions/commit/9e7b25674f19d91aba03df8e576a8db00da5da2e))

## [3.0.0](https://github.com/graycoreio/github-actions/compare/v2.7.0...v3.0.0) (2026-11-23)


### ⚠ BREAKING CHANGES

* **clear-old-nx-cache:** the clear-old-nx-cache action has been removed.

### Features

* **angular-universal-vercel:** add static_routes and static_not_found_page inputs ([2524b7c](https://github.com/graycoreio/github-actions/commit/2524b7c69f7dd9c9fa52d8d8a942a01eb9407a17))
* **angular-universal-vercel:** cache hashed build files as immutable in static mode ([505d73b](https://github.com/graycoreio/github-actions/commit/505d73b3121bbceff5e4373e3e8dcbda0c3e302d))
* **clear-old-nx-cache:** remove action ([9550981](https://github.com/graycoreio/github-actions/commit/9550981c486f5a1793a6ffc2828a313e4ed831ea))

## [2.7.0](https://github.com/graycoreio/github-actions/compare/v2.6.0...v2.7.0) (2026-11-01)


### Features

* **angular-universal-vercel:** use ghcr image ([d6e755a](https://github.com/graycoreio/github-actions/commit/d6e755a56bde61db649ef08e4a1a92cd825f6ac7))

## [2.6.0](https://github.com/graycoreio/github-actions/compare/v2.5.1...v2.6.0) (2026-07-17)


### Features

* **angular-universal-vercel:** allow static app deploys ([fe14abe](https://github.com/graycoreio/github-actions/commit/fe14abe5d400ff99c2ee85a1429f184a39df4461))
* **angular-universal-vercel:** handle backwards compatible inputs ([5c09887](https://github.com/graycoreio/github-actions/commit/5c09887259d311b1e0efb08c6ded03067c9c4dd6))
* **angular-universal-vercel:** remove public from vercel.json ([f60e8fe](https://github.com/graycoreio/github-actions/commit/f60e8fed31549050ec68434be4fbf78a56bf528a))
* **angular-universal-vercel:** upgrade to node 24 ([42e2311](https://github.com/graycoreio/github-actions/commit/42e2311777edc5fccfd800c859bea9d8672c2ec2))
* upgrade to release-please v5 ([b224365](https://github.com/graycoreio/github-actions/commit/b2243653e9de002fbfe7e91ee37a58ad78adbe63))

## [2.5.1](https://github.com/graycoreio/github-actions/compare/v2.5.0...v2.5.1) (2026-05-29)


### Bug Fixes

* **setup-node:** cannot install npm into system folder ([#19](https://github.com/graycoreio/github-actions/issues/19)) ([0874b0c](https://github.com/graycoreio/github-actions/commit/0874b0c34017c2e6655df66d431630d8e3d2890f))

## [2.5.0](https://github.com/graycoreio/github-actions/compare/v2.4.0...v2.5.0) (2026-05-12)


### Features

* **setup-node:** add npm version to stamp cache key ([#16](https://github.com/graycoreio/github-actions/issues/16)) ([58985a3](https://github.com/graycoreio/github-actions/commit/58985a38360c5f4e73ef2e42e982eed728988e2d))
* **setup-node:** change default working dir to `'.'` ([#13](https://github.com/graycoreio/github-actions/issues/13)) ([251e194](https://github.com/graycoreio/github-actions/commit/251e194d60130c379a648ec8087e137288e67c62))
* **setup-node:** make installing configurable and on by default ([90cde2e](https://github.com/graycoreio/github-actions/commit/90cde2e0d665ecc6aa0df06f43af0929c91eec2e))
* **setup-node:** only upgrade npm if version is specified ([#15](https://github.com/graycoreio/github-actions/issues/15)) ([3392c78](https://github.com/graycoreio/github-actions/commit/3392c780e11fd4eefff3b496f39832c71e645fb0))
* **setup-node:** prevent cache save on pull_request_target ([c45d57f](https://github.com/graycoreio/github-actions/commit/c45d57f072a4f03dd09b778972c309d438a27af3))
* **setup-node:** upgrade to actions/setup-node@v6 ([9fbcb8b](https://github.com/graycoreio/github-actions/commit/9fbcb8b880a6f242eb169163c1e13aef4902edeb))
* **setup-node:** use npm version command output for stamp cache key ([#17](https://github.com/graycoreio/github-actions/issues/17)) ([f759918](https://github.com/graycoreio/github-actions/commit/f75991884173cb56c9b87deb296ab425146dd201))


### Bug Fixes

* **setup-node:** calculate npm verion in cache-key ([551b54f](https://github.com/graycoreio/github-actions/commit/551b54f1839da682bc5ff080af967a9d586c3f1a))
* **setup-node:** only skip npm ci on stamp cache ([4baea06](https://github.com/graycoreio/github-actions/commit/4baea06c2b7a774888bd256d52dba4a9fb624848))

## [2.4.0](https://github.com/graycoreio/github-actions/compare/v2.3.0...v2.4.0) (2026-05-08)


### Features

* **setup-node:** add `npm-version` input ([#11](https://github.com/graycoreio/github-actions/issues/11)) ([022be38](https://github.com/graycoreio/github-actions/commit/022be38737b57dbbea63fa6dd09d960c3c45b414))

## [2.3.0](https://github.com/graycoreio/github-actions/compare/v2.2.0...v2.3.0) (2025-11-30)


### Features

* add `upload-algolia-index` action ([#9](https://github.com/graycoreio/github-actions/issues/9)) ([bdc1bf2](https://github.com/graycoreio/github-actions/commit/bdc1bf21d449d5629f930793e3d11e3158098d6e))
* **angular-universal-vercel:** add support for AngularNodeAppEngine in v20 ([680a490](https://github.com/graycoreio/github-actions/commit/680a490e9c1f1e56821a33bd30ca158d3cec078f))
* **set-versions-from-root:** set versions for dependencies ([75453cd](https://github.com/graycoreio/github-actions/commit/75453cdb5c238adb5a25ed2142a9fcda96dd9f59))

## [2.2.0](https://github.com/graycoreio/github-actions/compare/v2.1.0...v2.2.0) (2025-03-31)


### Features

* **angular-universal-vercel:** properly handle angular 18/19 inputs ([b660fc4](https://github.com/graycoreio/github-actions/commit/b660fc498f63ae32398350903cf22bc218fdb70a))


### Bug Fixes

* **angular-universal-vercel:** replace echo w/ implementation ([5e2f1b8](https://github.com/graycoreio/github-actions/commit/5e2f1b89fe88b02bc563d28345ebd6d7c01cefda))

## [2.1.0](https://github.com/graycoreio/github-actions/compare/v2.0.0...v2.1.0) (2025-03-27)


### Features

* **lighthouse-ci:** add github action for lighthouse ci ([#6](https://github.com/graycoreio/github-actions/issues/6)) ([13671e4](https://github.com/graycoreio/github-actions/commit/13671e46c75d5cbc5810aae067b4765195c67bc1))

## [2.0.0](https://github.com/graycoreio/github-actions/compare/v1.0.0...v2.0.0) (2025-03-25)


### ⚠ BREAKING CHANGES

* **set-versions-from-root:** upgrade to node20

### Features

* add an action to deploy a static site to vercel ([26dc9ad](https://github.com/graycoreio/github-actions/commit/26dc9adc268c2f20243e975832757c1b278ac3f2))
* add clear-old-nx-cache action ([9e1e2f4](https://github.com/graycoreio/github-actions/commit/9e1e2f47d41f133a637f65cc85aa4610a033dd1e))
* add setup-node action ([0cbd308](https://github.com/graycoreio/github-actions/commit/0cbd308612548499d555e000eed87b3ab0f56e88))
* allow inlined CSS and lazy-loaded modules to work ([b668e27](https://github.com/graycoreio/github-actions/commit/b668e273c52addd8270709d8d4456e85ad2dd570))
* **angular-universal-vercel-wflw-run:** add ([d72de17](https://github.com/graycoreio/github-actions/commit/d72de1701bcb0ebcbba357c02cdbcc79a6d538d6))
* **angular-universal-vercel-wflw-run:** create ([1295570](https://github.com/graycoreio/github-actions/commit/129557013fe98723bda34249e05a4980bc339a4e))
* **angular-universal-vercel:** add support for ng 17 ([b146b4d](https://github.com/graycoreio/github-actions/commit/b146b4dcbd742f5beb1b3ccb616b625af75147d9))
* **angular-universal-vercel:** add url output and upgrade to node:20 ([8d24837](https://github.com/graycoreio/github-actions/commit/8d24837e7c6eb79b8bb77d8aadea76764f818156))
* **angular-universal-vercel:** adds action to deploy universal to vercel ([b168c96](https://github.com/graycoreio/github-actions/commit/b168c96adc32d37664a081d7dc1dc758d602902d))
* **angular-universal-vercel:** dont wait for completion ([707bb20](https://github.com/graycoreio/github-actions/commit/707bb2092fe32c7397add4c94324f58d0103a104))
* **angular-universal-vercel:** make prod not required and default false ([7867fbd](https://github.com/graycoreio/github-actions/commit/7867fbd1a4649804d19befaa930e493e6c52e233))
* **angular-universal-vercel:** update default angular version ([e43bfc6](https://github.com/graycoreio/github-actions/commit/e43bfc60c45cd9631ac629ca66dfd58a99f5c11f))
* **angular-universal-versl:** include json files ([144f60b](https://github.com/graycoreio/github-actions/commit/144f60b5b373bbf2480d5e0ef2d926fbf4141cd0))
* **clear-old-nx-cache:** add support for configuring cache directory ([#3](https://github.com/graycoreio/github-actions/issues/3)) ([b309c1e](https://github.com/graycoreio/github-actions/commit/b309c1ed906e0db391e45ff8462806f374a1bcf7))
* **set-versions-from-root:** add action ([f41088c](https://github.com/graycoreio/github-actions/commit/f41088cbbee654437dce1a5563f26ee3de008b81))
* **setup-node:** add a working-dir variable ([6a585ea](https://github.com/graycoreio/github-actions/commit/6a585ea6044fbbe2fc5c35f931af1820118fb89e))
* **setup-node:** add registry-url ([1856d96](https://github.com/graycoreio/github-actions/commit/1856d966558c5bb6ab49aa8211e8815d50553968))


### Bug Fixes

* **angular-universal-vercel-wflw-run:** compat with actions/github-script@v7 ([548606c](https://github.com/graycoreio/github-actions/commit/548606cdac5114f2e5c8a050a508cc61116d9a95))
* **angular-universal-vercel:** remove extraneous character ([9b1f67f](https://github.com/graycoreio/github-actions/commit/9b1f67f9d3af919a41f8c1e57415e391e88fddd2))
* **angular-universal-vercel:** working entrypoint ([b271afa](https://github.com/graycoreio/github-actions/commit/b271afaad7ff9078995d42d21ed8411d6760c048))


### Miscellaneous Chores

* **set-versions-from-root:** upgrade to node20 ([606cdeb](https://github.com/graycoreio/github-actions/commit/606cdeb904ee2b9b42110037cb0f1b0e6e9a956f))
