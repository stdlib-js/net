# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-12-23)

<section class="bug-fixes">

### Bug Fixes

-   [`620d853`](https://github.com/stdlib-js/stdlib/commit/620d853cc6bb483a08a25a6278e0183e37002f89) - correct Node.js buffer support check in `net/disposable-http-server` [(#17773)](https://github.com/stdlib-js/stdlib/pull/17773)

</section>

<!-- /.bug-fixes -->

<section class="commits">

### Commits

<details>

-   [`620d853`](https://github.com/stdlib-js/stdlib/commit/620d853cc6bb483a08a25a6278e0183e37002f89) - **fix:** correct Node.js buffer support check in `net/disposable-http-server` [(#17773)](https://github.com/stdlib-js/stdlib/pull/17773) _(by Ekansh Bansal, Athan Reines)_
-   [`1d37742`](https://github.com/stdlib-js/stdlib/commit/1d377422ce4529834239ee78d6df959c7313956d) - **chore:** regenerate expired TLS test fixtures [(#14974)](https://github.com/stdlib-js/stdlib/pull/14974) _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 3 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Ekansh Bansal
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.4.1">

## 0.4.1 (2026-06-05)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.4.0">

## 0.4.0 (2026-06-05)

<section class="features">

### Features

-   [`20555d4`](https://github.com/stdlib-js/stdlib/commit/20555d4eac0eebdf458f1c10d23073b73d16a27f) - update `net` TypeScript declarations
-   [`6c3f6fe`](https://github.com/stdlib-js/stdlib/commit/6c3f6fe6f732b28c68637aa2c651c451c740a8e1) - add `http2SecureServer` to namespace
-   [`fd25355`](https://github.com/stdlib-js/stdlib/commit/fd253551235716d6732acc99ca9dfe6363bd577d) - add `net/http2-secure-server`

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`2996658`](https://github.com/stdlib-js/stdlib/commit/2996658b99f63d5f4505f76d6393f6f75c1aec13) - move server options into factory function

</section>

<!-- /.bug-fixes -->

<section class="commits">

### Commits

<details>

-   [`d689d2d`](https://github.com/stdlib-js/stdlib/commit/d689d2dcba1570eedbbe3b7689dcbe1921ba11eb) - **chore:** propagate `node/` -> `n/` eslint plugin prefix update across README directives [(#11826)](https://github.com/stdlib-js/stdlib/pull/11826) _(by Philipp Burckhardt)_
-   [`0dc62ae`](https://github.com/stdlib-js/stdlib/commit/0dc62ae39a4817ff888e9736c3ea599f6beff4e5) - **build:** replace `eslint-plugin-node` with `eslint-plugin-n` [(#10952)](https://github.com/stdlib-js/stdlib/pull/10952) _(by Philipp Burckhardt, Athan Reines)_
-   [`56a6ce8`](https://github.com/stdlib-js/stdlib/commit/56a6ce8ba25fe8e1710f04aad9d99696332b7616) - **refactor:** do not require static `byteLength` method _(by Philipp Burckhardt)_
-   [`5ef68f1`](https://github.com/stdlib-js/stdlib/commit/5ef68f1c13701e558f6ccebab1d19d2884c51dab) - **chore:** pass in argument _(by Philipp Burckhardt)_
-   [`fd724e3`](https://github.com/stdlib-js/stdlib/commit/fd724e3e655b938147a6d31efcaedab8f743a725) - **chore:** fix copyright years _(by Philipp Burckhardt)_
-   [`5f5bb2d`](https://github.com/stdlib-js/stdlib/commit/5f5bb2d4277a24000b57fb07bc28d821500cd7e8) - **docs:** update namespace table of contents [(#8425)](https://github.com/stdlib-js/stdlib/pull/8425) _(by stdlib-bot, Athan Reines)_
-   [`20555d4`](https://github.com/stdlib-js/stdlib/commit/20555d4eac0eebdf458f1c10d23073b73d16a27f) - **feat:** update `net` TypeScript declarations _(by Philipp Burckhardt)_
-   [`adde2e9`](https://github.com/stdlib-js/stdlib/commit/adde2e9438a56675d76940de2e29f510a80688b3) - **docs:** update related packages sections [(#8051)](https://github.com/stdlib-js/stdlib/pull/8051) _(by stdlib-bot)_
-   [`8b0b780`](https://github.com/stdlib-js/stdlib/commit/8b0b78084a2ff5d7a76ba3c5945b13d7f0906f4f) - **docs:** fix TypeScript declaration linting errors _(by Philipp Burckhardt)_
-   [`126b871`](https://github.com/stdlib-js/stdlib/commit/126b871b84181dae9726c3c0e28cd2c5873d2608) - **refactor:** update error message _(by Athan Reines)_
-   [`6d48b26`](https://github.com/stdlib-js/stdlib/commit/6d48b26e1cdb3c2f6cfb39dd188b8c48ea595e69) - **chore:** fix error message typo _(by Philipp Burckhardt)_
-   [`02911b0`](https://github.com/stdlib-js/stdlib/commit/02911b0457750185f9b83c04e8e964ee5440d91e) - **docs:** fix typo _(by Philipp Burckhardt)_
-   [`6bb94b5`](https://github.com/stdlib-js/stdlib/commit/6bb94b5e2b1b81704a18e8b8ba6ed2bcccce4c23) - **docs:** add note _(by Athan Reines)_
-   [`9f3732f`](https://github.com/stdlib-js/stdlib/commit/9f3732f2587d7e0f4ad16589ca5900b0cf20bbc0) - **docs:** fix examples _(by Athan Reines)_
-   [`1f08a8b`](https://github.com/stdlib-js/stdlib/commit/1f08a8b3c6f9c39c316380b1c059ddac187d004c) - **docs:** fix examples _(by Athan Reines)_
-   [`465d54a`](https://github.com/stdlib-js/stdlib/commit/465d54a5f86566d92668f524dadd08d6127f85d4) - **test:** fix option name _(by Athan Reines)_
-   [`4eb8f54`](https://github.com/stdlib-js/stdlib/commit/4eb8f54376072921b0c76058dd239341a205acbc) - **test:** fix option name _(by Athan Reines)_
-   [`6c3f6fe`](https://github.com/stdlib-js/stdlib/commit/6c3f6fe6f732b28c68637aa2c651c451c740a8e1) - **feat:** add `http2SecureServer` to namespace _(by Athan Reines)_
-   [`fd25355`](https://github.com/stdlib-js/stdlib/commit/fd253551235716d6732acc99ca9dfe6363bd577d) - **feat:** add `net/http2-secure-server` _(by Athan Reines)_
-   [`212b623`](https://github.com/stdlib-js/stdlib/commit/212b623d3f01f92a8bbf29b6e8f6e67fa879cb40) - **docs:** rename function alias _(by Athan Reines)_
-   [`1c9a2da`](https://github.com/stdlib-js/stdlib/commit/1c9a2dad4c7ff11aefab03110d9c0fa7ad94e969) - **docs:** update copy _(by Athan Reines)_
-   [`d02db19`](https://github.com/stdlib-js/stdlib/commit/d02db19483a002759417943f0a6c8521fdfe1a4c) - **docs:** update note _(by Athan Reines)_
-   [`7e695d4`](https://github.com/stdlib-js/stdlib/commit/7e695d4145153f2c44af922aad5e4f6e9a131b90) - **style:** remove space _(by Athan Reines)_
-   [`2996658`](https://github.com/stdlib-js/stdlib/commit/2996658b99f63d5f4505f76d6393f6f75c1aec13) - **fix:** move server options into factory function _(by Athan Reines)_
-   [`c6df9e8`](https://github.com/stdlib-js/stdlib/commit/c6df9e8b5a6349b8c877902ef44564f7c3196de6) - **refactor:** add support for built-in server options and rename functions _(by Athan Reines)_
-   [`07f7c05`](https://github.com/stdlib-js/stdlib/commit/07f7c0522c73e6ad9505e1d45035ae439344200d) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`f344466`](https://github.com/stdlib-js/stdlib/commit/f344466c6dcfb8f52d7f3148acaadd52772938da) - **test:** use .strictEqual() instead of .equal() and fix lint errors _(by Philipp Burckhardt)_
-   [`7748b7c`](https://github.com/stdlib-js/stdlib/commit/7748b7c758b477c52c94e5a69dcd2388377717ff) - **docs:** add comment _(by Athan Reines)_
-   [`74bef69`](https://github.com/stdlib-js/stdlib/commit/74bef694304a866f24b4b21a6c2e5f3c1e248859) - **refactor:** consolidate workaround logic in a function _(by Athan Reines)_
-   [`10d8600`](https://github.com/stdlib-js/stdlib/commit/10d86001daa3b4dbd6f3511f186186c95a8bcfea) - **refactor:** move functions to parent scope _(by Athan Reines)_
-   [`b0856a0`](https://github.com/stdlib-js/stdlib/commit/b0856a099819945edb10fe669e9e98d04e2886bf) - **refactor:** use `resolve` function directly _(by Athan Reines)_
-   [`154cd80`](https://github.com/stdlib-js/stdlib/commit/154cd80f3ab0ae8e8fad845fa73af8994b3cd2c3) - **docs:** fix type _(by Athan Reines)_
-   [`f64bebb`](https://github.com/stdlib-js/stdlib/commit/f64bebbdd05764a88dfcc5897b29edea40005f03) - **refactor:** move folder to `lib` folder _(by Athan Reines)_
-   [`77867ac`](https://github.com/stdlib-js/stdlib/commit/77867ac1767a186023f633dea30ddf860962aaed) - **docs:** remove trailing whitespace _(by Philipp Burckhardt)_
-   [`153c9c1`](https://github.com/stdlib-js/stdlib/commit/153c9c19e7e5bc138e18500cea598365d6df55d8) - **style:** fix indentation in JSON files _(by Philipp Burckhardt)_
-   [`0d966fa`](https://github.com/stdlib-js/stdlib/commit/0d966faefc68c61aee2e5504b25e8704f514cd21) - **test:** use different ports for each test to avoid already in use errors _(by Philipp Burckhardt)_
-   [`4a70790`](https://github.com/stdlib-js/stdlib/commit/4a707903dfef7c2b56216000165706497d19a251) - **style:** add missing spaces _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 2 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.3">

## 0.3.3 (2024-11-05)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.3.2">

## 0.3.2 (2024-11-05)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.3.1">

## 0.3.1 (2024-08-18)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.3.0">

## 0.3.0 (2024-08-17)

<section class="commits">

### Commits

<details>

-   [`659f752`](https://github.com/stdlib-js/stdlib/commit/659f752db18317bf5fc237fdbcad0d74b61e1ed9) - **style:** add missing spaces _(by Philipp Burckhardt)_
-   [`da169f0`](https://github.com/stdlib-js/stdlib/commit/da169f0459d0ec2a33941550864123c1f3e1e653) - **test:** ensure check passes on newer Node.js versions _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.1">

## 0.2.1 (2024-02-05)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.2.0">

## 0.2.0 (2024-02-05)

<section class="commits">

### Commits

<details>

-   [`c0ccd8a`](https://github.com/stdlib-js/stdlib/commit/c0ccd8a6108431a4923fde7fad85ec823690b953) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_
-   [`9502ed2`](https://github.com/stdlib-js/stdlib/commit/9502ed27e2853e312c556a48bdd7775095e66709) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.1">

## 0.1.1 (2023-11-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2023-11-08)

<section class="features">

### Features

-   [`898e8e4`](https://github.com/stdlib-js/stdlib/commit/898e8e45b2ff0b16c3b7a04786f4e2577422f5b6) - update minimum TypeScript version

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`ff35f38`](https://github.com/stdlib-js/stdlib/commit/ff35f3846e467adce5c8244342a04e2fd4a2ac84) - make CLI scripts executable [(#1111)](https://github.com/stdlib-js/stdlib/pull/1111)

</section>

<!-- /.bug-fixes -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`898e8e4`](https://github.com/stdlib-js/stdlib/commit/898e8e45b2ff0b16c3b7a04786f4e2577422f5b6): update minimum TypeScript version to 4.1

    -   To migrate, users should upgrade their TypeScript version to at least version 4.1.

</section>

<!-- /.breaking-changes -->

<section class="commits">

### Commits

<details>

-   [`d73bbf4`](https://github.com/stdlib-js/stdlib/commit/d73bbf43d222f935085f8ecf7526e5f57835f74e) - **build:** replace lint directives _(by Philipp Burckhardt)_
-   [`453dd85`](https://github.com/stdlib-js/stdlib/commit/453dd85b5dd186d2b4d458256fe84906e1503fe2) - **build:** remove tslint directives _(by Philipp Burckhardt)_
-   [`ff35f38`](https://github.com/stdlib-js/stdlib/commit/ff35f3846e467adce5c8244342a04e2fd4a2ac84) - **fix:** make CLI scripts executable [(#1111)](https://github.com/stdlib-js/stdlib/pull/1111) _(by stdlib-bot, Philipp Burckhardt)_
-   [`898e8e4`](https://github.com/stdlib-js/stdlib/commit/898e8e45b2ff0b16c3b7a04786f4e2577422f5b6) - **feat:** update minimum TypeScript version _(by Philipp Burckhardt)_
-   [`55866ea`](https://github.com/stdlib-js/stdlib/commit/55866ea8ef1282528b839fd9ce9c43c6a80056f8) - **test:** use strictEqual checks _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.0.13">

## 0.0.13 (2021-08-23)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.12">

## 0.0.12 (2021-07-12)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.11">

## 0.0.11 (2021-07-09)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.10">

## 0.0.10 (2021-07-07)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.9">

## 0.0.9 (2021-06-27)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.8">

## 0.0.8 (2021-06-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.7">

## 0.0.7 (2021-06-15)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.6">

## 0.0.6 (2021-06-14)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.5">

## 0.0.5 (2021-06-13)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.4">

## 0.0.4 (2021-06-12)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.3">

## 0.0.3 (2021-06-12)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.2">

## 0.0.2 (2021-06-10)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.1">

## 0.0.1 (2021-06-10)

No changes reported for this release.

</section>

<!-- /.release -->

