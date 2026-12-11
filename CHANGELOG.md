# Changelog

## [1.10.2](https://github.com/bmf-san/gohan/compare/v1.10.1...v1.10.2) (2026-12-11)


### Bug Fixes

* **deps:** bump Go toolchain to 1.26.12 to patch stdlib vulnerabilities ([#219](https://github.com/bmf-san/gohan/issues/219)) ([dc6b62c](https://github.com/bmf-san/gohan/commit/dc6b62c02e9be8962221ec0c63d94a8e1c6b9f95))


### Documentation

* drop the source link from the bmf-tech.com row in the README ([#217](https://github.com/bmf-san/gohan/issues/217)) ([aa01139](https://github.com/bmf-san/gohan/commit/aa011395ee5d5f9a095446aba7d093896d4a447e))

## [1.10.1](https://github.com/bmf-san/gohan/compare/v1.10.0...v1.10.1) (2026-12-07)


### Continuous Integration

* run PR automation on pull_request instead of pull_request_target ([#215](https://github.com/bmf-san/gohan/issues/215)) ([4899567](https://github.com/bmf-san/gohan/commit/48995675fcd7b9146c0088878f71a8b8c85aa643))

## [1.10.0](https://github.com/bmf-san/gohan/compare/v1.9.0...v1.10.0) (2026-11-25)


### Features

* expose glossary terms per article in site data ([#213](https://github.com/bmf-san/gohan/issues/213)) ([6b8be4b](https://github.com/bmf-san/gohan/commit/6b8be4b2e112f9d074038ad73607bd716528504a))

## [1.9.0](https://github.com/bmf-san/gohan/compare/v1.8.0...v1.9.0) (2026-11-25)


### Features

* add glossary site plugin ([#212](https://github.com/bmf-san/gohan/issues/212)) ([35d0302](https://github.com/bmf-san/gohan/commit/35d030292d68837f4eb9895fd11d377409b3d95b))


### Bug Fixes

* **deps:** bump Go toolchain to 1.26.11 to patch stdlib vulnerabilities ([#210](https://github.com/bmf-san/gohan/issues/210)) ([f1cd1c6](https://github.com/bmf-san/gohan/commit/f1cd1c62eee67a1eabc2bc2cb91f89eb840d0a42))


### Build System

* **deps:** bump github.com/yuin/goldmark from 1.8.6 to 1.8.7 ([#208](https://github.com/bmf-san/gohan/issues/208)) ([5ddba18](https://github.com/bmf-san/gohan/commit/5ddba18376c0b4ad1a5e63845c811c4ca6f715ef))
* **deps:** bump golang.org/x/image from 0.47.0 to 0.48.0 ([#209](https://github.com/bmf-san/gohan/issues/209)) ([0517486](https://github.com/bmf-san/gohan/commit/0517486a6b64a25824ff93ae9947a60d48ff910b))

## [1.8.0](https://github.com/bmf-san/gohan/compare/v1.7.0...v1.8.0) (2026-11-06)


### Features

* exclude pages marked noindex from sitemap.xml ([#205](https://github.com/bmf-san/gohan/issues/205)) ([ddeabb4](https://github.com/bmf-san/gohan/commit/ddeabb472299dfde901bffe645c027abf9924f22))


### Bug Fixes

* **deps:** bump Go toolchain to 1.26.10 to patch stdlib vulnerabilities ([#206](https://github.com/bmf-san/gohan/issues/206)) ([e7330b3](https://github.com/bmf-san/gohan/commit/e7330b36da301189efe0e7d2d85a94bcc6e7962c))


### Build System

* **deps:** bump golang.org/x/image from 0.46.0 to 0.47.0 ([#204](https://github.com/bmf-san/gohan/issues/204)) ([40d6c58](https://github.com/bmf-san/gohan/commit/40d6c58aa1354bffc21fad76d960b2406b339169))

## [1.7.0](https://github.com/bmf-san/gohan/compare/v1.6.0...v1.7.0) (2026-09-21)


### Features

* move OGP image generation into an asset plugin ([#203](https://github.com/bmf-san/gohan/issues/203)) ([82f96ef](https://github.com/bmf-san/gohan/commit/82f96ef12590fd89c60c415465f9d3885383bafd))


### Bug Fixes

* **deps:** bump Go toolchain to 1.26.6 to patch stdlib vulnerabilities ([#201](https://github.com/bmf-san/gohan/issues/201)) ([66aee9f](https://github.com/bmf-san/gohan/commit/66aee9fe1b906dcb71ebe173b261de04d416a514))


### Build System

* **deps:** bump actions/labeler from 6 to 7 ([#196](https://github.com/bmf-san/gohan/issues/196)) ([6a8151d](https://github.com/bmf-san/gohan/commit/6a8151de4a1e14ccdb398bbe7c7c30fe19107d49))
* **deps:** bump actions/setup-go from 6 to 7 ([#195](https://github.com/bmf-san/gohan/issues/195)) ([9ac5a60](https://github.com/bmf-san/gohan/commit/9ac5a60421090288c6ea2aac22a18215397aec2d))
* **deps:** bump actions/setup-node from 6 to 7 ([#194](https://github.com/bmf-san/gohan/issues/194)) ([7ef6e0e](https://github.com/bmf-san/gohan/commit/7ef6e0ee40ef5e3e708a194551b071b8b0920dda))
* **deps:** bump github.com/yuin/goldmark from 1.8.2 to 1.8.4 ([#193](https://github.com/bmf-san/gohan/issues/193)) ([628649f](https://github.com/bmf-san/gohan/commit/628649ff2db237abab79a1f147e6ca04d1d1ff34))
* **deps:** bump github.com/yuin/goldmark from 1.8.4 to 1.8.5 ([#197](https://github.com/bmf-san/gohan/issues/197)) ([4d50df5](https://github.com/bmf-san/gohan/commit/4d50df5ab6b0f0cdce232b93882bd9b1da6a44b3))
* **deps:** bump github.com/yuin/goldmark from 1.8.5 to 1.8.6 ([#199](https://github.com/bmf-san/gohan/issues/199)) ([a3b6bc1](https://github.com/bmf-san/gohan/commit/a3b6bc16688b653f57decfccb496673bd9c28945))
* **deps:** bump golang.org/x/image from 0.43.0 to 0.44.0 ([#192](https://github.com/bmf-san/gohan/issues/192)) ([371a489](https://github.com/bmf-san/gohan/commit/371a489d7dde1bb72b612498915127056245bb5a))
* **deps:** bump golang.org/x/image from 0.44.0 to 0.45.0 ([#198](https://github.com/bmf-san/gohan/issues/198)) ([c4a5e88](https://github.com/bmf-san/gohan/commit/c4a5e8836630d3f08c013096793d137231a791aa))
* **deps:** bump golang.org/x/image from 0.45.0 to 0.46.0 ([#200](https://github.com/bmf-san/gohan/issues/200)) ([8198c34](https://github.com/bmf-san/gohan/commit/8198c3463925a490bfdbe5f67f236a6fa7535dd1))

## [1.6.0](https://github.com/bmf-san/gohan/compare/v1.5.2...v1.6.0) (2026-06-27)


### Features

* generate search-index.json for client-side search ([#190](https://github.com/bmf-san/gohan/issues/190)) ([3a7a143](https://github.com/bmf-san/gohan/commit/3a7a143f5f02dd7defd9e8262fe6b873d573e4e7))


### Build System

* **deps:** bump actions/checkout from 6 to 7 ([#186](https://github.com/bmf-san/gohan/issues/186)) ([d8e10b7](https://github.com/bmf-san/gohan/commit/d8e10b7627bdfffd15e200c522c805805457ee18))
* **deps:** bump dependabot/fetch-metadata from 2 to 3 ([#187](https://github.com/bmf-san/gohan/issues/187)) ([167b523](https://github.com/bmf-san/gohan/commit/167b523deff45fdb97d094d1ad6866546bb23099))
* **deps:** bump github.com/alecthomas/chroma/v2 from 2.26.1 to 2.27.0 ([#189](https://github.com/bmf-san/gohan/issues/189)) ([3f2a4ef](https://github.com/bmf-san/gohan/commit/3f2a4efc40025d2dbeb0163b4fed151e6e0109c9))
* **deps:** bump golang.org/x/image from 0.42.0 to 0.43.0 ([#188](https://github.com/bmf-san/gohan/issues/188)) ([941e6f3](https://github.com/bmf-san/gohan/commit/941e6f33bcd1c6550f1731cb8b61b25f6266edba))

## [1.5.2](https://github.com/bmf-san/gohan/compare/v1.5.1...v1.5.2) (2026-06-16)


### Continuous Integration

* add Dependabot auto-merge workflow ([#184](https://github.com/bmf-san/gohan/issues/184)) ([972a58d](https://github.com/bmf-san/gohan/commit/972a58d9f3652c921663a0c6c1c34e954b6da7cc))

## [1.5.1](https://github.com/bmf-san/gohan/compare/v1.5.0...v1.5.1) (2026-06-15)


### Build System

* **deps:** bump codecov/codecov-action from 6 to 7 ([#182](https://github.com/bmf-san/gohan/issues/182)) ([3eee9b0](https://github.com/bmf-san/gohan/commit/3eee9b057fe836a15859363fa360893e5fab683e))
* **deps:** bump golang.org/x/image from 0.41.0 to 0.42.0 ([#181](https://github.com/bmf-san/gohan/issues/181)) ([627737f](https://github.com/bmf-san/gohan/commit/627737f7c8898dc219bf1d60a8a4e71114c7f513))

## [1.5.0](https://github.com/bmf-san/gohan/compare/v1.4.2...v1.5.0) (2026-06-05)


### Features

* **bookshelf:** expose recently-read books on every page via SiteData ([#179](https://github.com/bmf-san/gohan/issues/179)) ([acc65d0](https://github.com/bmf-san/gohan/commit/acc65d093867ffc1b346a9c3753497a4c91756b1))

## [1.4.2](https://github.com/bmf-san/gohan/compare/v1.4.1...v1.4.2) (2026-06-02)


### Build System

* **deps:** bump actions/deploy-pages from 4 to 5 ([#175](https://github.com/bmf-san/gohan/issues/175)) ([df881a1](https://github.com/bmf-san/gohan/commit/df881a1cdaad7b2ffc29e8df82fc497eb75f1279))
* **deps:** bump actions/setup-go from 5 to 6 ([#176](https://github.com/bmf-san/gohan/issues/176)) ([b936319](https://github.com/bmf-san/gohan/commit/b936319420b9b95321d012d3258b235fabeb5c4d))
* **deps:** bump github.com/alecthomas/chroma/v2 from 2.24.1 to 2.26.1 ([#177](https://github.com/bmf-san/gohan/issues/177)) ([01dbb92](https://github.com/bmf-san/gohan/commit/01dbb92168e74eb17d72d06c0eb0aa2f8de984da))

## [1.4.1](https://github.com/bmf-san/gohan/compare/v1.4.0...v1.4.1) (2026-05-24)


### Build System

* **deps:** bump actions/checkout from 4 to 6 ([#168](https://github.com/bmf-san/gohan/issues/168)) ([ad35d03](https://github.com/bmf-san/gohan/commit/ad35d03fadbbefc15328e4b47820b7e900cfc5ba))
* **deps:** bump actions/configure-pages from 5 to 6 ([#173](https://github.com/bmf-san/gohan/issues/173)) ([e8d53e4](https://github.com/bmf-san/gohan/commit/e8d53e4faba1c5480b2521463410be62eabb0a2e))
* **deps:** bump actions/setup-node from 4 to 6 ([#171](https://github.com/bmf-san/gohan/issues/171)) ([b8e52b7](https://github.com/bmf-san/gohan/commit/b8e52b746905bc4a7737980e1bdb46b298003127))
* **deps:** bump actions/upload-artifact from 4 to 7 ([#169](https://github.com/bmf-san/gohan/issues/169)) ([4b5d4e1](https://github.com/bmf-san/gohan/commit/4b5d4e12674c7b1e6d4df1110a79c135a844fa7f))
* **deps:** bump actions/upload-pages-artifact from 3 to 5 ([#170](https://github.com/bmf-san/gohan/issues/170)) ([91ad392](https://github.com/bmf-san/gohan/commit/91ad3922c579cc34a5a21a40c6cf68a2ffa33f2c))
* **deps:** bump golang.org/x/image from 0.40.0 to 0.41.0 ([#172](https://github.com/bmf-san/gohan/issues/172)) ([ec3adec](https://github.com/bmf-san/gohan/commit/ec3adec3b62ed59bce0bf740b62753ded612464c))

## [1.4.0](https://github.com/bmf-san/gohan/compare/v1.3.0...v1.4.0) (2026-05-23)


### Features

* **config:** allow nested structures in theme.params ([#166](https://github.com/bmf-san/gohan/issues/166)) ([bc04605](https://github.com/bmf-san/gohan/commit/bc04605660b6a4887766640326992c127e79292c))


### Bug Fixes

* **ci:** resolve lint errors and Windows golden test failures ([#165](https://github.com/bmf-san/gohan/issues/165)) ([cda3bc0](https://github.com/bmf-san/gohan/commit/cda3bc05c8466b8114e2b8c48d0678a41eea23cd))

## [1.3.0](https://github.com/bmf-san/gohan/compare/v1.2.1...v1.3.0) (2026-05-23)


### Features

* **article:** expose TOC, WordCount, and ReadingTime on ProcessedArticle ([#154](https://github.com/bmf-san/gohan/issues/154)) ([cee94ed](https://github.com/bmf-san/gohan/commit/cee94ed3fb6ee2738cf6ca3bf79e16309e594609))
* **build:** add --stats and --explain build observability flags ([#157](https://github.com/bmf-san/gohan/issues/157)) ([a63ef29](https://github.com/bmf-san/gohan/commit/a63ef290a92fb0f08c9499d7cc4ebd4f83df3126))
* **build:** support scheduled posts via --future flag ([#156](https://github.com/bmf-san/gohan/issues/156)) ([1dd9e1c](https://github.com/bmf-san/gohan/commit/1dd9e1cbb3cfef90743c934038a0069a3a4bd567))
* **cli:** add 'gohan check' content linter ([#160](https://github.com/bmf-san/gohan/issues/160)) ([754b2de](https://github.com/bmf-san/gohan/commit/754b2de799e216c1ace7642524817cbf237d9150))
* **cli:** add 'gohan init' to scaffold new projects ([#158](https://github.com/bmf-san/gohan/issues/158)) ([4066df1](https://github.com/bmf-san/gohan/commit/4066df187d13abf01b3cb4a2984114335dfdea4e))
* **new:** support --archetype templates and custom content sections ([#159](https://github.com/bmf-san/gohan/issues/159)) ([935ca39](https://github.com/bmf-san/gohan/commit/935ca399c37f2b13185b72c7d1e1241e1109996b))
* **serve:** hot-swap stylesheets on CSS-only changes ([#163](https://github.com/bmf-san/gohan/issues/163)) ([7bd8396](https://github.com/bmf-san/gohan/commit/7bd8396a6c7ce6fcb4b13dab092daa4752d9a386))


### Documentation

* refresh README and getting-started for new CLI features ([#164](https://github.com/bmf-san/gohan/issues/164)) ([2ae6eca](https://github.com/bmf-san/gohan/commit/2ae6ecae09bad15cb639445eca5ba938994412ac))


### Tests

* **processor:** add golden HTML snapshot tests ([#162](https://github.com/bmf-san/gohan/issues/162)) ([1f21578](https://github.com/bmf-san/gohan/commit/1f21578cbbcacf78c556076a064c459d76dfb35d))


### Continuous Integration

* add benchmark workflow and parser ParseAll benchmark ([#161](https://github.com/bmf-san/gohan/issues/161)) ([17eef6e](https://github.com/bmf-san/gohan/commit/17eef6e1b1405b359207b4e63251fd94e8a6f22f))

## [1.2.1](https://github.com/bmf-san/gohan/compare/v1.2.0...v1.2.1) (2026-05-22)


### Documentation

* **readme:** collapse duplicated doc tables to a single docs site link ([#152](https://github.com/bmf-san/gohan/issues/152)) ([860be87](https://github.com/bmf-san/gohan/commit/860be876e3a7577685fb2abd8fa1e034cc3821af))

## [1.2.0](https://github.com/bmf-san/gohan/compare/v1.1.10...v1.2.0) (2026-05-22)


### Features

* **docs:** migrate all guide/features/design docs into content tree ([#150](https://github.com/bmf-san/gohan/issues/150)) ([4d41303](https://github.com/bmf-san/gohan/commit/4d4130343c934f7b7f7d3d08304377bfd1c546e7))
* **docs:** publish docs site via gohan + sleyt on GitHub Pages ([#148](https://github.com/bmf-san/gohan/issues/148)) ([05439d0](https://github.com/bmf-san/gohan/commit/05439d0a74113ef1611749a9207d8ca6f29a75cb))


### Bug Fixes

* **docs:** auto-enable GitHub Pages in deploy workflow ([#151](https://github.com/bmf-san/gohan/issues/151)) ([aa7784a](https://github.com/bmf-san/gohan/commit/aa7784a9581393483c7ac99f16b4ab4b6fc87573))

## [1.1.10](https://github.com/bmf-san/gohan/compare/v1.1.9...v1.1.10) (2026-05-22)


### Continuous Integration

* attach pre-compiled binaries to GitHub releases ([#145](https://github.com/bmf-san/gohan/issues/145)) ([#146](https://github.com/bmf-san/gohan/issues/146)) ([9446497](https://github.com/bmf-san/gohan/commit/9446497ea1ea31e356d897e6bdfd3e3d47276374))

## [1.1.9](https://github.com/bmf-san/gohan/compare/v1.1.8...v1.1.9) (2026-05-14)


### Build System

* **deps:** bump github.com/alecthomas/chroma/v2 from 2.23.1 to 2.24.1 ([#137](https://github.com/bmf-san/gohan/issues/137)) ([9c44fb2](https://github.com/bmf-san/gohan/commit/9c44fb26d9fb9af6b0641e6cdca1aa84dc19ba8b))
* **deps:** bump github.com/fsnotify/fsnotify from 1.9.0 to 1.10.1 ([#139](https://github.com/bmf-san/gohan/issues/139)) ([b7976e2](https://github.com/bmf-san/gohan/commit/b7976e2bd2ffa27ae7149cfb91773934d83eab3e))
* **deps:** bump golang.org/x/image from 0.39.0 to 0.40.0 ([#140](https://github.com/bmf-san/gohan/issues/140)) ([d705221](https://github.com/bmf-san/gohan/commit/d705221b9ab74272336e9c722440f1f3cf3245fb))
* **deps:** bump googleapis/release-please-action from 4 to 5 ([#136](https://github.com/bmf-san/gohan/issues/136)) ([ca6cd6a](https://github.com/bmf-san/gohan/commit/ca6cd6a47fc7d4aa71f80132bc7965bb22e73b26))


### Continuous Integration

* skip Codecov upload on Dependabot PRs ([#141](https://github.com/bmf-san/gohan/issues/141)) ([1e31149](https://github.com/bmf-san/gohan/commit/1e311498ad37d54fdd3aa37b7054b6d68930bf78))


### Miscellaneous

* bump go to 1.26.3 to fix stdlib vulnerabilities ([#143](https://github.com/bmf-san/gohan/issues/143)) ([587384f](https://github.com/bmf-san/gohan/commit/587384f89b3548a0fc7c5bc9640ebb139b907019))
* **main:** release 1.1.8 ([#142](https://github.com/bmf-san/gohan/issues/142)) ([90ca593](https://github.com/bmf-san/gohan/commit/90ca593fbbcfcbbcdcdeebd98c50ab7f35afce60))

## [1.1.8](https://github.com/bmf-san/gohan/compare/v1.1.7...v1.1.8) (2026-05-13)


### Continuous Integration

* skip Codecov upload on Dependabot PRs ([#141](https://github.com/bmf-san/gohan/issues/141)) ([1e31149](https://github.com/bmf-san/gohan/commit/1e311498ad37d54fdd3aa37b7054b6d68930bf78))

## [1.1.7](https://github.com/bmf-san/gohan/compare/v1.1.6...v1.1.7) (2026-04-19)


### Documentation

* **i18n:** document taxonomy translation_key and Translations map ([#134](https://github.com/bmf-san/gohan/issues/134)) ([96d5298](https://github.com/bmf-san/gohan/commit/96d5298d1fbeb2a2c6854c285bbad9e1688c3e8e))


### Continuous Integration

* centralize coverage threshold into Makefile ([#128](https://github.com/bmf-san/gohan/issues/128)) ([5b970f6](https://github.com/bmf-san/gohan/commit/5b970f69b59867956a05803b797a544b34eefce8))


### Miscellaneous

* add .golangci.yml and CODEOWNERS ([#127](https://github.com/bmf-san/gohan/issues/127)) ([43c9308](https://github.com/bmf-san/gohan/commit/43c9308338550a3354d210f0f423adf5f8e5b073))
* add release-please automation ([#129](https://github.com/bmf-san/gohan/issues/129)) ([b878636](https://github.com/bmf-san/gohan/commit/b8786362ccbab17cfeabd2e28b06c2c3637c6cf6))
