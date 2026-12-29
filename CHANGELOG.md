<!-- header goes here -->
## [0.11.6](https://github.com/actions-rs-plus/core/compare/v0.11.5..v0.11.6) - 2026-12-29

### ⚙️ Miscellaneous Tasks

- *(deps)* Update typescript (npm) to v7 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`ae09bd4`](https://github.com/actions-rs-plus/core/commit/ae09bd41f3cecbbfba5dcfe070f6967178ec6ff8))
- *(vscode)* Use the TypeScript 7 language service by [Kristof Mattei](https://github.com/kristof-mattei) ([`9d37b9e`](https://github.com/actions-rs-plus/core/commit/9d37b9e697d161b09e90b32b1df9057b86386a47))
- Test the code with the lowest versions of the dependencies by [Kristof Mattei](https://github.com/kristof-mattei) ([`08670a3`](https://github.com/actions-rs-plus/core/commit/08670a3c3ca8eb2e99e1c8e8a8172aec73256a08))
- Pass the lowest-version script to `node` through a heredoc by [Kristof Mattei](https://github.com/kristof-mattei) ([`aebd509`](https://github.com/actions-rs-plus/core/commit/aebd509967a167665f6f7215a95415fbc747bb10))
- Format double quotes in toml by [Kristof Mattei](https://github.com/kristof-mattei) ([`372eaf9`](https://github.com/actions-rs-plus/core/commit/372eaf99c433b628d27032a97f120861a0600a6b))
- Use the `build` commit type for updates of `rolldown`, `typescript`, `unplugin-dts` and `vite` by [Kristof Mattei](https://github.com/kristof-mattei) ([`39b9b4b`](https://github.com/actions-rs-plus/core/commit/39b9b4b2014dd4aaf4d609953afe54f1fdd4a683))
- Fail the PR when a commit that git-cliff skips changes `dist/` by [Kristof Mattei](https://github.com/kristof-mattei) ([`c7ea9b7`](https://github.com/actions-rs-plus/core/commit/c7ea9b74304e26081858944c84e8dbcf1dd7572f))
- Replace `unplugin-dts` with `tsc` by [Kristof Mattei](https://github.com/kristof-mattei) ([`1fad863`](https://github.com/actions-rs-plus/core/commit/1fad863a642786b852911ef4a1a1ae79f2a02b6b))
## [0.11.5](https://github.com/actions-rs-plus/core/compare/v0.11.4..v0.11.5) - 2026-12-17

### 🐛 Bug Fixes

- Warn in `installCached` when `saveCache` rejects with a plain `Error` by [Kristof Mattei](https://github.com/kristof-mattei) ([`967c81c`](https://github.com/actions-rs-plus/core/commit/967c81c944e7fe4d5564fa757fd40b00d0e3ad48))
- Set `engines.node` to `>=24.0.0` and move the CI Node.js version to `devEngines.runtime` by [Kristof Mattei](https://github.com/kristof-mattei) ([`769250a`](https://github.com/actions-rs-plus/core/commit/769250aae19b286f310cc59dd1c14960c6b28496))
## [0.11.4](https://github.com/actions-rs-plus/core/compare/v0.11.3..v0.11.4) - 2026-12-08

### 🐛 Bug Fixes

- Address new lints by [Kristof Mattei](https://github.com/kristof-mattei) ([`86bbd4f`](https://github.com/actions-rs-plus/core/commit/86bbd4fac6f43f3f85519ebffb1917c033ec694d))
## [0.11.3](https://github.com/actions-rs-plus/core/compare/v0.11.2..v0.11.3) - 2026-12-05

### 🐛 Bug Fixes

- *(ci)* Switch to actionlint fork by [Kristof Mattei](https://github.com/kristof-mattei) ([`410ae39`](https://github.com/actions-rs-plus/core/commit/410ae39eb5c21a19f11a01ce85ff35b58d107e8d))
- *(ci)* Switch to actionlint fork by [Kristof Mattei](https://github.com/kristof-mattei) ([`5cb5128`](https://github.com/actions-rs-plus/core/commit/5cb5128c356674634f480379ea028ba439887d90))
- *(ci)* Correct the outcome list in the `all-done` comment by [Kristof Mattei](https://github.com/kristof-mattei) ([`dccc295`](https://github.com/actions-rs-plus/core/commit/dccc295c722b012e306bc27ade36d6f7caa45370))
- Kill zizmor exceptions by [Kristof Mattei](https://github.com/kristof-mattei) ([`3bbbf4d`](https://github.com/actions-rs-plus/core/commit/3bbbf4d12e66fa57f3384bb0c17a4598ee5aab91))
- Comment out spellcheck, we have no .sh files by [Kristof Mattei](https://github.com/kristof-mattei) ([`104adba`](https://github.com/actions-rs-plus/core/commit/104adbafa7db41723c47b3fb75e2ea2a8756afcc))
- Address `typescript/no-meaningless-void-operator` by [Kristof Mattei](https://github.com/kristof-mattei) ([`9c52d98`](https://github.com/actions-rs-plus/core/commit/9c52d985a9ec24d137fa7d2d7a0f47bb7a8020a2))

### ⚡ Performance

- *(ci)* Run test result uploads in parallel by [Kristof Mattei](https://github.com/kristof-mattei) ([`221912a`](https://github.com/actions-rs-plus/core/commit/221912a1095f96e686812b9181ea1c68ef2e6db6))

### ⚙️ Miscellaneous Tasks

- *(release)* List breaking changes in a section of their own and show the escaped author name in changelog entries by [Kristof Mattei](https://github.com/kristof-mattei) ([`9e2427b`](https://github.com/actions-rs-plus/core/commit/9e2427bdb53edfcb48a36d2b474573fb48e93f78))
- Create SECURITY.md by [Kristof Mattei](https://github.com/kristof-mattei) ([`db5e348`](https://github.com/actions-rs-plus/core/commit/db5e3484e9e0af54a45bfcf20491b57f93d6a0a8))
## [0.11.2](https://github.com/actions-rs-plus/core/compare/v0.11.1..v0.11.2) - 2026-11-03

### ⚙️ Miscellaneous Tasks

- *(ci)* Github Actions lockfile by [Kristof Mattei](https://github.com/kristof-mattei) ([`21b4c77`](https://github.com/actions-rs-plus/core/commit/21b4c77629b2fcfc83d9d101676e110c0e7f9f71))
- *(release)* Diff the release package against the latest published version by [Kristof Mattei](https://github.com/kristof-mattei) ([`652dad4`](https://github.com/actions-rs-plus/core/commit/652dad41f6af66d74522492330e99b19a2492396))
- *(release)* Link the package diff from a sticky PR comment by [Kristof Mattei](https://github.com/kristof-mattei) ([`0721588`](https://github.com/actions-rs-plus/core/commit/07215884185ce92e8228878434107035369ba1b5))
- *(release)* Drop the head SHA from the package diff comment by [Kristof Mattei](https://github.com/kristof-mattei) ([`57eaba4`](https://github.com/actions-rs-plus/core/commit/57eaba437380c948d176f03e7ae42a91dd6017e2))
- *(release)* Verify the release commit against the rendered ballot by [Kristof Mattei](https://github.com/kristof-mattei) ([`7a0d809`](https://github.com/actions-rs-plus/core/commit/7a0d809783ebb45c79c65a69f62691e655fdf006))
- *(release)* Exclude superseded dependency bumps through `.cliffignore` by [Kristof Mattei](https://github.com/kristof-mattei) ([`714b5d5`](https://github.com/actions-rs-plus/core/commit/714b5d59f42c3870d16e68a21e952895f927c3cf))
## [0.11.1](https://github.com/actions-rs-plus/core/compare/v0.11.0..v0.11.1) - 2026-10-16

### 🐛 Bug Fixes

- Stop inlining third-party declarations into `core.d.ts` by [Kristof Mattei](https://github.com/kristof-mattei) ([`fd6f68b`](https://github.com/actions-rs-plus/core/commit/fd6f68b200fc11eafd17c29dc33fbde9d332c01b))

### ⚙️ Miscellaneous Tasks

- *(release)* Publish from the `npmjs` and `github-packages` environments restricted to `v*` tags by [Kristof Mattei](https://github.com/kristof-mattei) ([`21154fa`](https://github.com/actions-rs-plus/core/commit/21154fa0e4793475fc534bebe2815628e9ec4fe3))
- *(release)* Check new ballot entries by default by [Kristof Mattei](https://github.com/kristof-mattei) ([`d0cbab2`](https://github.com/actions-rs-plus/core/commit/d0cbab2af3b1b13b136cb4d42418d34dce08d1d2))
- *(release)* Rebuild the open release PRs on every push to `main` by [Kristof Mattei](https://github.com/kristof-mattei) ([`03bf5a6`](https://github.com/actions-rs-plus/core/commit/03bf5a614819a78244afbf4caa8d09d636c3d3fe))
- *(release)* Remove pre-releases and modernize the release workflows by [Kristof Mattei](https://github.com/kristof-mattei) ([`f7e1409`](https://github.com/actions-rs-plus/core/commit/f7e14095646d491a4351e99a6d869bb48af5fc51))
- *(release)* Modernize `cliff.toml` by [Kristof Mattei](https://github.com/kristof-mattei) ([`2423168`](https://github.com/actions-rs-plus/core/commit/242316808b9595ea930bdfc869e10a9c317f4e40))
- *(settings)* Declare every syncable option in `settings.yml` by [Kristof Mattei](https://github.com/kristof-mattei) ([`9c2dbb6`](https://github.com/actions-rs-plus/core/commit/9c2dbb6083cdc5c79a28a87f68d6083f270a12c7))
- Remove `engines.pnpm`, it is already enforced by `packageManager` by [Kristof Mattei](https://github.com/kristof-mattei) ([`c291918`](https://github.com/actions-rs-plus/core/commit/c291918b006dcb28f0a32f001a8aea4e1bb9ec71))
- Enable `n/no-sync`, `n/no-process-exit`, `n/no-path-concat` and `n/hashbang` by [Kristof Mattei](https://github.com/kristof-mattei) ([`350cf55`](https://github.com/actions-rs-plus/core/commit/350cf5574775c452bbd7835eb22ec7606447cf19))
- Enable the oxlint `nursery` category by [Kristof Mattei](https://github.com/kristof-mattei) ([`f3a1c2c`](https://github.com/actions-rs-plus/core/commit/f3a1c2cd475c5c5f337c443bbc001db89ebe52db))
- Run the `code-quality` query suite in CodeQL instead of GitHub Code Quality by [Kristof Mattei](https://github.com/kristof-mattei) ([`249041f`](https://github.com/actions-rs-plus/core/commit/249041f56abdc283eb2219f0e7e8ae9772e17d9b))
- Lint commits with git-cliff instead of cocogitto by [Kristof Mattei](https://github.com/kristof-mattei) ([`73c4e8b`](https://github.com/actions-rs-plus/core/commit/73c4e8b055d7f06fe296e3c6ac896317149921b1))
## [0.11.0](https://github.com/actions-rs-plus/core/compare/v0.10.0..v0.11.0) - 2026-09-08

### 🐛 Bug Fixes

- Stop validating `HOME` at import time by [Kristof Mattei](https://github.com/kristof-mattei) ([`470b72e`](https://github.com/actions-rs-plus/core/commit/470b72e8167bdbc140fbc3c2d36757710899619f))

### ⚡ Performance

- Mark the package as side-effect free and enforce it with a test by [Kristof Mattei](https://github.com/kristof-mattei) ([`e42eeb2`](https://github.com/actions-rs-plus/core/commit/e42eeb2c2819c5f95d2fb8215ef2a5f3c48e1b2a))
## [0.10.0](https://github.com/actions-rs-plus/core/compare/v0.9.2..v0.10.0) - 2026-08-05

### ⚠️ Breaking Changes

- Expose explicit named exports from the entrypoint by [Kristof Mattei](https://github.com/kristof-mattei) ([`6523896`](https://github.com/actions-rs-plus/core/commit/65238962f11a66473375827d96308ce223ac4a45))

  The checks and input namespace exports are removed.
Import Check, getInput, getInputBool, getInputList and getInputAsArray
from the package root instead.

### 🐛 Bug Fixes

- Remove exception for `node_modules/@types/`, we shouldn't be importing from those by [Kristof Mattei](https://github.com/kristof-mattei) ([`bfe4354`](https://github.com/actions-rs-plus/core/commit/bfe43543899dddfa0167f3d4e8f2d58f78537d3a))
- Unicorn 73 rules by [Kristof Mattei](https://github.com/kristof-mattei) ([`0981365`](https://github.com/actions-rs-plus/core/commit/0981365045835bfb74f49d6b171eb2897d1efcf4))
## [0.9.2](https://github.com/actions-rs-plus/core/compare/v0.9.1..v0.9.2) - 2026-07-31

### ⚙️ Miscellaneous Tasks

- Code coverage via github by [Kristof Mattei](https://github.com/kristof-mattei) ([`7ce85a3`](https://github.com/actions-rs-plus/core/commit/7ce85a3f951fe530f43df5287450573c2c290f7f))
## [0.9.1](https://github.com/actions-rs-plus/core/compare/v0.9.0..v0.9.1) - 2026-07-29

### 🐛 Bug Fixes

- Make getInputBool mirror getBooleanInput by [Kristof Mattei](https://github.com/kristof-mattei) ([`2ab57af`](https://github.com/actions-rs-plus/core/commit/2ab57afcc740e00468e4c9f46948b4764f2b0ee5))

### ⚙️ Miscellaneous Tasks

- *(tests)* Remove unconsumed io.which mock value by [Kristof Mattei](https://github.com/kristof-mattei) ([`c78bf68`](https://github.com/actions-rs-plus/core/commit/c78bf686e7541e62140d74562856974de169eadd))
- Code coverage via GitHub by [Kristof Mattei](https://github.com/kristof-mattei) ([`ca79d71`](https://github.com/actions-rs-plus/core/commit/ca79d7118d8aef1603357ac7dbaee4178cc420db))
- Revert code coverage via github by [Kristof Mattei](https://github.com/kristof-mattei) ([`4779520`](https://github.com/actions-rs-plus/core/commit/477952007c359f070945d5a99c9ab15b485ebd6d))
## [0.9.0](https://github.com/actions-rs-plus/core/compare/v0.8.0..v0.9.0) - 2026-07-29

### 🚀 Features

- Publish link to deployed package as part of github environments by [Kristof Mattei](https://github.com/kristof-mattei) ([`b5ab120`](https://github.com/actions-rs-plus/core/commit/b5ab120c4b22874cba0845cabe289b15bc01181e))

### ⚙️ Miscellaneous Tasks

- *(ci)* Deploy packages to their respective environments by [Kristof Mattei](https://github.com/kristof-mattei) ([`dd27f84`](https://github.com/actions-rs-plus/core/commit/dd27f844f30a6e8eb9916df8f076fd26ae2b8830))
## [0.8.0](https://github.com/actions-rs-plus/core/compare/v0.7.7..v0.8.0) - 2026-07-29

### 🚀 Features

- Lint yaml and ts code blocks embedded in markdown by [Kristof Mattei](https://github.com/kristof-mattei) ([`830c73b`](https://github.com/actions-rs-plus/core/commit/830c73b34d6dfeec6da76a6f0f38e9402067769d))

### 🐛 Bug Fixes

- For markdown, decrease tabWidth by [Kristof Mattei](https://github.com/kristof-mattei) ([`cff6de4`](https://github.com/actions-rs-plus/core/commit/cff6de4e71853fe447bafcb69e27ab561c85406d))
- Address unicorn/no-asterisk-prefix-in-documentation-comments by [Kristof Mattei](https://github.com/kristof-mattei) ([`8cc80b9`](https://github.com/actions-rs-plus/core/commit/8cc80b9a5c5b311318acda9782e524cd9e6f1ce0))
- Address unicorn/prefer-error-is-error by [Kristof Mattei](https://github.com/kristof-mattei) ([`87dbf4a`](https://github.com/actions-rs-plus/core/commit/87dbf4aae3b146b48c350f87fb6f6397be2f9d57))

### ⚙️ Miscellaneous Tasks

- Mvoe startGroup outside of the try, doesn't belong in there by [Kristof Mattei](https://github.com/kristof-mattei) ([`45c9f71`](https://github.com/actions-rs-plus/core/commit/45c9f7123fd0a99ec445c29371a839b8a95e6986))
- Removed newlines by [Kristof Mattei](https://github.com/kristof-mattei) ([`64f49a0`](https://github.com/actions-rs-plus/core/commit/64f49a08f8c1140fa170162dfbb61a141b2d6f1a))
- Disable temporal, we target node 24, which doesn't support it by [Kristof Mattei](https://github.com/kristof-mattei) ([`3966144`](https://github.com/actions-rs-plus/core/commit/3966144d99710a3d29034a9269a079d11b2a49e8))
## [0.7.7](https://github.com/actions-rs-plus/core/compare/v0.7.6..v0.7.7) - 2026-07-28

### 🐛 Bug Fixes

- *(ci)* Merge the PR based on the branch name, not the url by [Kristof Mattei](https://github.com/kristof-mattei) ([`567a784`](https://github.com/actions-rs-plus/core/commit/567a784a3176dce6e943d976c948de5d853ea417))
- Remove tslib by [Kristof Mattei](https://github.com/kristof-mattei) ([`fb5dc6e`](https://github.com/actions-rs-plus/core/commit/fb5dc6e41a5d59162fa81aa8b94e53654d5cd8a6))
## [0.7.6](https://github.com/actions-rs-plus/core/compare/v0.7.5..v0.7.6) - 2026-07-28

### 🐛 Bug Fixes

- *(deps)* Update semver (npm) to ^7.8.5 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`64a227b`](https://github.com/actions-rs-plus/core/commit/64a227bccfb4150bbe5534793de1ca3385b60ae6))
- *(deps)* Update @actions/cache (npm) to ^6.2.0 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`dddaf56`](https://github.com/actions-rs-plus/core/commit/dddaf56a9c1f8d4ebb58efc8db360656ab405b83))
- ConfigError: Config (unnamed): Key "plugins": Cannot redefine plugin "n". by [Kristof Mattei](https://github.com/kristof-mattei) ([`2a53604`](https://github.com/actions-rs-plus/core/commit/2a536041845d58b5f143f61dbf4d27c156e43db0))
- Broken update by [Kristof Mattei](https://github.com/kristof-mattei) ([`efd73ff`](https://github.com/actions-rs-plus/core/commit/efd73ff5099a0f337cad0b4887ceded20cf5b05b))
- Eslint rules correction by [Kristof Mattei](https://github.com/kristof-mattei) ([`c6538ac`](https://github.com/actions-rs-plus/core/commit/c6538aca2850065780bee37dc9f8cc4c10eb2e3d))
- KeepNames for easier debugging by [Kristof Mattei](https://github.com/kristof-mattei) ([`58b0b50`](https://github.com/actions-rs-plus/core/commit/58b0b500aa7b4742c8d1b8f4b58425505c67b7b9))

### ⚙️ Miscellaneous Tasks

- Move `lint-staged` to dev dependencies by [Kristof Mattei](https://github.com/kristof-mattei) ([`d565d76`](https://github.com/actions-rs-plus/core/commit/d565d7672e78c29c73fbab074d9a301fb6917442))
- Node v26 by [Kristof Mattei](https://github.com/kristof-mattei) ([`610072a`](https://github.com/actions-rs-plus/core/commit/610072a63b8a7b2e6bed663f7850bbdf4c5604e7))
- Remove devEngines for now by [Kristof Mattei](https://github.com/kristof-mattei) ([`7102e1b`](https://github.com/actions-rs-plus/core/commit/7102e1b3e884bbe3d88a71b6732c61f10dfe1cd9))
- Back to v24 by [Kristof Mattei](https://github.com/kristof-mattei) ([`d888893`](https://github.com/actions-rs-plus/core/commit/d8888934ad73aaa39ac8a2744da6baf6b676d7d6))
- No need to split more items by [Kristof Mattei](https://github.com/kristof-mattei) ([`442b79c`](https://github.com/actions-rs-plus/core/commit/442b79c23ba9f5141390282ac8bbb7b4abb3fadb))
- Use catalogs by [Kristof Mattei](https://github.com/kristof-mattei) ([`4c0cb88`](https://github.com/actions-rs-plus/core/commit/4c0cb88ef0213b7c197efdd74ebc8640317cf79a))
- New lints part 1 by [Kristof Mattei](https://github.com/kristof-mattei) ([`0087694`](https://github.com/actions-rs-plus/core/commit/00876941cf7045d51e97b24ea3651e756d4aa552))
- New lints part 2 by [Kristof Mattei](https://github.com/kristof-mattei) ([`11cc469`](https://github.com/actions-rs-plus/core/commit/11cc4694fcb1435167b2d5d822a8e580ea3f543e))
- Disable more lints by [Kristof Mattei](https://github.com/kristof-mattei) ([`4f1a2d7`](https://github.com/actions-rs-plus/core/commit/4f1a2d75c017d838d7d301d0e903cb10a89bfb68))
- New lints by [Kristof Mattei](https://github.com/kristof-mattei) ([`94300ca`](https://github.com/actions-rs-plus/core/commit/94300ca85399090372b421351950837ad5753626))
- Address new lints by [Kristof Mattei](https://github.com/kristof-mattei) ([`c916eca`](https://github.com/actions-rs-plus/core/commit/c916eca7c5facf90cfaba32504c180ec1276ed2e))
- Address lint by [Kristof Mattei](https://github.com/kristof-mattei) ([`4d8a93f`](https://github.com/actions-rs-plus/core/commit/4d8a93f40b82abd0f258d039b778162411d42d4c))
- Don't pin dependencies, we want semver for this library by [Kristof Mattei](https://github.com/kristof-mattei) ([`51b52ff`](https://github.com/actions-rs-plus/core/commit/51b52ff7e956c2c8439b5a8f78585c19868a9ed6))
## [0.7.5](https://github.com/actions-rs-plus/core/compare/v0.7.4..v0.7.5) - 2026-04-30

### 🐛 Bug Fixes

- Migrate to `unplug-dts` by [Kristof Mattei](https://github.com/kristof-mattei) ([`f2fac7d`](https://github.com/actions-rs-plus/core/commit/f2fac7d46796f614301a3956c35e51c7c16513eb))

### ⚙️ Miscellaneous Tasks

- *(release)* Allow auto-release when creating release PR by [Kristof Mattei](https://github.com/kristof-mattei) ([`ba72a26`](https://github.com/actions-rs-plus/core/commit/ba72a2630ee57a3a4040bc52517046c821857b46))
## [0.7.4](https://github.com/actions-rs-plus/core/compare/v0.7.3..v0.7.4) - 2026-04-23

### 🐛 Bug Fixes

- `pnpm` not support `pnpm pkg` by [Kristof Mattei](https://github.com/kristof-mattei) ([`1e8e3aa`](https://github.com/actions-rs-plus/core/commit/1e8e3aaefed9353f10cb85e5ba82dbaec04173e3))
## [0.7.3](https://github.com/actions-rs-plus/core/compare/v0.7.2..v0.7.3) - 2026-04-23

### 🐛 Bug Fixes

- No husky when publishing by [Kristof Mattei](https://github.com/kristof-mattei) ([`8797fff`](https://github.com/actions-rs-plus/core/commit/8797fffde4241e43c866e5b5cdf1e65dfd0f01e0))
## [0.7.2](https://github.com/actions-rs-plus/core/compare/v0.7.1..v0.7.2) - 2026-04-23

### 🐛 Bug Fixes

- No husky when publishing by [Kristof Mattei](https://github.com/kristof-mattei) ([`4d68c8d`](https://github.com/actions-rs-plus/core/commit/4d68c8d37ad5d9f48365cdda4855af1b994e9bfd))
## [0.7.1](https://github.com/actions-rs-plus/core/compare/v0.7.0..v0.7.1) - 2026-04-23

### 🐛 Bug Fixes

- Provenance to both github and npmjs registry by [Kristof Mattei](https://github.com/kristof-mattei) ([`1ac33e0`](https://github.com/actions-rs-plus/core/commit/1ac33e0fbe7ca372fa4c97898ef67ba1b99c3cfc))
## [0.7.0](https://github.com/actions-rs-plus/core/compare/v0.6.6..v0.7.0) - 2026-04-23

### 🚀 Features

- Also publish to the npmjs registry by [Kristof Mattei](https://github.com/kristof-mattei) ([`98039ed`](https://github.com/actions-rs-plus/core/commit/98039eddf7a7e15605be7920110a9a2e87dc3309))

### 🐛 Bug Fixes

- *(deps)* Update @actions/core (npm) to ^3.0.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`e165338`](https://github.com/actions-rs-plus/core/commit/e1653386cb5760ce19dc95346b4d032c19e3f141))
- *(deps)* Update @actions/github (npm) to ^9.1.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`913550d`](https://github.com/actions-rs-plus/core/commit/913550d76670c4893032e360bf07750e0f1f2be7))
- *(deps)* Update @actions/http-client (npm) to ^4.0.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`ad5538f`](https://github.com/actions-rs-plus/core/commit/ad5538ff9f4d66a25e4a231164aa73397308c3fd))
- PR in release proposal now links to SHA instead of non-existing (not yet) version number by [Kristof Mattei](https://github.com/kristof-mattei) ([`de29d51`](https://github.com/actions-rs-plus/core/commit/de29d5124f297064d4ab11698ac1ee4abdd1e366))
- Silence buggy lint by [Kristof Mattei](https://github.com/kristof-mattei) ([`0d2a23c`](https://github.com/actions-rs-plus/core/commit/0d2a23c48122f2ee1e08b50a96581bf4599c5fb8))

### ⚙️ Miscellaneous Tasks

- *(ci)* Add id-token so size upload works by [Kristof Mattei](https://github.com/kristof-mattei) ([`375a51c`](https://github.com/actions-rs-plus/core/commit/375a51cad815c9354e56f35ea1580dfbf4052fee))
- Rename status check by [Kristof Mattei](https://github.com/kristof-mattei) ([`423c4ec`](https://github.com/actions-rs-plus/core/commit/423c4ecae04f6996fc28271b16e08932a5862c6f))
- Update scripts from shared code by [Kristof Mattei](https://github.com/kristof-mattei) ([`efa4d31`](https://github.com/actions-rs-plus/core/commit/efa4d31e15958c9593f36e365b6e7ea8563af56b))
- Remove `--offline`, it just doesn't work, don't know why by [Kristof Mattei](https://github.com/kristof-mattei) ([`0a7f55e`](https://github.com/actions-rs-plus/core/commit/0a7f55e07a668d018a3f135ed3a9ff8d42c04a07))
## [0.6.6](https://github.com/actions-rs-plus/core/compare/v0.6.5..v0.6.6) - 2026-04-08

### 🐛 Bug Fixes

- *(deps)* Update @actions/github (npm) to ^9.1.0 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`6840581`](https://github.com/actions-rs-plus/core/commit/6840581857b008a3ba627506a3a3a57c9e41d917))
- Coverage comes from codecov by [Kristof Mattei](https://github.com/kristof-mattei) ([`fb65ea8`](https://github.com/actions-rs-plus/core/commit/fb65ea866dfa67ffae207e5d326573d60edbdb8a))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.6.6 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) ([`4525559`](https://github.com/actions-rs-plus/core/commit/4525559c62a4a79cdf7f0671be16e3eaae7c9ffe))
- More badges by [Kristof Mattei](https://github.com/kristof-mattei) ([`d1f8bc0`](https://github.com/actions-rs-plus/core/commit/d1f8bc04e73ad5c0471ee97a6369c1fe3d9eb78a))
- Fix lint by [Kristof Mattei](https://github.com/kristof-mattei) ([`b92865f`](https://github.com/actions-rs-plus/core/commit/b92865fa7483b6ba5fff77f3f85f3a13873e5797))
- More eslint by [Kristof Mattei](https://github.com/kristof-mattei) ([`92335ad`](https://github.com/actions-rs-plus/core/commit/92335ad38cbedd9decd928a23795ffee56b6c932))
- Remove unused package by [Kristof Mattei](https://github.com/kristof-mattei) ([`b63057d`](https://github.com/actions-rs-plus/core/commit/b63057dbbe5c3f43f0a770a886d66402b5c76458))
- Point to ts prettier config by [Kristof Mattei](https://github.com/kristof-mattei) ([`875bf86`](https://github.com/actions-rs-plus/core/commit/875bf8647d774ff9d35efc844d1f14b017c60442))
- Use $vite to make sure the same version is used by [Kristof Mattei](https://github.com/kristof-mattei) ([`1f8494c`](https://github.com/actions-rs-plus/core/commit/1f8494c7a5dde4551af0192bfe5de4bc29a7348b))
## [0.6.5](https://github.com/actions-rs-plus/core/compare/v0.6.4..v0.6.5) - 2026-03-21

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.6.5 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) ([`55a4c50`](https://github.com/actions-rs-plus/core/commit/55a4c50d2f2d6cbfd6f43451bff8f7603771cab9))
- Remove comments by [Kristof Mattei](https://github.com/kristof-mattei) ([`45b9daa`](https://github.com/actions-rs-plus/core/commit/45b9daa07da60a7c381c2c5ef679b3d8c2d8787f))
- Remove caret by [Kristof Mattei](https://github.com/kristof-mattei) ([`aeafd9c`](https://github.com/actions-rs-plus/core/commit/aeafd9cc31b0d7051ed49a9747fa88d363b8e530))
- Super strict by [Kristof Mattei](https://github.com/kristof-mattei) ([`b9c250c`](https://github.com/actions-rs-plus/core/commit/b9c250ce9f4ee645ea03c6355775338ae46a6544))
## [0.6.4](https://github.com/actions-rs-plus/core/compare/v0.6.3..v0.6.4) - 2026-03-20

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.6.3 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) ([`cc6fcb9`](https://github.com/actions-rs-plus/core/commit/cc6fcb9ffe0dfdf76f4ac3c50620d1fcef037dd6))
- *(release)* Release v0.6.4 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) ([`d9aab2b`](https://github.com/actions-rs-plus/core/commit/d9aab2be6d972e9233fe7504439752407f6e0077))
## [0.6.3](https://github.com/actions-rs-plus/core/compare/v0.6.2..v0.6.3) - 2026-03-18

### 🐛 Bug Fixes

- *(deps)* Update lint-staged (npm) to v16.4.0 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`d769e2a`](https://github.com/actions-rs-plus/core/commit/d769e2ac0b220212477feaffe7c4671f884ebd3c))
- Use non-vulnerable version of undici by [Kristof Mattei](https://github.com/kristof-mattei) ([`a3ede36`](https://github.com/actions-rs-plus/core/commit/a3ede36136bd64d032507f03a93e1f6e14f65289))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.6.3 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) ([`e714f35`](https://github.com/actions-rs-plus/core/commit/e714f3593a8d828f7245bf33d926125357e47afc))
- Force codecov's vite plugin to use our version of vite by [Kristof Mattei](https://github.com/kristof-mattei) ([`169e537`](https://github.com/actions-rs-plus/core/commit/169e53700749016367c1e10ae690093426ae634c))
- Can't set `automatic_copilot_code_review_enabled` with probot by [Kristof Mattei](https://github.com/kristof-mattei) ([`5d5f7b4`](https://github.com/actions-rs-plus/core/commit/5d5f7b41bccc7d2acca341ace01a7402dc6f761b))
- Require format and lint as well by [Kristof Mattei](https://github.com/kristof-mattei) ([`65f652d`](https://github.com/actions-rs-plus/core/commit/65f652dab03c6b920ad99255e9b97ed2e2efddfb))
- Pin package manager by [Kristof Mattei](https://github.com/kristof-mattei) ([`f4e3efa`](https://github.com/actions-rs-plus/core/commit/f4e3efae4e243c835ad6690ffab3afc94c02c569))
## [0.6.2](https://github.com/actions-rs-plus/core/compare/v0.6.1..v0.6.2) - 2026-03-14

### 🐛 Bug Fixes

- Restore husky by [Kristof Mattei](https://github.com/kristof-mattei) ([`b1ff255`](https://github.com/actions-rs-plus/core/commit/b1ff2558cbf38aaa9c6fe97ca6603650b8983251))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.6.2 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) ([`0e5eca4`](https://github.com/actions-rs-plus/core/commit/0e5eca4a2097dd667c8f3bf666bda24f7a8a4b4c))
## [0.6.1](https://github.com/actions-rs-plus/core/compare/v0.6.0..v0.6.1) - 2026-03-14

### 🐛 Bug Fixes

- Set up registry so token gets imported by [Kristof Mattei](https://github.com/kristof-mattei) ([`c32f821`](https://github.com/actions-rs-plus/core/commit/c32f821e99d3da22b13fe2f355fe5eedf4c4595c))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.6.1 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) ([`ee7c782`](https://github.com/actions-rs-plus/core/commit/ee7c782546f2363ea91c26464e3e7bde8600c89c))
- *(release)* Release v0.6.1 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) ([`84e7295`](https://github.com/actions-rs-plus/core/commit/84e72951fd64e7f0eee7b9ac2707e44eacf4322d))
- New release setup by [Kristof Mattei](https://github.com/kristof-mattei) ([`1f3fc68`](https://github.com/actions-rs-plus/core/commit/1f3fc68ab8b6a6a09ff65836f64093501a4fda6b))
- New release setup II by [Kristof Mattei](https://github.com/kristof-mattei) ([`1841f36`](https://github.com/actions-rs-plus/core/commit/1841f361c03768b98fb95d0ad4951ba258226372))
- Disable formatting on push to main by [Kristof Mattei](https://github.com/kristof-mattei) ([`86fb66d`](https://github.com/actions-rs-plus/core/commit/86fb66d205229dfe2573c30f5bde0a9728ac3f84))
- Old package cleanup by [Kristof Mattei](https://github.com/kristof-mattei) ([`9527a3f`](https://github.com/actions-rs-plus/core/commit/9527a3fe24b17dd135344b6083ed428a169a60af))
## [0.6.0](https://github.com/actions-rs-plus/core/compare/v0.5.13..v0.6.0) - 2026-03-12

### 🚀 Features

- Vite 8 by [Kristof Mattei](https://github.com/kristof-mattei) ([`9ea5d25`](https://github.com/actions-rs-plus/core/commit/9ea5d253c7901a536e028679fb0bad4478790e00))

### ⚙️ Miscellaneous Tasks

- Vite 8 by [Kristof Mattei](https://github.com/kristof-mattei) ([`4a3ff5e`](https://github.com/actions-rs-plus/core/commit/4a3ff5e3a2e55ebba03e0be59ec83154f83f43f0))
## [0.5.13](https://github.com/actions-rs-plus/core/compare/v0.5.12..v0.5.13) - 2026-03-06

### 🐛 Bug Fixes

- Remove semgrep, unused, and throwing errors by [Kristof Mattei](https://github.com/kristof-mattei) ([`e67b1af`](https://github.com/actions-rs-plus/core/commit/e67b1af03fbf5bcf19f9809619ea2aaa002f104d))
- Pin @microsoft/api-extractor by [Kristof Mattei](https://github.com/kristof-mattei) ([`85273e7`](https://github.com/actions-rs-plus/core/commit/85273e7961ebc4949d2c3f789f21461d92ed5f2a))
- Remove override by [Kristof Mattei](https://github.com/kristof-mattei) ([`4515def`](https://github.com/actions-rs-plus/core/commit/4515defdab9d83144d2d6145ab5fa8c59d6c048f))
- Modernize eslint config by [Kristof Mattei](https://github.com/kristof-mattei) ([`1195970`](https://github.com/actions-rs-plus/core/commit/11959704cec8138c9abc2af0388b5a2655dab3f7))
- Update eslint config by [Kristof Mattei](https://github.com/kristof-mattei) ([`0a4d691`](https://github.com/actions-rs-plus/core/commit/0a4d6910efbbeab98aaa68a94e000cd38c680dc7))
## [0.5.12](https://github.com/actions-rs-plus/core/compare/v0.5.11..v0.5.12) - 2026-02-05

### 🐛 Bug Fixes

- *(deps)* Update semver (npm) to ^7.7.4 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`3b444e9`](https://github.com/actions-rs-plus/core/commit/3b444e9e8ce90e849dd1b2bfe480feeef071a3e8))
## [0.5.11](https://github.com/actions-rs-plus/core/compare/v0.5.10..v0.5.11) - 2026-01-29

### 🐛 Bug Fixes

- *(deps)* Update @actions/cache (npm) to v6 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`64676b7`](https://github.com/actions-rs-plus/core/commit/64676b758eabd8b4621da6d7ffe918007efd138f))
- Cache now also queries zstd version, we don't care about that by [Kristof Mattei](https://github.com/kristof-mattei) ([`78e8b9d`](https://github.com/actions-rs-plus/core/commit/78e8b9daf72b4c91852664dc22c302f3b985b13e))
## [0.5.10](https://github.com/actions-rs-plus/core/compare/v0.5.9..v0.5.10) - 2026-01-29

### 🐛 Bug Fixes

- *(deps)* Update @actions/tool-cache (npm) to v4 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`92391bf`](https://github.com/actions-rs-plus/core/commit/92391bfa492b58e3860ee332160a5d8903aa3fd6))
- Esm by [Kristof Mattei](https://github.com/kristof-mattei) ([`2182dd0`](https://github.com/actions-rs-plus/core/commit/2182dd02160f25fb3a4e8b5b12c4ddb2c2fb4277))
## [0.5.9](https://github.com/actions-rs-plus/core/compare/v0.5.8..v0.5.9) - 2026-01-29

### 🐛 Bug Fixes

- *(deps)* Update @actions/core (npm) to v3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`c478320`](https://github.com/actions-rs-plus/core/commit/c4783208c92653bd80f5f2f190440b702c7b257d))
- Esm by [Kristof Mattei](https://github.com/kristof-mattei) ([`847fd43`](https://github.com/actions-rs-plus/core/commit/847fd4364358f6d748c4787ef75b49e432971b9f))
## [0.5.8](https://github.com/actions-rs-plus/core/compare/v0.5.7..v0.5.8) - 2026-01-28

### 🐛 Bug Fixes

- *(deps)* Update @actions/http-client (npm) to v4 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`875917a`](https://github.com/actions-rs-plus/core/commit/875917a0fd29f8e6971bb0a52807acd60e75143a))
- *(deps)* Update @actions/exec (npm) to v3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`e610f9e`](https://github.com/actions-rs-plus/core/commit/e610f9ebf16b1ae3a7950c74c9a9daf3958c21b2))
- *(deps)* Update @actions/io (npm) to v3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`9e107ac`](https://github.com/actions-rs-plus/core/commit/9e107accff91487e74a3db3188df6f07ca6b24b7))
- Fix for conversion to esm by [Kristof Mattei](https://github.com/kristof-mattei) ([`e7bfd31`](https://github.com/actions-rs-plus/core/commit/e7bfd312a24ef2650e95e16bf9ab861c93659c13))
- Esm by [Kristof Mattei](https://github.com/kristof-mattei) ([`cde1ca0`](https://github.com/actions-rs-plus/core/commit/cde1ca02b9d8cc0874cbf09c8d3bd470687f3fdd))
## [0.5.7](https://github.com/actions-rs-plus/core/compare/v0.5.6..v0.5.7) - 2026-01-27

### 🐛 Bug Fixes

- *(deps)* Update @actions/http-client (npm) to ^3.0.2 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`5681b67`](https://github.com/actions-rs-plus/core/commit/5681b6781362232f47192607019762bcc5ed41a7))
- *(deps)* Update @actions/cache (npm) to ^5.0.5 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`2dea901`](https://github.com/actions-rs-plus/core/commit/2dea9017834dd567438f287f5180703d1beee1e7))
- *(deps)* Update @actions/core (npm) to ^2.0.3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`c4edf6d`](https://github.com/actions-rs-plus/core/commit/c4edf6d8953251ad31c4b44b1e5d65d9b842b840))
- *(deps)* Update @actions/tool-cache (npm) to ^3.0.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`c3fa915`](https://github.com/actions-rs-plus/core/commit/c3fa915c620bd7bb74dc23f0b9457b16dfd058e9))
- *(deps)* Update @actions/github (npm) to v9 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`f983504`](https://github.com/actions-rs-plus/core/commit/f983504ca020e11adbc967eff8679b7638501c8d))
- Use @actions/github as ESM by [Kristof Mattei](https://github.com/kristof-mattei) ([`7682d99`](https://github.com/actions-rs-plus/core/commit/7682d996e6c4fd34e7eaf30dd7bdffcd604709c9))
## [0.5.6](https://github.com/actions-rs-plus/core/compare/v0.5.5..v0.5.6) - 2026-01-08

### 🐛 Bug Fixes

- *(deps)* Update @actions/cache (npm) by [renovate\[bot\]](https://github.com/renovate[bot]) ([`263396c`](https://github.com/actions-rs-plus/core/commit/263396c87fef05ef04597c2576bec679f92212ab))
- *(deps)* Update @actions/http-client (npm) to ^3.0.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`6420901`](https://github.com/actions-rs-plus/core/commit/64209019b5e326c947ff16adf36a921e194bcdb0))
- *(deps)* Update @actions/cache (npm) to ^5.0.2 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`ee90800`](https://github.com/actions-rs-plus/core/commit/ee908001895e8297fc56d42fcfe6be42d4102c44))
- *(deps)* Update @actions/core (npm) to ^2.0.2 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`042a528`](https://github.com/actions-rs-plus/core/commit/042a5283f053a0e569885fca3621d821617e8c72))
- *(deps)* Update @actions/github (npm) to v7 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`beab6a7`](https://github.com/actions-rs-plus/core/commit/beab6a77b09865e9605cf9819d67b3e275d9761c))
- *(deps)* Update @actions/tool-cache (npm) to v3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`e5fe4f4`](https://github.com/actions-rs-plus/core/commit/e5fe4f45d02edd29c83dfed83645800ce756fc1c))
- Reduce permissions by [Kristof Mattei](https://github.com/kristof-mattei) ([`e99a987`](https://github.com/actions-rs-plus/core/commit/e99a9874dfbb89f0d337a797af233ece07a1a8c9))

### ⚙️ Miscellaneous Tasks

- Remove alias, no longer needed by [Kristof Mattei](https://github.com/kristof-mattei) ([`2fbfe26`](https://github.com/actions-rs-plus/core/commit/2fbfe2675423323dee9c8c0002a735772bb191b7))
- Update ci by [Kristof Mattei](https://github.com/kristof-mattei) ([`1dc615e`](https://github.com/actions-rs-plus/core/commit/1dc615ecaec50ee577b838b12b5ab333ae67adfc))
- Sort by [Kristof Mattei](https://github.com/kristof-mattei) ([`1e61563`](https://github.com/actions-rs-plus/core/commit/1e61563c3bc99a12c07e07e0a7131f091bab80ea))
## [0.5.5](https://github.com/actions-rs-plus/core/compare/v0.5.4..v0.5.5) - 2025-12-11

### 🐛 Bug Fixes

- *(deps)* Update @actions/cache (npm) to v5 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`f93b7a4`](https://github.com/actions-rs-plus/core/commit/f93b7a403566ed16dab1b89fb56b50a9e4a96115))
## [0.5.4](https://github.com/actions-rs-plus/core/compare/v0.5.3..v0.5.4) - 2025-12-11

### 🐛 Bug Fixes

- *(deps)* Update @actions/core (npm) to ^2.0.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`7e3af01`](https://github.com/actions-rs-plus/core/commit/7e3af01f70df088f8e95816913caaaaa913125c8))
## [0.5.3](https://github.com/actions-rs-plus/core/compare/v0.5.2..v0.5.3) - 2025-12-09

### 🐛 Bug Fixes

- *(deps)* Update @actions/core (npm) to v2 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`4c76185`](https://github.com/actions-rs-plus/core/commit/4c761853ae2050ac6c4cd86925dd09fabf067660))
- *(deps)* Update @actions/exec (npm) to v2 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`abc3035`](https://github.com/actions-rs-plus/core/commit/abc3035f0c0e7fa203dc5e629a14ce39b9721f05))
- Remove project setting, projectService takes priority by [Kristof Mattei](https://github.com/kristof-mattei) ([`cb6b56a`](https://github.com/actions-rs-plus/core/commit/cb6b56aeb13d890c4a92fd860ca8a2b677ab3231))

### ⚙️ Miscellaneous Tasks

- Bump packages by [Kristof Mattei](https://github.com/kristof-mattei) ([`90fd673`](https://github.com/actions-rs-plus/core/commit/90fd673a00f2e1248d6a6c3cf2bc397dd3172ed3))
- Use full version by [Kristof Mattei](https://github.com/kristof-mattei) ([`c4461aa`](https://github.com/actions-rs-plus/core/commit/c4461aa63dd9d0215ad8cab211678fb354de6323))
## [0.5.2](https://github.com/actions-rs-plus/core/compare/v0.5.1..v0.5.2) - 2025-10-31

### 🐛 Bug Fixes

- *(deps)* Update @actions/cache (npm) by [renovate\[bot\]](https://github.com/renovate[bot]) ([`0e692ac`](https://github.com/actions-rs-plus/core/commit/0e692ac22a78bbcf5ff782feaf992f51a5339e6b))
- *(deps)* Update semver (npm) to ^7.7.3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`1e2fcbb`](https://github.com/actions-rs-plus/core/commit/1e2fcbb2b2df425f07e37fd6dba4c197c4f7608e))
- *(deps)* Update @actions/io (npm) to v2 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`144d072`](https://github.com/actions-rs-plus/core/commit/144d072e45e80f34457c79943e36f924e51ea6f4))
- *(deps)* Update @actions/http-client (npm) to v3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`ec62f89`](https://github.com/actions-rs-plus/core/commit/ec62f8910394f90ab1ca31abbcd5af9bf343980a))
- Tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`7c45e02`](https://github.com/actions-rs-plus/core/commit/7c45e02b91f6c2c947fe12f8643b4255fce618c5))

### ⚙️ Miscellaneous Tasks

- Reorder by [Kristof Mattei](https://github.com/kristof-mattei) ([`f3431dc`](https://github.com/actions-rs-plus/core/commit/f3431dc895d70c969b385dc72b3df8bbc23c533b))
## [0.5.1](https://github.com/actions-rs-plus/core/compare/v0.5.0..v0.5.1) - 2025-08-28

### 🐛 Bug Fixes

- Also build for node 24 in vite by [Kristof Mattei](https://github.com/kristof-mattei) ([`c84a339`](https://github.com/actions-rs-plus/core/commit/c84a33928fd689fa663d9133a8ff17dfa89eff93))
## [0.5.0](https://github.com/actions-rs-plus/core/compare/v0.4.2..v0.5.0) - 2025-08-28

### 🚀 Features

- Node 24 by [Kristof Mattei](https://github.com/kristof-mattei) ([`addf96f`](https://github.com/actions-rs-plus/core/commit/addf96fd923e52bdc72f87169acfa7cdabfd9ab2))

### ⚙️ Miscellaneous Tasks

- Node 24 by [Kristof Mattei](https://github.com/kristof-mattei) ([`7022012`](https://github.com/actions-rs-plus/core/commit/7022012d87b695ea17e5933234fc5acd91ec3cde))
## [0.4.2](https://github.com/actions-rs-plus/core/compare/v0.4.1..v0.4.2) - 2025-08-28

### 🐛 Bug Fixes

- Fix eslint-love by [Kristof Mattei](https://github.com/kristof-mattei) ([`af2bace`](https://github.com/actions-rs-plus/core/commit/af2bace3668422b3cebc813e8ea73539168d5ab6))

### ⚙️ Miscellaneous Tasks

- Allow number by [Kristof Mattei](https://github.com/kristof-mattei) ([`1440e5d`](https://github.com/actions-rs-plus/core/commit/1440e5dfc88ec90715688251075248d7a9396658))
## [0.4.1](https://github.com/actions-rs-plus/core/compare/v0.4.0..v0.4.1) - 2025-08-08

### 🐛 Bug Fixes

- *(deps)* Update @actions/cache (npm) to ^4.0.5 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`88dbfd1`](https://github.com/actions-rs-plus/core/commit/88dbfd1346ea346e2c47284f981fa340cbe7a30f))
## [0.4.0](https://github.com/actions-rs-plus/core/compare/v0.3.1..v0.4.0) - 2025-07-10

### 🚀 Features

- Use ssr to easily externalize all imports by [Kristof Mattei](https://github.com/kristof-mattei) ([`79a789e`](https://github.com/actions-rs-plus/core/commit/79a789e7a628510fb9e2ddff7c882ffffc278621))
## [0.3.1](https://github.com/actions-rs-plus/core/compare/v0.3.0..v0.3.1) - 2025-07-10

### 🐛 Bug Fixes

- Don't abuse ssr to create a lib by [Kristof Mattei](https://github.com/kristof-mattei) ([`2795cf1`](https://github.com/actions-rs-plus/core/commit/2795cf158a972a435ee519987c816ba570191924))
## [0.3.0](https://github.com/actions-rs-plus/core/compare/v0.2.7..v0.3.0) - 2025-07-10

### 🚀 Features

- Prepare for vitest 3.2.0 by [Kristof Mattei](https://github.com/kristof-mattei) ([`92f4e94`](https://github.com/actions-rs-plus/core/commit/92f4e946ed3de98d4fc9c10ce2038899b768d6a4))
- Switch to pnpm by [Kristof Mattei](https://github.com/kristof-mattei) ([`24f9fe2`](https://github.com/actions-rs-plus/core/commit/24f9fe2426a3667db970cdceff7286e5902dbfef))

### 🐛 Bug Fixes

- *(deps)* Update dependency @actions/cache to ^4.0.3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`a652922`](https://github.com/actions-rs-plus/core/commit/a652922fe7fc24bdca6b6fb4f69d58b4341b9ce0))
- *(deps)* Update dependency @actions/github to ^6.0.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`29acd42`](https://github.com/actions-rs-plus/core/commit/29acd420f11391447b2a28972255c24e9722374d))
- *(deps)* Update dependency semver to ^7.7.2 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`c2f76e4`](https://github.com/actions-rs-plus/core/commit/c2f76e4f7036b7194d44b80169446da5a8bb2017))
- Remove invalid lints by [Kristof Mattei](https://github.com/kristof-mattei) ([`fd32b25`](https://github.com/actions-rs-plus/core/commit/fd32b25472bb53d60f1e1fa6cf1a969b9a8e7936))
- Update npm to latest version before doing npm ci in all locations by [Kristof Mattei](https://github.com/kristof-mattei) ([`06b7b55`](https://github.com/actions-rs-plus/core/commit/06b7b557942a12a7a90559a3f2016d68c1b19e01))
- Use oidc for codecov by [Kristof Mattei](https://github.com/kristof-mattei) ([`f68b3a8`](https://github.com/actions-rs-plus/core/commit/f68b3a81c5a4a341b0ea3e2dcc20e16450d469c2))
- Use shared config by [Kristof Mattei](https://github.com/kristof-mattei) ([`daf9efa`](https://github.com/actions-rs-plus/core/commit/daf9efaf3eaa4d5343ea5ef796e6458c30054a38))
- Remove codecov token, we use oidc by [Kristof Mattei](https://github.com/kristof-mattei) ([`3ee0d24`](https://github.com/actions-rs-plus/core/commit/3ee0d24adf38e9e1a81390310aad542ec379763d))
- Emit ECMAScript-standard-compliant class fields by [Kristof Mattei](https://github.com/kristof-mattei) ([`f990dd1`](https://github.com/actions-rs-plus/core/commit/f990dd1add9a63d10d12d0f02cd4a280d4ea8bac))
- Disable emitting ECMAScript-standard-compliant class fields by [Kristof Mattei](https://github.com/kristof-mattei) ([`92bf9b2`](https://github.com/actions-rs-plus/core/commit/92bf9b28fa0e8cc426d19d608a6f0b00c2b6e92f))

### ⚙️ Miscellaneous Tasks

- Update npm to same version as the one that sets up the cache by [Kristof Mattei](https://github.com/kristof-mattei) ([`3de9ee9`](https://github.com/actions-rs-plus/core/commit/3de9ee9d114ab44814065743c20e00c8cf7764f7))
- Remove funding line by [Kristof Mattei](https://github.com/kristof-mattei) ([`047f24e`](https://github.com/actions-rs-plus/core/commit/047f24ef8e4a087ba1df0d9b2af8a1f326e38f81))
- Disable progress by [Kristof Mattei](https://github.com/kristof-mattei) ([`9d2854d`](https://github.com/actions-rs-plus/core/commit/9d2854d17f3c5403d0b2863d5fbb6fad8071e156))
- Settings update by [Kristof Mattei](https://github.com/kristof-mattei) ([`47051dc`](https://github.com/actions-rs-plus/core/commit/47051dcf2a9068dbadf6499a023e4d0ffbf0014a))
- Use oidc, set new name by [Kristof Mattei](https://github.com/kristof-mattei) ([`9a0706f`](https://github.com/actions-rs-plus/core/commit/9a0706f890fe2a78edc3b055f2321d70aa82cb1d))
- Remove debug config by [Kristof Mattei](https://github.com/kristof-mattei) ([`b690373`](https://github.com/actions-rs-plus/core/commit/b6903731a11ec5b8af53b69193b2d62e32f718f4))
- Disable deps discovery by [Kristof Mattei](https://github.com/kristof-mattei) ([`b4abd50`](https://github.com/actions-rs-plus/core/commit/b4abd50ab4ebdfa8570a2eb0830830786bb99570))
- Fix postversion by [Kristof Mattei](https://github.com/kristof-mattei) ([`f1ab05f`](https://github.com/actions-rs-plus/core/commit/f1ab05f0f761574f6c973094499c0cb09091aa45))
## [0.2.7](https://github.com/actions-rs-plus/core/compare/v0.2.6..v0.2.7) - 2025-02-19

### 🐛 Bug Fixes

- *(deps)* Update dependency @actions/tool-cache to ^2.0.2 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`a0d3535`](https://github.com/actions-rs-plus/core/commit/a0d3535122c6ed8f28c0a9752e76e63860ce1f0d))
- *(deps)* Update dependency semver to ^7.7.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`745ee07`](https://github.com/actions-rs-plus/core/commit/745ee07524b803c2e4a7f1009336c09fb2f0d360))
- *(deps)* Update dependency @actions/cache to ^4.0.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`7bd7f92`](https://github.com/actions-rs-plus/core/commit/7bd7f92a1be811bbec1be1293e40edfa7ed8803f))
- Extract building of mocked client to function by [Kristof Mattei](https://github.com/kristof-mattei) ([`26cfe87`](https://github.com/actions-rs-plus/core/commit/26cfe8770ca5e4d684c0d4c10acd4415a63f2e59))

### ⚙️ Miscellaneous Tasks

- Sort props by [Kristof Mattei](https://github.com/kristof-mattei) ([`b76abd6`](https://github.com/actions-rs-plus/core/commit/b76abd6fca944418e33fa67b71094b08582d270d))
## [0.2.6](https://github.com/actions-rs-plus/core/compare/v0.2.5..v0.2.6) - 2025-01-12

### 🐛 Bug Fixes

- Bump to eslint-config-love 116 by [Kristof Mattei](https://github.com/kristof-mattei) ([`5189aa0`](https://github.com/actions-rs-plus/core/commit/5189aa0c9d370874bc0403316389e39b6f9dcab2))

### ⚙️ Miscellaneous Tasks

- Disable max-nested-callbacks, it's not needed by [Kristof Mattei](https://github.com/kristof-mattei) ([`cfa4196`](https://github.com/actions-rs-plus/core/commit/cfa4196081a4b4a814fb30c741491a032b449a8a))
## [0.2.5](https://github.com/actions-rs-plus/core/compare/v0.2.4..v0.2.5) - 2025-01-11

### 🐛 Bug Fixes

- *(deps)* Update dependency @actions/core to v1.11.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`f1964ed`](https://github.com/actions-rs-plus/core/commit/f1964ed75dd7d92f1d51c22437466324f1cfd5ef))
- *(deps)* Update dependency @actions/cache to v4 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`282e23a`](https://github.com/actions-rs-plus/core/commit/282e23a455dc7c7a1c6f7d02697c3e1a8b30b9d1))
- Report tests and bundle to codecov by [Kristof Mattei](https://github.com/kristof-mattei) ([`0991b5e`](https://github.com/actions-rs-plus/core/commit/0991b5e60ee28d551410cd4134163f66693385f5))
- Pass in token to build for bundle analysis by [Kristof Mattei](https://github.com/kristof-mattei) ([`80a12a9`](https://github.com/actions-rs-plus/core/commit/80a12a9b56d39e3336727fd7f80364afd19b394f))
- Remove unused package by [Kristof Mattei](https://github.com/kristof-mattei) ([`35030be`](https://github.com/actions-rs-plus/core/commit/35030beb0680050ce36848bc89a3c906286f09a7))
- Add eslint-plugin-perfectionist, make eslint report all errors & warnings on ALL files during build by [Kristof Mattei](https://github.com/kristof-mattei) ([`b786990`](https://github.com/actions-rs-plus/core/commit/b786990e0036a079c163d2b6051ec361060bc3c5))
- Cache warmup failure is also total failure by [Kristof Mattei](https://github.com/kristof-mattei) ([`dbc68c1`](https://github.com/actions-rs-plus/core/commit/dbc68c1563c58669674b9c707448e74707ec5cb1))
- Eslint v9 by [Kristof Mattei](https://github.com/kristof-mattei) ([`65769f5`](https://github.com/actions-rs-plus/core/commit/65769f5821dcf26a8dd3c8b48e0e8255bd57fbd2))
- Comments by [Kristof Mattei](https://github.com/kristof-mattei) ([`2415446`](https://github.com/actions-rs-plus/core/commit/24154460ca3f1aa6a9850d3555cb7f05622be48a))
- Improve eslint reporting by [Kristof Mattei](https://github.com/kristof-mattei) ([`fb5d80d`](https://github.com/actions-rs-plus/core/commit/fb5d80dfaa4567073ccb071bb82c8994a89b7327))
- Report eslint errors in console by [Kristof Mattei](https://github.com/kristof-mattei) ([`b278db5`](https://github.com/actions-rs-plus/core/commit/b278db58c6d51bdc13853c0c6282e3a0b0c67d67))
- Eslint stricter rules by [Kristof Mattei](https://github.com/kristof-mattei) ([`428d072`](https://github.com/actions-rs-plus/core/commit/428d072187a40f4fe2472169fb4e6f83d3d2bf5d))
- Ensure basic eslint apply even if eslint-config-love disable them by [Kristof Mattei](https://github.com/kristof-mattei) ([`17d3723`](https://github.com/actions-rs-plus/core/commit/17d372349e5c792481aec1b86edc3ea82db14636))
- Vite v6 + vitest 3 by [Kristof Mattei](https://github.com/kristof-mattei) ([`0d0a2e9`](https://github.com/actions-rs-plus/core/commit/0d0a2e99df352e645f64823e45c26f5595148e47))
- Don't pin dependencies, but specify minimum version by [Kristof Mattei](https://github.com/kristof-mattei) ([`bbd41d4`](https://github.com/actions-rs-plus/core/commit/bbd41d4f354f00b524aee5c96c50bb345b22fc76))

### ⚙️ Miscellaneous Tasks

- Restore no-restricted-imports by [Kristof Mattei](https://github.com/kristof-mattei) ([`863c1a8`](https://github.com/actions-rs-plus/core/commit/863c1a8f2294d59da8782d4820f092dee9dd27d7))
- Remove spurious endGroup by [Kristof Mattei](https://github.com/kristof-mattei) ([`d971d72`](https://github.com/actions-rs-plus/core/commit/d971d722a875730da67aee6970cd97e433a344e9))
## [0.2.4](https://github.com/actions-rs-plus/core/compare/v0.2.3..v0.2.4) - 2024-08-27

### 🐛 Bug Fixes

- .d.ts type alias @/ -> ./ by [Kristof Mattei](https://github.com/kristof-mattei) ([`c1fd601`](https://github.com/actions-rs-plus/core/commit/c1fd601954c2db4e827f09a5d01e9b58e768d62c))
## [0.2.3](https://github.com/actions-rs-plus/core/compare/v0.2.2..v0.2.3) - 2024-08-27

### 🐛 Bug Fixes

- Restore const rule by [Kristof Mattei](https://github.com/kristof-mattei) ([`2bf78df`](https://github.com/actions-rs-plus/core/commit/2bf78dfb80048e6d60ca534a8587d6f47072c794))

### ⚙️ Miscellaneous Tasks

- Add vite-node by [Kristof Mattei](https://github.com/kristof-mattei) ([`539f6a2`](https://github.com/actions-rs-plus/core/commit/539f6a293696d78950ac127b5e8e21d8fae29cff))
- Build with vite, allows for non .js imports by [Kristof Mattei](https://github.com/kristof-mattei) ([`7b911cd`](https://github.com/actions-rs-plus/core/commit/7b911cd69818cec99c85a9b63c7003d67e607375))
## [0.2.2](https://github.com/actions-rs-plus/core/compare/v0.2.1..v0.2.2) - 2024-08-26

### 🐛 Bug Fixes

- Esm build by [Kristof Mattei](https://github.com/kristof-mattei) ([`65f7af3`](https://github.com/actions-rs-plus/core/commit/65f7af3e9e492dda4a87477fbcce38346f8c7576))

### ⚙️ Miscellaneous Tasks

- Use redicolous .js extension because typescript doesn't want to add it by [Kristof Mattei](https://github.com/kristof-mattei) ([`bd5e91f`](https://github.com/actions-rs-plus/core/commit/bd5e91f15f196dfce8b5d6f66cbf115cd470d27f))
## [0.2.1](https://github.com/actions-rs-plus/core/compare/v0.2.0..v0.2.1) - 2024-08-26

### 🐛 Bug Fixes

- Add tsc-alias by [Kristof Mattei](https://github.com/kristof-mattei) ([`ad08d7f`](https://github.com/actions-rs-plus/core/commit/ad08d7f0d6396224a39be9d4a011d3c1462e569e))
## [0.2.0](https://github.com/actions-rs-plus/core/compare/v0.1.13..v0.2.0) - 2024-08-26

### 🚀 Features

- Vitest by [Kristof Mattei](https://github.com/kristof-mattei) ([`7b5df09`](https://github.com/actions-rs-plus/core/commit/7b5df09d73994e261965f1adb110406a0a0aee44))

### 🐛 Bug Fixes

- *(deps)* Update dependency @actions/cache to ^3.2.4 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`af6499b`](https://github.com/actions-rs-plus/core/commit/af6499bdeacec54630f30da6c06966c279fd88a4))
- *(deps)* Update dependency semver to ^7.6.3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`9e22128`](https://github.com/actions-rs-plus/core/commit/9e22128d47d62806b1cebf48c92256065908c56d))
- *(deps)* Update dependency @actions/http-client to ^2.2.3 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`fb7fe96`](https://github.com/actions-rs-plus/core/commit/fb7fe962b287b200ccbcf05b4f8974d1b89650f4))
- Prepare for eslint-annotate-action v3 by [Kristof Mattei](https://github.com/kristof-mattei) in #790 ([`313ae3d`](https://github.com/actions-rs-plus/core/commit/313ae3d2232abda856dcefe6a0dc98657cf7832f))
- Patch collect-v8-coverage until https://github.com/SimenB/collect-v8-coverage/pull/235 is merged in by [Kristof Mattei](https://github.com/kristof-mattei) ([`bfd34ff`](https://github.com/actions-rs-plus/core/commit/bfd34ff098f076c9bcf9efac4a0d9ed324d099d3))
- Update eslint-annotate-action by [Kristof Mattei](https://github.com/kristof-mattei) ([`804fde2`](https://github.com/actions-rs-plus/core/commit/804fde2933d7c8cc94368c58222c5000cfc787a3))
- Bump both eslint-config-love and eslint-plugin-promise by [Kristof Mattei](https://github.com/kristof-mattei) ([`0e4c037`](https://github.com/actions-rs-plus/core/commit/0e4c037821675c76eb1778b4c6274b70789223ba))
- Use explicit config by [Kristof Mattei](https://github.com/kristof-mattei) ([`ece57d5`](https://github.com/actions-rs-plus/core/commit/ece57d5977e0fc7ebae56840c23bd0b19b145096))
- Expand tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`62893dc`](https://github.com/actions-rs-plus/core/commit/62893dc62748788b86c8f4db9773b7df3879dfed))

### ⚙️ Miscellaneous Tasks

- Pin @typescript-eslint/eslint-plugin to the version we use, not some fixed version by [Kristof Mattei](https://github.com/kristof-mattei) ([`caec211`](https://github.com/actions-rs-plus/core/commit/caec211889b80c21ae2a7ec12a021d276f5a95bb))
- Use @typescript-eslint/prefer-optional-chain by [Kristof Mattei](https://github.com/kristof-mattei) ([`ad64fac`](https://github.com/actions-rs-plus/core/commit/ad64face7c194ae3c0196a445c8dc599d24da94f))
- Update eslint related by [Kristof Mattei](https://github.com/kristof-mattei) ([`4dbd4e1`](https://github.com/actions-rs-plus/core/commit/4dbd4e10243dd7370d10fd402888910ae73765a4))
- Also rebuild on .nvmrc change by [Kristof Mattei](https://github.com/kristof-mattei) ([`238b77d`](https://github.com/actions-rs-plus/core/commit/238b77d4aec36f43fd8bb5a6559d2681366aee90))
- Coveralls -> codecov by [Kristof Mattei](https://github.com/kristof-mattei) ([`1d79682`](https://github.com/actions-rs-plus/core/commit/1d7968239ff9c55024314ea01a5c6198748f5c67))
- Always test code to ensure up to date coverage by [Kristof Mattei](https://github.com/kristof-mattei) ([`2b54cf5`](https://github.com/actions-rs-plus/core/commit/2b54cf50430ab62ca28c388ade4eee4ec68344ae))
- Disable codecov running plugins, disable codecov searching by [Kristof Mattei](https://github.com/kristof-mattei) ([`a235432`](https://github.com/actions-rs-plus/core/commit/a235432e5d33373d9ec08f39ea333d7f6f48fe69))
- Use coverage-final.json by [Kristof Mattei](https://github.com/kristof-mattei) ([`0a94790`](https://github.com/actions-rs-plus/core/commit/0a947905b820191bb87d1e7d68fa9cce5b31c350))
- Remove local renovate config (there isn't one) by [Kristof Mattei](https://github.com/kristof-mattei) ([`a607312`](https://github.com/actions-rs-plus/core/commit/a607312ad3f094271c5f7c0586504ae34450765e))
- Set correct eslint-annotate-action version by [Kristof Mattei](https://github.com/kristof-mattei) ([`90fdd1d`](https://github.com/actions-rs-plus/core/commit/90fdd1df18cb7082831ba6f89bf97ab54820161d))
- Brought in modern settings by [Kristof Mattei](https://github.com/kristof-mattei) ([`10135c5`](https://github.com/actions-rs-plus/core/commit/10135c51a04eea40bb94d2b73edfbd1e8526d92a))
- Apply modern lint by [Kristof Mattei](https://github.com/kristof-mattei) ([`0d3bfea`](https://github.com/actions-rs-plus/core/commit/0d3bfeab4e246ca2269b58c496dc0d6ce2c7faa3))
- 120 width by [Kristof Mattei](https://github.com/kristof-mattei) ([`994e711`](https://github.com/actions-rs-plus/core/commit/994e711ca11c331e4d3cfdb7e5be1b30cb31c538))
- Bump eslint-config-love to v48 by [Kristof Mattei](https://github.com/kristof-mattei) ([`22936da`](https://github.com/actions-rs-plus/core/commit/22936daa798768cf6e649ca68aebbd472f066e00))
- Fail lint job when lint step failed by [Kristof Mattei](https://github.com/kristof-mattei) ([`74d54a9`](https://github.com/actions-rs-plus/core/commit/74d54a9d242a08a3c755f1e35f9a5d2278ca3087))
- Typo fix by [Kristof Mattei](https://github.com/kristof-mattei) ([`8b82052`](https://github.com/actions-rs-plus/core/commit/8b82052d288e53c8a25d3cd744aff428c575f7a4))
- Rename tests -> lint by [Kristof Mattei](https://github.com/kristof-mattei) ([`506b224`](https://github.com/actions-rs-plus/core/commit/506b2241e341374d21332210c48504b3ea6098b6))
- Eslint-config-love v47 by [Kristof Mattei](https://github.com/kristof-mattei) ([`2b9d4a1`](https://github.com/actions-rs-plus/core/commit/2b9d4a1b2b0fea226e31269c0b28d46171f91fed))
- Modern configs by [Kristof Mattei](https://github.com/kristof-mattei) ([`e3d9314`](https://github.com/actions-rs-plus/core/commit/e3d9314a5047b89569f1a93ddacb224896552271))
- Manually import eslint-config-love by [Kristof Mattei](https://github.com/kristof-mattei) ([`bc9324b`](https://github.com/actions-rs-plus/core/commit/bc9324b07a57a790b06fe27cdeb609502e230191))
- Also pass in the config in deps:ci by [Kristof Mattei](https://github.com/kristof-mattei) ([`0c5d8e1`](https://github.com/actions-rs-plus/core/commit/0c5d8e1f5ded924631c1c83315afe6ad03f713ed))
- Enable unicorn rules by [Kristof Mattei](https://github.com/kristof-mattei) ([`3878a2b`](https://github.com/actions-rs-plus/core/commit/3878a2b9dee9aaec9147cb51bc32644ede021318))
- Fix test by [Kristof Mattei](https://github.com/kristof-mattei) ([`13c3af1`](https://github.com/actions-rs-plus/core/commit/13c3af17056d4bdb949ecd691e20c6a7343a3af2))
- Exclude dependency-cruiser.config.mjs from coverage by [Kristof Mattei](https://github.com/kristof-mattei) ([`f9c9b5f`](https://github.com/actions-rs-plus/core/commit/f9c9b5f7fb540685ad29f32a7ed23210c2d9edd1))
- Use built-in github reporter by [Kristof Mattei](https://github.com/kristof-mattei) ([`4c7249d`](https://github.com/actions-rs-plus/core/commit/4c7249d365fec6f05627d79a9af591b05c738183))
- Use lcov by [Kristof Mattei](https://github.com/kristof-mattei) ([`54e584d`](https://github.com/actions-rs-plus/core/commit/54e584d279a1f6b5ab6f23268360b5888bbd9c96))
- More linting by [Kristof Mattei](https://github.com/kristof-mattei) ([`44ffe6d`](https://github.com/actions-rs-plus/core/commit/44ffe6dd8eeadd52ca5cdd57f919bfc1d923c186))
- Add tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`00dc23d`](https://github.com/actions-rs-plus/core/commit/00dc23df82aeccf1ca784d52a9e173d75d315013))
- Go back to love's default rules as we can now, still need to check other rules to ensure we're not duplicating them by [Kristof Mattei](https://github.com/kristof-mattei) ([`65c2b48`](https://github.com/actions-rs-plus/core/commit/65c2b488594c94beff26ac5c8770dbc3bf85686b))
- Remove unneeded extension by [Kristof Mattei](https://github.com/kristof-mattei) ([`8a93c22`](https://github.com/actions-rs-plus/core/commit/8a93c22ab4b885749842a88d1543a7251af716c0))
- Move prettier to workflows by [Kristof Mattei](https://github.com/kristof-mattei) ([`28b68b9`](https://github.com/actions-rs-plus/core/commit/28b68b96a47e13bbbadaf772284abc6ea18215cc))
- Separate the command from the implementation by [Kristof Mattei](https://github.com/kristof-mattei) ([`e2acce2`](https://github.com/actions-rs-plus/core/commit/e2acce265ed76c35f3c53e1e5030ff9fdc3ffd68))
- Disable key sorting, restore original order by [Kristof Mattei](https://github.com/kristof-mattei) ([`03037a9`](https://github.com/actions-rs-plus/core/commit/03037a90c66d0a355307f000c463cec5e12dde5d))
- Disable key sorting, restore original order by [Kristof Mattei](https://github.com/kristof-mattei) ([`ad16623`](https://github.com/actions-rs-plus/core/commit/ad166236c8da901a63aa9c773701577c8350cc97))
- Re-enable declaration, disable useDefine as it is implied byESNext by [Kristof Mattei](https://github.com/kristof-mattei) ([`632b9ae`](https://github.com/actions-rs-plus/core/commit/632b9ae291f01fcd94ad633ed3b659c9b0f3320f))
- Export base program explicitly for easier import by [Kristof Mattei](https://github.com/kristof-mattei) ([`95909b4`](https://github.com/actions-rs-plus/core/commit/95909b4d0f93539cce400b85cb6f442ddfa45b94))
## [0.1.13](https://github.com/actions-rs-plus/core/compare/v0.1.12..v0.1.13) - 2023-10-10

### 🐛 Bug Fixes

- *(deps)* Update dependency @actions/http-client to ^2.2.0 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`b5aa485`](https://github.com/actions-rs-plus/core/commit/b5aa485f103a75b76c0f27ecc572e6f211d69124))
- *(deps)* Update dependency @actions/github to v6 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`cdd7390`](https://github.com/actions-rs-plus/core/commit/cdd7390fc176681161ad21bfc2197a86670f0d9c))
- Mock extra calls to avoid errors being thrown by [Kristof Mattei](https://github.com/kristof-mattei) ([`6c183a0`](https://github.com/actions-rs-plus/core/commit/6c183a0cae12dd65ada56ef08b5f7d7e23a1b07e))
- Linebreak by [Kristof Mattei](https://github.com/kristof-mattei) ([`c169f7c`](https://github.com/actions-rs-plus/core/commit/c169f7c7dc66e376b295ecd1665949960990fcf5))
- Mock client.rest by [Kristof Mattei](https://github.com/kristof-mattei) ([`55b7286`](https://github.com/actions-rs-plus/core/commit/55b7286577735f3ab806780a876b5689cbf9ca16))
- Remove mocked, not needed by [Kristof Mattei](https://github.com/kristof-mattei) ([`f148afc`](https://github.com/actions-rs-plus/core/commit/f148afccb96b4d7c00166d83d14a13b3b96908fd))
- No need for jest import by [Kristof Mattei](https://github.com/kristof-mattei) ([`9844aaa`](https://github.com/actions-rs-plus/core/commit/9844aaad8038faf95adba51ba32aafe5ac63cc75))
- Simplify by [Kristof Mattei](https://github.com/kristof-mattei) ([`cf44500`](https://github.com/actions-rs-plus/core/commit/cf44500a5624cad2d923456aa99a34d143190a4e))
## [0.1.12](https://github.com/actions-rs-plus/core/compare/v0.1.11..v0.1.12) - 2023-09-24

### 🐛 Bug Fixes

- Add NPM token for dry run too by [Kristof Mattei](https://github.com/kristof-mattei) ([`1aa3b88`](https://github.com/actions-rs-plus/core/commit/1aa3b886478b8cd11967b4de903492d0cddeddc8))
- More tests, always return shorthand, even when found locally by [Kristof Mattei](https://github.com/kristof-mattei) ([`e136abb`](https://github.com/actions-rs-plus/core/commit/e136abb7079e37b58fc0b034592e208e90c06c0b))
- Add test by [Kristof Mattei](https://github.com/kristof-mattei) ([`413bcce`](https://github.com/actions-rs-plus/core/commit/413bcce4514888ff6f34b39d2c740200792fa0b8))
- More tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`9158b3f`](https://github.com/actions-rs-plus/core/commit/9158b3f83a1e209e2b6cedef67e80f2fb0f31d9c))
- More tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`7d8d76b`](https://github.com/actions-rs-plus/core/commit/7d8d76b9491063532748fdabbd318b44ff1b4c77))
- More tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`d47048d`](https://github.com/actions-rs-plus/core/commit/d47048ddc60e86710ded2f8e1ecd0062528a0d15))
- Move out resolve version by [Kristof Mattei](https://github.com/kristof-mattei) ([`6e12707`](https://github.com/actions-rs-plus/core/commit/6e127075e7808a7357516e099d16f8d52f6344cd))
- Clean up jest.mocks that aren't needed by [Kristof Mattei](https://github.com/kristof-mattei) ([`fa78df4`](https://github.com/actions-rs-plus/core/commit/fa78df4a8439a5d0d335ca327a2b0429fb171ac4))
- More tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`6708159`](https://github.com/actions-rs-plus/core/commit/6708159b31228b34342baff5cc4972968d76db1f))
- More tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`4c7c874`](https://github.com/actions-rs-plus/core/commit/4c7c874849c7981e23388766d49b4231c61516a4))
- More tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`9940586`](https://github.com/actions-rs-plus/core/commit/994058647a6e90a05d608295de70bc263db8f2a8))
- 100% coverage by [Kristof Mattei](https://github.com/kristof-mattei) ([`9486b3c`](https://github.com/actions-rs-plus/core/commit/9486b3c8dfd3c31deeb7fc4f829a3e785d63aaa4))
## [0.1.11](https://github.com/actions-rs-plus/core/compare/v0.1.10..v0.1.11) - 2023-09-18

### 🐛 Bug Fixes

- Try to extract shared traits by [Kristof Mattei](https://github.com/kristof-mattei) ([`9c71018`](https://github.com/actions-rs-plus/core/commit/9c710183d7d854a942f1aea20ce35676bc8041ae))
## [0.1.10](https://github.com/actions-rs-plus/core/compare/v0.1.9..v0.1.10) - 2023-09-12

### 🐛 Bug Fixes

- *(deps)* Update dependency @actions/core to ^1.10.1 by [renovate\[bot\]](https://github.com/renovate[bot]) ([`2fd7149`](https://github.com/actions-rs-plus/core/commit/2fd7149226eea026f77347b3f1642a7288701389))
- Publish less files by [Kristof Mattei](https://github.com/kristof-mattei) ([`fe269a4`](https://github.com/actions-rs-plus/core/commit/fe269a4ae9c13a15d7d28d768de3086784621041))
- More tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`daa46c6`](https://github.com/actions-rs-plus/core/commit/daa46c62daeb4c95d690fe2ab51500737dbe7004))
- Setup as ts does work by [Kristof Mattei](https://github.com/kristof-mattei) ([`7e1c59a`](https://github.com/actions-rs-plus/core/commit/7e1c59afced3eefedc6c36b1b72d4e35619f3704))
- Remove annotations, now supported directly by [Kristof Mattei](https://github.com/kristof-mattei) ([`465cc32`](https://github.com/actions-rs-plus/core/commit/465cc32939eddcb42a7ce3ef611d237e0285a723))
- Remove obsolete export by [Kristof Mattei](https://github.com/kristof-mattei) ([`0574fea`](https://github.com/actions-rs-plus/core/commit/0574fea1fa1b53665b28d3ae7f89a20e1c6272f4))
- Set correct base url to build package by [Kristof Mattei](https://github.com/kristof-mattei) ([`01106ba`](https://github.com/actions-rs-plus/core/commit/01106baaf2a0a4fd2ae3a22f3de4730ca6d27435))
- Publish only src by [Kristof Mattei](https://github.com/kristof-mattei) ([`5b15642`](https://github.com/actions-rs-plus/core/commit/5b156428e6e208b877d58af39033e84c8e39bbc2))

### ⚙️ Miscellaneous Tasks

- Add coverage badge by [Kristof Mattei](https://github.com/kristof-mattei) ([`4fbed3b`](https://github.com/actions-rs-plus/core/commit/4fbed3b42785d174914ea2e1562352f716536f3b))
## [0.1.9](https://github.com/actions-rs-plus/core/compare/v0.1.8..v0.1.9) - 2023-09-10

### 🐛 Bug Fixes

- Bump npm by [Kristof Mattei](https://github.com/kristof-mattei) ([`302b852`](https://github.com/actions-rs-plus/core/commit/302b8528331d854acc78bbca541ddfef42888842))
- Semantic release continued by [Kristof Mattei](https://github.com/kristof-mattei) ([`e59aad7`](https://github.com/actions-rs-plus/core/commit/e59aad75a9619cd9efa533fec60426a1d70e9689))
- Token testing by [Kristof Mattei](https://github.com/kristof-mattei) ([`d1e1e1b`](https://github.com/actions-rs-plus/core/commit/d1e1e1b954c59b78d0451cfff59b695402b9dcf4))
- Token testing II by [Kristof Mattei](https://github.com/kristof-mattei) ([`bd3c799`](https://github.com/actions-rs-plus/core/commit/bd3c7993b45083fab503dc28161ebea141b78d82))
- Token testing III by [Kristof Mattei](https://github.com/kristof-mattei) ([`190014b`](https://github.com/actions-rs-plus/core/commit/190014b9ee1ad842d29560102ca9f9f9927b6701))
## [0.1.8](https://github.com/actions-rs-plus/core/compare/v0.1.0..v0.1.8) - 2023-09-10

### 🐛 Bug Fixes

- More release stuff by [Kristof Mattei](https://github.com/kristof-mattei) ([`552c314`](https://github.com/actions-rs-plus/core/commit/552c314593d90f08a642ff6612265f78262575bf))
- Use token with more permissions by [Kristof Mattei](https://github.com/kristof-mattei) ([`8b65c43`](https://github.com/actions-rs-plus/core/commit/8b65c43f12881772d8b1aaf80a688185754e8a74))
## [0.1.0](https://github.com/actions-rs-plus/core/compare/v0.0.8..v0.1.0) - 2023-09-10

### 🚀 Features

- Fork cleanup by [Kristof Mattei](https://github.com/kristof-mattei) ([`e6ad587`](https://github.com/actions-rs-plus/core/commit/e6ad5870e2b2154a6aa80f0489210b9fc3ffdbad))
- Modernize by [Kristof Mattei](https://github.com/kristof-mattei) ([`ace45a5`](https://github.com/actions-rs-plus/core/commit/ace45a51f2f36d848447d9257320ad444b77dba5))
- 0.1.7 by [Kristof Mattei](https://github.com/kristof-mattei) ([`9dc2ada`](https://github.com/actions-rs-plus/core/commit/9dc2adaec6269fdda45ed4fdf3b8355c045bca14))

### 🐛 Bug Fixes

- Fix cargo.io schema import by [Kristof Mattei](https://github.com/kristof-mattei) ([`df3c48b`](https://github.com/actions-rs-plus/core/commit/df3c48bebd8b7a9e0a6dc9a6b2f402d4d465e505))
- Cleanup by [Kristof Mattei](https://github.com/kristof-mattei) ([`9ddee08`](https://github.com/actions-rs-plus/core/commit/9ddee08550fcce2c341af86424bb2570cef59aef))
- Let -> const by [Kristof Mattei](https://github.com/kristof-mattei) ([`fc2a587`](https://github.com/actions-rs-plus/core/commit/fc2a5878b0b70aa8367cb8809f3ffd3cd0d3d3a9))
- Updated test invocatio by [Kristof Mattei](https://github.com/kristof-mattei) ([`dc28cb9`](https://github.com/actions-rs-plus/core/commit/dc28cb9f7b46fe71c9020f0c2f3b0988fc0f9443))
- Test:ci invocation by [Kristof Mattei](https://github.com/kristof-mattei) ([`1521410`](https://github.com/actions-rs-plus/core/commit/1521410414bff2b234321cb2d5eda35d460edc02))
- Script to run npm through nvm by [Kristof Mattei](https://github.com/kristof-mattei) ([`8265941`](https://github.com/actions-rs-plus/core/commit/8265941f262ead05cd3f7603513301b70cc7b18e))
- Added readme by [Kristof Mattei](https://github.com/kristof-mattei) ([`026a66b`](https://github.com/actions-rs-plus/core/commit/026a66b95805273cb318c794806446e59cd715dc))
- Linebreak by [Kristof Mattei](https://github.com/kristof-mattei) ([`2138842`](https://github.com/actions-rs-plus/core/commit/21388420e89aa105aaaeaa40c87a8159998d0039))
- Make sure we delete tsbuildinfo when cleaning, otherwise subsequent builds don't work by [Kristof Mattei](https://github.com/kristof-mattei) ([`cbc7770`](https://github.com/actions-rs-plus/core/commit/cbc777027f0f11f3b3b8ca85a4288aa35573fbd4))
- Publish d.ts by [Kristof Mattei](https://github.com/kristof-mattei) ([`749b589`](https://github.com/actions-rs-plus/core/commit/749b5891f5c7f8523820264a3526463f0699aecb))
- Move all to dependencies by [Kristof Mattei](https://github.com/kristof-mattei) ([`4951c7d`](https://github.com/actions-rs-plus/core/commit/4951c7d4c4fad1ed321e5c847309e7a14ee95841))
- Renovate > dependabot by [Kristof Mattei](https://github.com/kristof-mattei) ([`8ee0445`](https://github.com/actions-rs-plus/core/commit/8ee04451221aac4df337d9a4469eeae069f64634))
- Bump versions by [Kristof Mattei](https://github.com/kristof-mattei) ([`d35ba0b`](https://github.com/actions-rs-plus/core/commit/d35ba0ba67994d1d4386645d09ad73b03f5478b1))
- Moved stuff around, updated packages, more typescript by [Kristof Mattei](https://github.com/kristof-mattei) ([`4f0e149`](https://github.com/actions-rs-plus/core/commit/4f0e149e0e56be0ec3418f37e36f47dbd946178a))
- Use jest-junit for now by [Kristof Mattei](https://github.com/kristof-mattei) ([`3b73639`](https://github.com/actions-rs-plus/core/commit/3b73639c94e004fe7830000ce6a6ad0c3700c60b))
- Pin npm version to max that Node v16 supports by [Kristof Mattei](https://github.com/kristof-mattei) ([`1cbe38a`](https://github.com/actions-rs-plus/core/commit/1cbe38a5fc6fd85d19ae9f1b455c7057b46e008d))
- Lint error by [Kristof Mattei](https://github.com/kristof-mattei) ([`5c992a7`](https://github.com/actions-rs-plus/core/commit/5c992a731a1fe15cf562dbb2f72e9854605475e0))
- Set id by [Kristof Mattei](https://github.com/kristof-mattei) ([`91dae8a`](https://github.com/actions-rs-plus/core/commit/91dae8a6f019661f1a9036f7e185d7a3c99f7912))
- Set correct script by [Kristof Mattei](https://github.com/kristof-mattei) ([`40eae97`](https://github.com/actions-rs-plus/core/commit/40eae97482c26f3cce315952f3cda3196dddfdd1))
- Renovate process on fork by [Kristof Mattei](https://github.com/kristof-mattei) ([`197a643`](https://github.com/actions-rs-plus/core/commit/197a64366446732db55b6c189b0f74bae886fbc9))
- Set version by [Kristof Mattei](https://github.com/kristof-mattei) ([`416cd04`](https://github.com/actions-rs-plus/core/commit/416cd04bea18317d23cd9e936e7fa666acdcfe51))
- Move dependencies by [Kristof Mattei](https://github.com/kristof-mattei) ([`68a0131`](https://github.com/actions-rs-plus/core/commit/68a013126e093067dd9effa81f3b006877d24705))
- Also bump prettier by [Kristof Mattei](https://github.com/kristof-mattei) ([`c1f4c7d`](https://github.com/actions-rs-plus/core/commit/c1f4c7de67ca87e7130c8be9db943807d1f2d69b))
- Renew dependency cruiser config, setting tsPreCompilationDeps to ensure type files are not marked as orphans by [Kristof Mattei](https://github.com/kristof-mattei) ([`2d00ac9`](https://github.com/actions-rs-plus/core/commit/2d00ac99d21dfade814aa6d9af5de58c65253ea5))
- Eslint by [Kristof Mattei](https://github.com/kristof-mattei) ([`a08ea08`](https://github.com/actions-rs-plus/core/commit/a08ea08d5edc5e57c0fbbc1b59dc52ff15b77941))
- Eslint config update by [Kristof Mattei](https://github.com/kristof-mattei) ([`a72e06c`](https://github.com/actions-rs-plus/core/commit/a72e06c1a1c1621c462ecaaadd812d6aecd6c149))
- Eslint config update packages by [Kristof Mattei](https://github.com/kristof-mattei) ([`28ed2b4`](https://github.com/actions-rs-plus/core/commit/28ed2b4b0e07bad5d56a7bb0aeaec5e8910e20f0))
- Ran eslint by [Kristof Mattei](https://github.com/kristof-mattei) ([`03b06dd`](https://github.com/actions-rs-plus/core/commit/03b06dd7c8363a239554773eafe3b64b4c8ae6a2))
- Jest config + setup in ts by [Kristof Mattei](https://github.com/kristof-mattei) ([`fc23a6c`](https://github.com/actions-rs-plus/core/commit/fc23a6c9b0e57376af93be0e965783dfef08e096))
- Set correct application in http client & log which cache key was used by [Kristof Mattei](https://github.com/kristof-mattei) ([`77086e9`](https://github.com/actions-rs-plus/core/commit/77086e9b685dd2aab20debe22dcb41cb94d3c53d))
- Test release by [Kristof Mattei](https://github.com/kristof-mattei) ([`a3ddb27`](https://github.com/actions-rs-plus/core/commit/a3ddb27633f6527c029e8145640d80000eccad3a))
- Script to run release by [Kristof Mattei](https://github.com/kristof-mattei) ([`d89c290`](https://github.com/actions-rs-plus/core/commit/d89c290d81ae9838233b29bbc511f8b8a26a0d1d))
- Add required packages by [Kristof Mattei](https://github.com/kristof-mattei) ([`8894e55`](https://github.com/actions-rs-plus/core/commit/8894e55e5e2c9f2925d802e448d615e6fc3b9ffa))
- Add releaes config by [Kristof Mattei](https://github.com/kristof-mattei) ([`61fd09e`](https://github.com/actions-rs-plus/core/commit/61fd09e6f0e3f09ff2244da19614c0c3b70aa57b))
- Add missing conventional-changelog-conventionalcommits for semantic release by [Kristof Mattei](https://github.com/kristof-mattei) ([`0bc1cfe`](https://github.com/actions-rs-plus/core/commit/0bc1cfeaef68024050033462750fc51130e7dd3d))

### ⚙️ Miscellaneous Tasks

- *(deps)* Bump dorny/paths-filter from 2.11.0 to 2.11.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`7abad04`](https://github.com/actions-rs-plus/core/commit/7abad04cd4d075e5d2a8e6d8962f4afdd7413214))
- *(deps)* Bump actions/setup-node from 3.5.0 to 3.5.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`7cca432`](https://github.com/actions-rs-plus/core/commit/7cca432656a7d0c84b8ed85a4b1c874f345b8142))
- *(deps)* Bump dependabot/fetch-metadata from 1.3.4 to 1.3.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`0a6776a`](https://github.com/actions-rs-plus/core/commit/0a6776a5ecb8a6d05bc75935451877fc682e00d7))
- *(deps)* Bump enricomi/publish-unit-test-result-action by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`eded0f8`](https://github.com/actions-rs-plus/core/commit/eded0f885e50ff359120e9f56aea99fb22baa449))
- *(deps)* Bump @actions/cache from 2.0.6 to 3.0.6 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`25635a8`](https://github.com/actions-rs-plus/core/commit/25635a8def699a8ce4a1ee24efc068520cdab640))
- *(deps)* Bump @actions/github from 5.0.3 to 5.1.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`6f92c9e`](https://github.com/actions-rs-plus/core/commit/6f92c9ec668732a9e5999d106490811c7e535e95))
- *(deps)* Bump semver and @types/semver by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`ef44e10`](https://github.com/actions-rs-plus/core/commit/ef44e106ddb18b8e0fea9aa35721fd03ade9de31))
- *(deps)* Bump @octokit/graphql from 4.8.0 to 5.0.4 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f1351ed`](https://github.com/actions-rs-plus/core/commit/f1351edd4486144c273b030df412499bf24b122f))
- *(deps)* Bump actions/checkout from 3.1.0 to 3.2.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f1ac2cf`](https://github.com/actions-rs-plus/core/commit/f1ac2cf17ff25d1f17a5da73dbb86f25a05d3f53))
- *(deps)* Bump actions/checkout from 3.2.0 to 3.3.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`b542ca6`](https://github.com/actions-rs-plus/core/commit/b542ca65d51088b031838e1121be31f22e8f6431))
- *(deps)* Bump actions/setup-node from 3.5.1 to 3.6.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`6c4240f`](https://github.com/actions-rs-plus/core/commit/6c4240f6c3618aa5d6184213f7220f1e41d4cc32))
- *(deps)* Bump dependabot/fetch-metadata from 1.3.5 to 1.3.6 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`914fb7e`](https://github.com/actions-rs-plus/core/commit/914fb7e9adbed8827e55ea55265743b2a8ba4268))
- *(deps)* Bump actions/checkout from 3.3.0 to 3.5.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`6e0949d`](https://github.com/actions-rs-plus/core/commit/6e0949db68ef5001ec2ac3186a6573c872f9bf7b))
- *(deps)* Bump actions/checkout from 3.5.1 to 3.5.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`1893a8b`](https://github.com/actions-rs-plus/core/commit/1893a8b44e8f3de9e2ea17bff107bd1664ba28e4))
- *(deps)* Bump dependabot/fetch-metadata from 1.3.6 to 1.4.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`8372248`](https://github.com/actions-rs-plus/core/commit/8372248e7782fbe07dd851d5bed545c709b2bd77))
- *(deps)* Bump dependabot/fetch-metadata from 1.4.0 to 1.5.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`3bc8313`](https://github.com/actions-rs-plus/core/commit/3bc83130af8a089615dd6880190d6298c260f176))
- *(deps)* Bump dependabot/fetch-metadata from 1.5.0 to 1.5.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`877a326`](https://github.com/actions-rs-plus/core/commit/877a326e2ea6a6b54150098f314a8f300d1e86cb))
- *(deps)* Bump actions/checkout from 3.5.2 to 3.5.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`7c280ed`](https://github.com/actions-rs-plus/core/commit/7c280ed0fda01bf6ea06bca8b985062a96e5a0a6))
- *(deps)* Bump dependabot/fetch-metadata from 1.5.1 to 1.6.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`c797ef4`](https://github.com/actions-rs-plus/core/commit/c797ef4d65ef19b72c4bf7c24b971b7ce0b5827a))
- *(deps)* Bump actions/setup-node from 3.6.0 to 3.7.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`6bffaca`](https://github.com/actions-rs-plus/core/commit/6bffaca71fdb831d6eab1d4017906acc437dee5f))
- *(deps)* Bump actions/setup-node from 3.7.0 to 3.8.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`c2cdaef`](https://github.com/actions-rs-plus/core/commit/c2cdaefe9a4738f45bc9f3f002a32cdc8625b327))
- *(deps)* Bump actions/setup-node from 3.8.0 to 3.8.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`176d537`](https://github.com/actions-rs-plus/core/commit/176d5378c0624455aeba67d0d5b72cad1d3d7d2e))
- *(deps)* Bump actions/checkout from 3.5.3 to 3.6.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`ff185cf`](https://github.com/actions-rs-plus/core/commit/ff185cfc91277653181d7be19ca88cf3314f5974))
- *(deps-dev)* Bump jest-junit from 13.2.0 to 15.0.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`a49b77d`](https://github.com/actions-rs-plus/core/commit/a49b77d4b347d28a49691017582f51c960f69c7b))
- *(deps-dev)* Bump @types/node from 17.0.43 to 18.11.9 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`0e68a24`](https://github.com/actions-rs-plus/core/commit/0e68a24982fd6e9ef7c24604a6a226471f43f8ca))
- *(deps-dev)* Bump prettier from 2.7.1 to 2.8.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`234fb5f`](https://github.com/actions-rs-plus/core/commit/234fb5f5063468edfee42ac4a8e497a3055bb41a))
- *(deps-dev)* Bump eslint from 8.18.0 to 8.28.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`19e927c`](https://github.com/actions-rs-plus/core/commit/19e927cf5479b4f600f60e11a72efcc4b41e960b))
- *(deps-dev)* Bump husky from 8.0.1 to 8.0.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`a7b653a`](https://github.com/actions-rs-plus/core/commit/a7b653a4163aa63194a7099ab9d321bbfdcf88c9))
- *(deps-dev)* Bump typescript from 4.7.4 to 4.9.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`c44e203`](https://github.com/actions-rs-plus/core/commit/c44e2038e6cba36aa3828d47c59819c5911bd6f5))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`37aea08`](https://github.com/actions-rs-plus/core/commit/37aea0842ded392fe00771c0429d21bff32f7487))
- *(deps-dev)* Bump eslint-plugin-prettier from 4.0.0 to 4.2.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`5dfa9c9`](https://github.com/actions-rs-plus/core/commit/5dfa9c90927f277d78eb79e5ad37190c1015aa99))
- *(deps-dev)* Bump dependency-cruiser from 12.0.1 to 12.1.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`dd48441`](https://github.com/actions-rs-plus/core/commit/dd484410b56aa4d60208a31a2dd37a9b282885dd))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`5b5534f`](https://github.com/actions-rs-plus/core/commit/5b5534f8f096e3553c42c899545caa24b6bc5c76))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.44.0 to 5.45.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`8c7dc4e`](https://github.com/actions-rs-plus/core/commit/8c7dc4edb247ca1bc3179c96e4da309ab9cc5a82))
- *(deps-dev)* Bump @types/node from 18.11.9 to 18.11.10 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`e740991`](https://github.com/actions-rs-plus/core/commit/e7409919894bb0e3780655fcff3ed4ddf720b6a0))
- *(deps-dev)* Bump @types/jest from 29.2.3 to 29.2.4 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2f88fb9`](https://github.com/actions-rs-plus/core/commit/2f88fb97a0f300bd4488727e68629e07fdd620e8))
- *(deps-dev)* Bump lint-staged from 13.0.4 to 13.1.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f5ae5a3`](https://github.com/actions-rs-plus/core/commit/f5ae5a3b14447500b98849c36ed712b9c4d5bb12))
- *(deps-dev)* Bump eslint from 8.28.0 to 8.29.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`6d98459`](https://github.com/actions-rs-plus/core/commit/6d984596705758bc6840c86293f978bf60a79913))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`02c6c04`](https://github.com/actions-rs-plus/core/commit/02c6c0497172338ed59b194db8bd69c49054b838))
- *(deps-dev)* Bump @types/node from 18.11.10 to 18.11.11 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`73a5b0e`](https://github.com/actions-rs-plus/core/commit/73a5b0eedad76526d6996aaf6e3e34eb43c9f19b))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.45.0 to 5.45.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`3462bdc`](https://github.com/actions-rs-plus/core/commit/3462bdc13f4e47695b8879c5e81b5ee4c52a935e))
- *(deps-dev)* Bump prettier from 2.8.0 to 2.8.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2590d24`](https://github.com/actions-rs-plus/core/commit/2590d24b1cc0e7998e08e8a84db5c4f4bf2af048))
- *(deps-dev)* Bump typescript from 4.9.3 to 4.9.4 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`d342651`](https://github.com/actions-rs-plus/core/commit/d34265156fe3f6bcc4b0f88036eb52bf60e93da2))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`e4ff12f`](https://github.com/actions-rs-plus/core/commit/e4ff12f967cba4d6303d11d0953bd22b540bccf1))
- *(deps-dev)* Bump @types/node from 18.11.11 to 18.11.12 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`b9a9189`](https://github.com/actions-rs-plus/core/commit/b9a91894da66381e8551a0b7d091ba419c16f7c7))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.45.1 to 5.46.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`ab7efc0`](https://github.com/actions-rs-plus/core/commit/ab7efc0326ebc1643d77ff028607ccd10ce11ad6))
- *(deps-dev)* Bump @types/node from 18.11.12 to 18.11.13 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`06f318a`](https://github.com/actions-rs-plus/core/commit/06f318ac3c10eb0a7689a24230cce7443b0a0e48))
- *(deps-dev)* Bump @types/node from 18.11.13 to 18.11.14 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`98e1eb8`](https://github.com/actions-rs-plus/core/commit/98e1eb8d66decf3551cfd286dfda50c741c64a59))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.46.0 to 5.46.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`a2eb86d`](https://github.com/actions-rs-plus/core/commit/a2eb86d1f0fbd300c96d3cf12a30572d72b3ac53))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`6a92ff8`](https://github.com/actions-rs-plus/core/commit/6a92ff87acb5cace377fdef251f42d6d30fe627a))
- *(deps-dev)* Bump @types/node from 18.11.14 to 18.11.15 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`e3aa4b7`](https://github.com/actions-rs-plus/core/commit/e3aa4b7765926392da4cb84006ae3f2156fb0e44))
- *(deps-dev)* Bump eslint from 8.29.0 to 8.30.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`bc9bf6f`](https://github.com/actions-rs-plus/core/commit/bc9bf6f02318b41f221a9c6990597d124990def8))
- *(deps-dev)* Bump @types/node from 18.11.15 to 18.11.17 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2d14c01`](https://github.com/actions-rs-plus/core/commit/2d14c0110c38173311bf0ce4de8f031b8c412040))
- *(deps-dev)* Bump dependency-cruiser from 12.1.0 to 12.1.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`5ebd0e5`](https://github.com/actions-rs-plus/core/commit/5ebd0e5388af7568eec811fbd55f636e580ede74))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.46.1 to 5.47.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`fc24297`](https://github.com/actions-rs-plus/core/commit/fc242970e2347982334d4a7c0b680413fcb2300f))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2f24c7b`](https://github.com/actions-rs-plus/core/commit/2f24c7bd53445ce87578e9f920ea0263cecd362f))
- *(deps-dev)* Bump @actions/cache from 3.0.6 to 3.1.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`e64955c`](https://github.com/actions-rs-plus/core/commit/e64955c6c6341e8ac2012faceaeb8ff7a9eef215))
- *(deps-dev)* Bump dependency-cruiser from 12.1.1 to 12.2.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`563c56d`](https://github.com/actions-rs-plus/core/commit/563c56d9318ab1abd486dbfb7ea9e448f755e5d1))
- *(deps-dev)* Bump @types/node from 18.11.17 to 18.11.18 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`9c029a0`](https://github.com/actions-rs-plus/core/commit/9c029a0e5bcbd2c31d0ff7aaa45b85838a7676b6))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.47.0 to 5.47.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`c61055a`](https://github.com/actions-rs-plus/core/commit/c61055aa87336a573a7eb0151e627a74d8244b73))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2db52ae`](https://github.com/actions-rs-plus/core/commit/2db52ae03cc4b690a3782c39338b52ef098c9f8a))
- *(deps-dev)* Bump @actions/cache from 3.1.0 to 3.1.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`bd1e2e3`](https://github.com/actions-rs-plus/core/commit/bd1e2e3e5e3c67b4ed133ce25c0afa9943e6df21))
- *(deps-dev)* Bump dependency-cruiser from 12.2.0 to 12.3.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2af93d6`](https://github.com/actions-rs-plus/core/commit/2af93d6423e91989b27a544eec035b73f4f8f4c9))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`81d7083`](https://github.com/actions-rs-plus/core/commit/81d7083d5c30dbb20328e672bdb83702c1a859b2))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.47.1 to 5.48.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`049c8cf`](https://github.com/actions-rs-plus/core/commit/049c8cf4e8c1ef1ffc3cf815230660fd9c961910))
- *(deps-dev)* Bump eslint from 8.30.0 to 8.31.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`e644db8`](https://github.com/actions-rs-plus/core/commit/e644db89faa9549a139d6d7873714446b985a226))
- *(deps-dev)* Bump @types/jest from 29.2.4 to 29.2.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`753580f`](https://github.com/actions-rs-plus/core/commit/753580f036ac221f142399075c2e6991af1c5d0d))
- *(deps-dev)* Bump eslint-config-prettier from 8.5.0 to 8.6.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`1bd144c`](https://github.com/actions-rs-plus/core/commit/1bd144c31b046e0aab36532d29b22098315fdaf9))
- *(deps-dev)* Bump husky from 8.0.2 to 8.0.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`28b23b6`](https://github.com/actions-rs-plus/core/commit/28b23b6b71b64a16735a181e5b7b20b5545b499c))
- *(deps-dev)* Bump @actions/cache from 3.1.1 to 3.1.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`d1340ec`](https://github.com/actions-rs-plus/core/commit/d1340ec93901309d30eede97b8ee6c1dd343f044))
- *(deps-dev)* Bump prettier from 2.8.1 to 2.8.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`87f54ca`](https://github.com/actions-rs-plus/core/commit/87f54cae22acc096103ebccea610c605c861028a))
- *(deps-dev)* Bump dependency-cruiser from 12.3.0 to 12.4.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`acb22c8`](https://github.com/actions-rs-plus/core/commit/acb22c8c915e9f305b9b91241b004dbf418af7ee))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`b774531`](https://github.com/actions-rs-plus/core/commit/b77453177dc92e314124f13e54f796bfa13134dc))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.48.0 to 5.48.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`6e7e5b9`](https://github.com/actions-rs-plus/core/commit/6e7e5b9bebad2fe28edd58919af917d5a82ab1a3))
- *(deps-dev)* Bump eslint-plugin-import from 2.26.0 to 2.27.4 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`d9a4b88`](https://github.com/actions-rs-plus/core/commit/d9a4b88bb7c04d6cecbc3af031ddb2a22090d7c7))
- *(deps-dev)* Bump eslint-import-resolver-typescript by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`4f6332f`](https://github.com/actions-rs-plus/core/commit/4f6332f27541a17fe5e21b459e10cdc31b828d0b))
- *(deps-dev)* Bump ts-jest from 29.0.3 to 29.0.4 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`ae8ec13`](https://github.com/actions-rs-plus/core/commit/ae8ec13547b1f2317c745f9cc24e7dc711357593))
- *(deps-dev)* Bump eslint from 8.31.0 to 8.32.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`93ed521`](https://github.com/actions-rs-plus/core/commit/93ed52124d4c067ad8ed173338bdbdff0a387c37))
- *(deps-dev)* Bump prettier from 2.8.2 to 2.8.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`17ab71c`](https://github.com/actions-rs-plus/core/commit/17ab71cc9f43cf1712afa44c92edc37ccccfb11d))
- *(deps-dev)* Bump ts-jest from 29.0.4 to 29.0.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`e9db516`](https://github.com/actions-rs-plus/core/commit/e9db516af583a0d2d1b7ef535aa42923ccd392a3))
- *(deps-dev)* Bump dependency-cruiser from 12.4.0 to 12.5.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`edb60fc`](https://github.com/actions-rs-plus/core/commit/edb60fc4b761cc9ccedc4eb9e6b0e0c90658e9c2))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`c3a7c54`](https://github.com/actions-rs-plus/core/commit/c3a7c54cf9e1cf3bae1f0440953deae56e242482))
- *(deps-dev)* Bump eslint-plugin-import from 2.27.4 to 2.27.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`66ba876`](https://github.com/actions-rs-plus/core/commit/66ba87621c4fc88ef80e9019f19585de39e972af))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.48.1 to 5.48.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`bc2f918`](https://github.com/actions-rs-plus/core/commit/bc2f918412c06e3724d1b76d3005af4fb1e6374e))
- *(deps-dev)* Bump @types/jest from 29.2.5 to 29.2.6 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`c6f11ed`](https://github.com/actions-rs-plus/core/commit/c6f11eddc9fa7193cd3b64fb6877bd5a74c232f5))
- *(deps-dev)* Bump dependency-cruiser from 12.5.0 to 12.6.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`1efa982`](https://github.com/actions-rs-plus/core/commit/1efa98224bdff8d57e4595bf352f71775744ef9b))
- *(deps-dev)* Bump @octokit/rest from 19.0.5 to 19.0.7 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`182c24a`](https://github.com/actions-rs-plus/core/commit/182c24a1f837812e6ec20d42c5e1d4f197e01bbe))
- *(deps-dev)* Bump @octokit/graphql from 5.0.4 to 5.0.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`a27380a`](https://github.com/actions-rs-plus/core/commit/a27380a4bceaafdd787e3ab7bb1a775ada552adb))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`203c506`](https://github.com/actions-rs-plus/core/commit/203c5067df9f44de7d2d6303f89262c4737eba12))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.48.2 to 5.49.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`a4d10f8`](https://github.com/actions-rs-plus/core/commit/a4d10f8bb982ef73b879234f4f9998d60528f756))
- *(deps-dev)* Bump jest and @types/jest by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`d0c59eb`](https://github.com/actions-rs-plus/core/commit/d0c59eb8771f4a78025cfe3d91bae5de9c67efa9))
- *(deps-dev)* Bump eslint from 8.32.0 to 8.33.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f077ea6`](https://github.com/actions-rs-plus/core/commit/f077ea6705c339951cc88b69605e95550a159de9))
- *(deps-dev)* Bump typescript from 4.9.4 to 4.9.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`02fb159`](https://github.com/actions-rs-plus/core/commit/02fb159b20bef7b900b8733e2e23e3a6cdf433d2))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.49.0 to 5.50.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`fbfcb6e`](https://github.com/actions-rs-plus/core/commit/fbfcb6eab627511b97efbf72745ffdbf1cf9c579))
- *(deps-dev)* Bump dependency-cruiser from 12.6.0 to 12.7.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`cebfc5b`](https://github.com/actions-rs-plus/core/commit/cebfc5ba9063667fe2bfc2f12c91c7413eadebbb))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`4b2f361`](https://github.com/actions-rs-plus/core/commit/4b2f3615aa2ab9d4feb788a066e6497193c1bad2))
- *(deps-dev)* Bump @types/node from 18.11.18 to 18.11.19 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`fb34f1b`](https://github.com/actions-rs-plus/core/commit/fb34f1bf3a85f53071c512491d18ba9ca3b93ea2))
- *(deps-dev)* Bump lint-staged from 13.1.0 to 13.1.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`0f107ae`](https://github.com/actions-rs-plus/core/commit/0f107ae24f82a8a9139a08c536b092cb31206239))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`1ce3f3f`](https://github.com/actions-rs-plus/core/commit/1ce3f3f5b76a0404b2fca203212dc76b3d37d007))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.50.0 to 5.51.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`9fc63dd`](https://github.com/actions-rs-plus/core/commit/9fc63dd6a69ac45dbab6608c2df21f73f3421855))
- *(deps-dev)* Bump prettier from 2.8.3 to 2.8.4 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`97f6898`](https://github.com/actions-rs-plus/core/commit/97f6898c303417c5845b57b26d1428c7c8adf8ea))
- *(deps-dev)* Bump jest from 29.4.1 to 29.4.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`3d9a1a1`](https://github.com/actions-rs-plus/core/commit/3d9a1a1f0c50133aa6cdb5dcab5f33ef8796905d))
- *(deps-dev)* Bump @types/node from 18.11.19 to 18.13.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`b0eea91`](https://github.com/actions-rs-plus/core/commit/b0eea918cf5c6e247af0cf0e29b5a09a5abc8eed))
- *(deps-dev)* Bump dependency-cruiser from 12.7.0 to 12.7.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2e52507`](https://github.com/actions-rs-plus/core/commit/2e525071b199148ff3b8c7d00bb25c77d5a6581d))
- *(deps-dev)* Bump @actions/cache from 3.1.2 to 3.1.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`b5fbb68`](https://github.com/actions-rs-plus/core/commit/b5fbb68d7e7baf0bfc639394f5a625bde1345462))
- *(deps-dev)* Bump eslint from 8.33.0 to 8.34.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`a03b12d`](https://github.com/actions-rs-plus/core/commit/a03b12d2a0799d6521574c9c834eda2c5ab29d3c))
- *(deps-dev)* Bump dependency-cruiser from 12.7.1 to 12.9.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`32746e3`](https://github.com/actions-rs-plus/core/commit/32746e3a7cfc01619a92dffbbb410ed2b81f5c43))
- *(deps-dev)* Bump lint-staged from 13.1.1 to 13.1.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`cf53b44`](https://github.com/actions-rs-plus/core/commit/cf53b441ffbf155377294ec9dfbf0db3cf38df53))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2ae3397`](https://github.com/actions-rs-plus/core/commit/2ae3397fe82fc2906c4d5c67faa2dcc252f73a09))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.51.0 to 5.52.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`13e45d0`](https://github.com/actions-rs-plus/core/commit/13e45d03c9249c094d8526d317591acc9b2fb198))
- *(deps-dev)* Bump jest from 29.4.2 to 29.4.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`5cec69f`](https://github.com/actions-rs-plus/core/commit/5cec69f49e52a05a8b99deb1d1e44fbda8c25a85))
- *(deps-dev)* Bump dependency-cruiser from 12.9.0 to 12.10.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`70621c6`](https://github.com/actions-rs-plus/core/commit/70621c6247f115a4e5c3aa8af4a057fbaa8fd920))
- *(deps-dev)* Bump @types/node from 18.13.0 to 18.14.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`b22133e`](https://github.com/actions-rs-plus/core/commit/b22133e154f41219ad31e86d22c86fbc84055fd8))
- *(deps-dev)* Bump @actions/cache from 3.1.3 to 3.1.4 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`1bf5568`](https://github.com/actions-rs-plus/core/commit/1bf556870e09e0b041a69d16db1e20ce5f3dc703))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`bd567be`](https://github.com/actions-rs-plus/core/commit/bd567be24197889de6d5af6c21c3b2bc23c536fc))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.52.0 to 5.53.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`4904117`](https://github.com/actions-rs-plus/core/commit/49041177a6f79b926b05e2b9e54d22f24127e731))
- *(deps-dev)* Bump @types/node from 18.14.0 to 18.14.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`716534d`](https://github.com/actions-rs-plus/core/commit/716534dc587c23e6f8c09b3cc96a8194912be040))
- *(deps-dev)* Bump @types/node from 18.14.1 to 18.14.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2e746c7`](https://github.com/actions-rs-plus/core/commit/2e746c796b0b17a9144c8da2e4f9d70564a1acd6))
- *(deps-dev)* Bump eslint from 8.34.0 to 8.35.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`979f39e`](https://github.com/actions-rs-plus/core/commit/979f39e62181440577fc2720c77477a42d3701f6))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`ef59476`](https://github.com/actions-rs-plus/core/commit/ef59476a8a58135d78fa10382b199ce0b55a3aaf))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.53.0 to 5.54.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`339e569`](https://github.com/actions-rs-plus/core/commit/339e569f368d58a295de8fa027fecb74541ec658))
- *(deps-dev)* Bump @types/node from 18.14.2 to 18.14.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`4d788c5`](https://github.com/actions-rs-plus/core/commit/4d788c5eda66b7e3ce5009b99921b50f3466e067))
- *(deps-dev)* Bump @types/node from 18.14.3 to 18.14.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`35ce6c2`](https://github.com/actions-rs-plus/core/commit/35ce6c2d26aa79a0639e1525b3c5a10c06e96143))
- *(deps-dev)* Bump @types/node from 18.14.5 to 18.14.6 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f0549a0`](https://github.com/actions-rs-plus/core/commit/f0549a0ecb017571858266203209ca7fb4dc4a41))
- *(deps-dev)* Bump eslint-config-prettier from 8.6.0 to 8.7.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`ffbe72e`](https://github.com/actions-rs-plus/core/commit/ffbe72e01d3ee3bdff8d06d299b8465a27dfbda1))
- *(deps-dev)* Bump jest from 29.4.3 to 29.5.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`2741086`](https://github.com/actions-rs-plus/core/commit/2741086ed7cc9d3f142cad2678687c30d5f6bc41))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`95473d0`](https://github.com/actions-rs-plus/core/commit/95473d056a69934dc74caeed74b87e4178a1e49d))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.54.0 to 5.54.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`60d5458`](https://github.com/actions-rs-plus/core/commit/60d545801ef4a3c3e3ebd6e050f6bc99273cca6c))
- *(deps-dev)* Bump @actions/cache from 3.1.4 to 3.2.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`dbf35bc`](https://github.com/actions-rs-plus/core/commit/dbf35bce804b51762e89ec36a3ee74fac23600aa))
- *(deps-dev)* Bump @types/node from 18.14.6 to 18.15.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`447c4ec`](https://github.com/actions-rs-plus/core/commit/447c4ec485784c498431d59fc954dbddd4d2c3ba))
- *(deps-dev)* Bump @actions/cache from 3.2.0 to 3.2.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`4ae7dac`](https://github.com/actions-rs-plus/core/commit/4ae7dac3d933c34fa0a547f52b6f80b38745a18f))
- *(deps-dev)* Bump lint-staged from 13.1.2 to 13.2.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`06cc2ef`](https://github.com/actions-rs-plus/core/commit/06cc2ef7ec0bd5e129423a8774976fe1f9bcd077))
- *(deps-dev)* Bump dependency-cruiser from 12.10.0 to 12.10.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`91ed2db`](https://github.com/actions-rs-plus/core/commit/91ed2db27c396ad72410d5a0d110dd2d7fe6e7ac))
- *(deps-dev)* Bump @types/node from 18.15.0 to 18.15.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`be680ca`](https://github.com/actions-rs-plus/core/commit/be680cafec843a4c939298d1252e5b5683c938af))
- *(deps-dev)* Bump @types/node from 18.15.1 to 18.15.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`670db20`](https://github.com/actions-rs-plus/core/commit/670db207babfe52c4993e9667dab0aa4f1006d51))
- *(deps-dev)* Bump eslint from 8.35.0 to 8.36.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`86e79d9`](https://github.com/actions-rs-plus/core/commit/86e79d9181a9d416944b812449c31f15ef33cf7f))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.54.1 to 5.55.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f094748`](https://github.com/actions-rs-plus/core/commit/f094748db8bc460e2b299334b4ff59f234a20f09))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`1fd8aca`](https://github.com/actions-rs-plus/core/commit/1fd8aca8c818620824db4eb2f9b30926cd357ec6))
- *(deps-dev)* Bump @types/jest from 29.4.0 to 29.4.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`378f685`](https://github.com/actions-rs-plus/core/commit/378f6850699bba3f7be86009e2dba9b7b8ec632c))
- *(deps-dev)* Bump @types/jest from 29.4.1 to 29.4.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`7b853e8`](https://github.com/actions-rs-plus/core/commit/7b853e84d4ca1ac072724035b2173f2b34fa0638))
- *(deps-dev)* Bump @types/jest from 29.4.2 to 29.4.4 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`61ed10c`](https://github.com/actions-rs-plus/core/commit/61ed10c0871660e9155692f80e8c105c767d5a5b))
- *(deps-dev)* Bump @types/jest from 29.4.4 to 29.5.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`bea090d`](https://github.com/actions-rs-plus/core/commit/bea090d3cdde4aa8de7cb6c971888644e538339a))
- *(deps-dev)* Bump @actions/io from 1.1.2 to 1.1.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`a91886c`](https://github.com/actions-rs-plus/core/commit/a91886c16cf865f6baac1b644cea1795ad84938b))
- *(deps-dev)* Bump dependency-cruiser from 12.10.1 to 12.11.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`c84d357`](https://github.com/actions-rs-plus/core/commit/c84d357767f872aa1dbc9bbbea1a6b62cf853f5c))
- *(deps-dev)* Bump prettier from 2.8.4 to 2.8.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f32f456`](https://github.com/actions-rs-plus/core/commit/f32f456bf29e18835e76dd100d90c779653fa7b7))
- *(deps-dev)* Bump @types/node from 18.15.3 to 18.15.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`6e1b873`](https://github.com/actions-rs-plus/core/commit/6e1b873bde0026e0ff2ac83a3204835fbcc17e86))
- *(deps-dev)* Bump eslint-config-prettier from 8.7.0 to 8.8.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`a49a6e3`](https://github.com/actions-rs-plus/core/commit/a49a6e33b6bf6e0045c364a9c4610de03b8c4772))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`eea2849`](https://github.com/actions-rs-plus/core/commit/eea2849498254eb823401186bf9a1170afc55da2))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.55.0 to 5.56.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`75fbc21`](https://github.com/actions-rs-plus/core/commit/75fbc21d100880ccbd4e4e7cc88f54b67dd61dd0))
- *(deps-dev)* Bump prettier from 2.8.5 to 2.8.6 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`349adba`](https://github.com/actions-rs-plus/core/commit/349adbaf39d754046d320b10a464875a8fa5943e))
- *(deps-dev)* Bump @types/node from 18.15.5 to 18.15.6 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`879810e`](https://github.com/actions-rs-plus/core/commit/879810e34cbb1085110a94436a57232a6fc2bb5c))
- *(deps-dev)* Bump prettier from 2.8.6 to 2.8.7 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`b519138`](https://github.com/actions-rs-plus/core/commit/b5191380296e8a76629ef8cccaac172593940f66))
- *(deps-dev)* Bump @types/node from 18.15.6 to 18.15.10 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`d1bfb01`](https://github.com/actions-rs-plus/core/commit/d1bfb018de53ebe19affae2169c87b71d35de96e))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.56.0 to 5.57.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`473ae12`](https://github.com/actions-rs-plus/core/commit/473ae123af502d66e41c4b4c39230c4754193c23))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f486b77`](https://github.com/actions-rs-plus/core/commit/f486b77fe1d408a8a79937c9b52c964b87a4cbf0))
- *(deps-dev)* Bump eslint from 8.36.0 to 8.37.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f1e0cea`](https://github.com/actions-rs-plus/core/commit/f1e0ceabfa650f84ff03fb703b20eca59e75401f))
- *(deps-dev)* Bump @types/node from 18.15.10 to 18.15.11 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`dbcf862`](https://github.com/actions-rs-plus/core/commit/dbcf8629413cb41906be552803a9664111c9984d))
- *(deps-dev)* Bump eslint-import-resolver-typescript by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`06ff0ed`](https://github.com/actions-rs-plus/core/commit/06ff0edc5e85a0151f44a764caea3e10c383021f))
- *(deps-dev)* Bump dependency-cruiser from 12.11.0 to 12.11.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`429ae6d`](https://github.com/actions-rs-plus/core/commit/429ae6dfb438a6e63f0b3e1540404ce235169a61))
- *(deps-dev)* Bump ts-jest from 29.0.5 to 29.1.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f47e19a`](https://github.com/actions-rs-plus/core/commit/f47e19a95e7402436934f87af91794f5bc775be0))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`d75f5e5`](https://github.com/actions-rs-plus/core/commit/d75f5e583d8ad315c0d3fa2e966938bcac46c196))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.57.0 to 5.57.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`3ba61e7`](https://github.com/actions-rs-plus/core/commit/3ba61e7879d5193409981ebb933fc25a3df814ea))
- *(deps-dev)* Bump eslint-import-resolver-typescript by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`e18a055`](https://github.com/actions-rs-plus/core/commit/e18a055618df73410b905f2df5bc2c06dd1a6653))
- *(deps-dev)* Bump eslint from 8.37.0 to 8.38.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`9ff32f3`](https://github.com/actions-rs-plus/core/commit/9ff32f37039d92f29d557708acca63b6de0cdad2))
- *(deps-dev)* Bump lint-staged from 13.2.0 to 13.2.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`1235f22`](https://github.com/actions-rs-plus/core/commit/1235f22594fb1ebb487851705b40796ed6f310d8))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`8db77fe`](https://github.com/actions-rs-plus/core/commit/8db77fe0d765259f9722501393f791a65f2071ad))
- *(deps-dev)* Bump semver from 7.3.8 to 7.4.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`013bce5`](https://github.com/actions-rs-plus/core/commit/013bce5b7b4677f658ce5224ea38a031dfbd2ae6))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.57.1 to 5.58.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`66d6fed`](https://github.com/actions-rs-plus/core/commit/66d6fed1448109a10bedab58f1f2d33d16eee080))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.58.0 to 5.59.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`3e7373c`](https://github.com/actions-rs-plus/core/commit/3e7373c603e4f9764c9c8b6e22360fcd92b0c2ac))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`ea7d1f3`](https://github.com/actions-rs-plus/core/commit/ea7d1f37f5b57c6e1f2aeef8cdcb7d75f5760835))
- *(deps-dev)* Bump semver from 7.4.0 to 7.5.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`95e3f2f`](https://github.com/actions-rs-plus/core/commit/95e3f2fa6a672f2e9c9efca14b1f26bf2e1d6fbe))
- *(deps-dev)* Bump eslint from 8.38.0 to 8.39.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`10e03db`](https://github.com/actions-rs-plus/core/commit/10e03db6e9293efcb5233c9caf8c21dd37eb1119))
- *(deps-dev)* Bump prettier from 2.8.7 to 2.8.8 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`34257d3`](https://github.com/actions-rs-plus/core/commit/34257d3794ebf73b6758720037e1b753416fb1c1))
- *(deps-dev)* Bump dependency-cruiser from 12.11.1 to 12.11.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`99cc3e5`](https://github.com/actions-rs-plus/core/commit/99cc3e5e9a0039b16acda4123186bf9274bb1a76))
- *(deps-dev)* Bump @types/jest from 29.5.0 to 29.5.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`06a8690`](https://github.com/actions-rs-plus/core/commit/06a8690b4ad5f165aa9587c33895df0deb4b7a02))
- *(deps-dev)* Bump @types/node from 18.15.11 to 18.16.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`d6e61fe`](https://github.com/actions-rs-plus/core/commit/d6e61fe52a7dc55bc04394e365df0833aa39fbfb))
- *(deps-dev)* Bump @types/node from 18.16.1 to 18.16.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`34e2754`](https://github.com/actions-rs-plus/core/commit/34e2754d80fb5c4738c7883e36ca4e00eabb8d17))
- *(deps-dev)* Bump lint-staged from 13.2.1 to 13.2.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`7d078e8`](https://github.com/actions-rs-plus/core/commit/7d078e8a17305de59ef6f1d096623d4fc7a766d2))
- *(deps-dev)* Bump @types/node from 18.16.2 to 18.16.3 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`08d5e1f`](https://github.com/actions-rs-plus/core/commit/08d5e1f632c3bba6c4d35c0db8be4e9c7a6ef643))
- *(deps-dev)* Bump dependency-cruiser from 12.11.3 to 12.12.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`91f2150`](https://github.com/actions-rs-plus/core/commit/91f21507e0b2a0bb2d88034dda441238f7b17eb9))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.59.1 to 5.59.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`08972be`](https://github.com/actions-rs-plus/core/commit/08972bef374a3768caecec755c9f1e94b919d0bd))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`f35525b`](https://github.com/actions-rs-plus/core/commit/f35525bc5b0501e43c8f93e9b92ee57bbb2757d8))
- *(deps-dev)* Bump dependency-cruiser from 12.12.0 to 12.12.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`9a557f5`](https://github.com/actions-rs-plus/core/commit/9a557f574e0f8c4c8ee89faa4abcc220aea70331))
- *(deps-dev)* Bump eslint from 8.39.0 to 8.40.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`de1bc88`](https://github.com/actions-rs-plus/core/commit/de1bc88060ebad7001cc3024b7ff116c8928dc0d))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.59.2 to 5.59.5 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`522c069`](https://github.com/actions-rs-plus/core/commit/522c069e5ddf935b02b2b946d91e7e721c7d07f0))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`00e98d8`](https://github.com/actions-rs-plus/core/commit/00e98d857ec004bf171e1254679810aef9eb6061))
- *(deps-dev)* Bump @types/semver from 7.3.13 to 7.5.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`36807d5`](https://github.com/actions-rs-plus/core/commit/36807d53b736b631d80f895bd37dcc0439d26a75))
- *(deps-dev)* Bump semver from 7.5.0 to 7.5.1 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`5bb6c33`](https://github.com/actions-rs-plus/core/commit/5bb6c33d0014f109f7870b091d498904b63f328d))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`c3c7be2`](https://github.com/actions-rs-plus/core/commit/c3c7be26a426c96fac7b10d347defa10b4d94939))
- *(deps-dev)* Bump eslint from 8.40.0 to 8.41.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`128fd74`](https://github.com/actions-rs-plus/core/commit/128fd7445fcab5b231dc05ab4256f422a5a563c6))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.59.5 to 5.59.9 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`7197f92`](https://github.com/actions-rs-plus/core/commit/7197f926329dded73f88a01651859f5be706a95e))
- *(deps-dev)* Bump @types/jest from 29.5.1 to 29.5.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`d9f25eb`](https://github.com/actions-rs-plus/core/commit/d9f25eb910d7f2bb0996c3eeffd96f4f109e968a))
- *(deps-dev)* Bump eslint from 8.41.0 to 8.42.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`35c7e2f`](https://github.com/actions-rs-plus/core/commit/35c7e2ffb1d969cd4935585be18fc7e47a09dbdf))
- *(deps-dev)* Bump @typescript-eslint/eslint-plugin by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`b0b2723`](https://github.com/actions-rs-plus/core/commit/b0b2723d9cb72b41da131420c9713f5216862968))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.59.9 to 5.59.11 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`1380abd`](https://github.com/actions-rs-plus/core/commit/1380abde3ffb4e9b5d09928e0c3372a54d83e957))
- *(deps-dev)* Bump @octokit/rest from 19.0.7 to 19.0.11 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`1b45e37`](https://github.com/actions-rs-plus/core/commit/1b45e3752fd7b7f3d3d857bad56081af715d8176))
- *(deps-dev)* Bump semver from 7.5.1 to 7.5.2 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`45801d7`](https://github.com/actions-rs-plus/core/commit/45801d7d78287653c78cf4a28f552366bebba96d))
- *(deps-dev)* Bump eslint from 8.42.0 to 8.43.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`0f9e4f3`](https://github.com/actions-rs-plus/core/commit/0f9e4f35b66c0f9f8846eb0e95c494dc2868eb40))
- *(deps-dev)* Bump @typescript-eslint/parser from 5.59.11 to 5.60.0 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`5029158`](https://github.com/actions-rs-plus/core/commit/5029158e0775ff6e4db68b0862f9d93cb4d81493))
- *(deps-dev)* Bump @octokit/rest from 19.0.11 to 19.0.13 by [dependabot\[bot\]](https://github.com/dependabot[bot]) ([`dace8ca`](https://github.com/actions-rs-plus/core/commit/dace8ca0fe5a92e5b04b1e7ec95288cfa63be172))
- Autoconfigure node version by [Kristof Mattei](https://github.com/kristof-mattei) ([`eb4f8fa`](https://github.com/actions-rs-plus/core/commit/eb4f8fa651dba30a72b0f99461b0bde40680434f))
## [0.0.6] - 2019-10-17

### 💼 Other

- Eslint, prettier, etc. (#2) by [Darin Morrison](https://github.com/freebroccolo) ([`bb4b4d7`](https://github.com/actions-rs-plus/core/commit/bb4b4d7881bb8d805e45f1976c6f4e7ec39131c5))
<!-- generated by git-cliff -->
