# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

# [17.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/v16.0.4...v17.0.0) (2026-12-04)

### Build System

- use new library builder from angular ([4956d6a](https://github.com/shiftcode/sc-ng-commons-public/commit/4956d6ac96fd3bf5c582511f80bb3f91a7df63b7))

### Features

- **local-storage:** provide LocalStorage in root without setup ([cf86e4c](https://github.com/shiftcode/sc-ng-commons-public/commit/cf86e4ccb6cd451e73dd4322fc9f3300bb4c4be7))

### BREAKING CHANGES

- - require angular@^22.3.0
- **local-storage:** `provideLocalStorage` and `LOCAL_STORAGE_OPTIONS` are no longer exported.
  Replace `provideLocalStorage({ prefix })` with `provideLocalStorageOptions({ prefix })`.
  Simply removing the call changes the prefix to `${APP_ID}.` (`ng.` by default).

## [16.0.4](https://github.com/shiftcode/sc-ng-commons-public/compare/v16.0.3...v16.0.4) (2026-11-27)

**Note:** Version bump only for package @shiftcode/ngx-core

## [16.0.3](https://github.com/shiftcode/sc-ng-commons-public/compare/v16.0.2...v16.0.3) (2026-11-27)

**Note:** Version bump only for package @shiftcode/ngx-core

## [16.0.2](https://github.com/shiftcode/sc-ng-commons-public/compare/v16.0.1...v16.0.2) (2026-11-24)

**Note:** Version bump only for package @shiftcode/ngx-core

## [16.0.1](https://github.com/shiftcode/sc-ng-commons-public/compare/v16.0.0...v16.0.1) (2026-11-04)

### Bug Fixes

- **json-ld:** use https://schema.org as default [@context](https://github.com/context) ([e5ce9a2](https://github.com/shiftcode/sc-ng-commons-public/commit/e5ce9a220b4dcda442714f5d0d57fed79b25c9ea)), closes [#93](https://github.com/shiftcode/sc-ng-commons-public/issues/93)

# [16.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/v15.3.1...v16.0.0) (2026-10-28)

### Features

- angular 22 ([5a5cd46](https://github.com/shiftcode/sc-ng-commons-public/commit/5a5cd467aa424dc63c0e09a839023f738f98402a))

### BREAKING CHANGES

- requires @angular/*@^22 and typescript@^6

## [15.3.1](https://github.com/shiftcode/sc-ng-commons-public/compare/v15.3.0...v15.3.1) (2026-08-10)

**Note:** Version bump only for package @shiftcode/ngx-core

# [15.3.0](https://github.com/shiftcode/sc-ng-commons-public/compare/v15.2.0...v15.3.0) (2026-07-09)

**Note:** Version bump only for package @shiftcode/ngx-core

# [15.2.0](https://github.com/shiftcode/sc-ng-commons-public/compare/v15.1.1...v15.2.0) (2026-04-30)

### Features

- add `InputsOf` utility type to extract component inputs ([aae401f](https://github.com/shiftcode/sc-ng-commons-public/commit/aae401f6b4f4cffb686f037829b14b9c7221a1b4))
- **logger:** enhance `withCustomLogTransport` to support `useExisting` option ([c661200](https://github.com/shiftcode/sc-ng-commons-public/commit/c661200017385859753afa9a9e815124b206997e))
- new utility `onInit` function to replace ngOnInit ([81dc82b](https://github.com/shiftcode/sc-ng-commons-public/commit/81dc82b757caf89cc55d2d9b4c4096eea03f9b9b))

## [15.1.1](https://github.com/shiftcode/sc-ng-commons-public/compare/v15.1.0...v15.1.1) (2026-04-13)

**Note:** Version bump only for package @shiftcode/ngx-core

# [15.1.0](https://github.com/shiftcode/sc-ng-commons-public/compare/v15.0.0...v15.1.0) (2026-03-30)

**Note:** Version bump only for package @shiftcode/ngx-core

# [15.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/v14.0.0...v15.0.0) (2026-03-18)

### Features

- **logger:** `withCustomLogTransport` feature function ([be26d31](https://github.com/shiftcode/sc-ng-commons-public/commit/be26d31f4226543e08010162ee7dbc545c2e1013))
- **logger:** expose `withErrorHandlerFn` to add global error handler ([0fa209f](https://github.com/shiftcode/sc-ng-commons-public/commit/0fa209fccef384c6b7d82badd1d77a6239fa5ea5))
- use latest [@shiftcode](https://github.com/shiftcode) dependencies ([7f70af9](https://github.com/shiftcode/sc-ng-commons-public/commit/7f70af968f4880cb3a0112f90c5b78ba3c927a9e))
- use node.js v24 ([a5bac7c](https://github.com/shiftcode/sc-ng-commons-public/commit/a5bac7c36b5866f12670a40faa30298edd69f531))

### BREAKING CHANGES

- - requires @shiftcode/logger@^5.0.0

* requires @shiftcode/utilities@^5.0.0

- Requires Node >=24

# [14.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/v13.0.0...v14.0.0) (2026-02-04)

### Code Refactoring

- **logger:** removal of old cloudwatch logger construct ([c071a6e](https://github.com/shiftcode/sc-ng-commons-public/commit/c071a6e30c92fe31d099b2a1ce78e76b077a6c7b))

### Features

- **cloud-watch-logger:** use keepalive option when writing logs ([d765e87](https://github.com/shiftcode/sc-ng-commons-public/commit/d765e87ffc370deb96706226ee7f22443a14c149))
- **logger:** added ConsoleJsonLogTransportService ([5170141](https://github.com/shiftcode/sc-ng-commons-public/commit/51701415e10d23b8d73a10254cd1f86a4ac7f274))
- **logger:** added V2 of CloudWatchLog\* to be used with new CloudWatchApi construct ([95c1eed](https://github.com/shiftcode/sc-ng-commons-public/commit/95c1eed5808dac6d01a560ff184b249bac914c75))

### BREAKING CHANGES

- **logger:** - use the new CloudWatchLogV2\* classes and functions. requires the new cdk construct CloudWatchApi from @shiftcode/cdk-utils
- **logger:** - requires `@shiftcode/logger@^4.0.0`

* ConsoleLogTransport renamed to BrowserConsoleLogTransportService and using its own config `BROWSER_CONSOLE_LOG_TRANSPORT_CONFIG`
* NodeConsoleLogTransport renamed to NodeConsoleLogTransportService and using its own config `NODE_CONSOLE_LOG_TRANSPORT_CONFIG`

# 13.0.0 (2025-12-09)

### Bug Fixes

- **angular:** use and require version with fixed xss gap ([6c23165](https://github.com/shiftcode/sc-ng-commons-public/commit/6c23165a80009faf50076d8e8320f89ff97df372))
- **cloud-watch-service:** adjust handleRetry logic to retry API ([6aaacd0](https://github.com/shiftcode/sc-ng-commons-public/commit/6aaacd0731ee8e4defded262c361ed21a3fa6a48))
- **cloud-watch-service:** ensure all log events wait for logStream ([dec6eda](https://github.com/shiftcode/sc-ng-commons-public/commit/dec6edadb278e020ebf4856e7b9a83c100087f4e))
- **cloud-watch-service:** improve retry logic for log event sending to avoid race conditions ([57d6058](https://github.com/shiftcode/sc-ng-commons-public/commit/57d6058d6008e1db863a08e9feaca3d8f26fe377))
- **cloud-watch-service:** remove redundant wait call ([235fe64](https://github.com/shiftcode/sc-ng-commons-public/commit/235fe6411c9b525daef398275b68c9aceb913a71))
- **cloud-watch-service:** use retry instead of deprecated retryWhen ([b0a0eed](https://github.com/shiftcode/sc-ng-commons-public/commit/b0a0eedaea5ed6aa2d1eed7394d588945da71c0c))
- **core:** also allow undefined for log request info values ([5f6e51d](https://github.com/shiftcode/sc-ng-commons-public/commit/5f6e51dbabeefbe3438d047a05b2223962cad293))
- **core:** remove self reference in import ([bc7a1af](https://github.com/shiftcode/sc-ng-commons-public/commit/bc7a1af281dd3438d6cdeb56cde58dabcd3ce6d8))
- **determine-origin:** ensure no trailing slash in origin ([f8f3171](https://github.com/shiftcode/sc-ng-commons-public/commit/f8f31715a5425a4fc7302c4dfef58e1ea7ef0bcb))
- **libs:** solve review comments ([1216b96](https://github.com/shiftcode/sc-ng-commons-public/commit/1216b9698f8d9e147accd35853613ac9483b7ccb))
- **local-storage:** handle when LS is not available ([fb22eee](https://github.com/shiftcode/sc-ng-commons-public/commit/fb22eee39bc4681a921291676c4e226238b1e67d))
- **logger-helper:** generate valid hex colors ([9b48ba2](https://github.com/shiftcode/sc-ng-commons-public/commit/9b48ba277bc929e63a246cdaafb6386e7b926ebb))
- **logger:** ensure `requestInfo` is optional in log data and improve injection syntax ([91f9bb9](https://github.com/shiftcode/sc-ng-commons-public/commit/91f9bb9abffbb4f69b39d586cf02955e820b8cfc))
- **logger:** make the `LogRequestInfo` feature working again ([0e3d49d](https://github.com/shiftcode/sc-ng-commons-public/commit/0e3d49d6df80a866cc67c7c3973b75182c93d65f))
- remove our ng-dev-mode type, since this is no part of @angular/core ([ba7a44f](https://github.com/shiftcode/sc-ng-commons-public/commit/ba7a44f2ed02efcf2eb203a21d9b2a4ce3d737ca))
- remove unnecessary eslint rules ([5423000](https://github.com/shiftcode/sc-ng-commons-public/commit/542300063c58fd917a96765304e7e480bcb2f92e))
- revert version of --fix flag command and prettier scripts ([26d0f73](https://github.com/shiftcode/sc-ng-commons-public/commit/26d0f73a07905d6bc1bc29e40b3c0715c6f51d27))
- **script-loader-error:** remove property defined in super class ([1ea97f8](https://github.com/shiftcode/sc-ng-commons-public/commit/1ea97f8462dd5c0784af493d5646480d3f841f1b))
- update sc deps and lint scripts ([64c7e18](https://github.com/shiftcode/sc-ng-commons-public/commit/64c7e18e7bfd8c51489a9670ee6cbf5a059c3af8))
- update version range for rxjs ([b6a8f74](https://github.com/shiftcode/sc-ng-commons-public/commit/b6a8f748168eaeb8079e67e18641fe242692b8cb))

### Build System

- **core:** update version ([523eab9](https://github.com/shiftcode/sc-ng-commons-public/commit/523eab9cda067c911b0f30eaaa087259ba243885))
- **deps:** update @shiftcode/logger to version 1.1.0 ([558223d](https://github.com/shiftcode/sc-ng-commons-public/commit/558223de7a250531ce8d1c2cd0f0003f7ad1ee8d))

### Code Refactoring

- **logger:** do not expose internals ([8601529](https://github.com/shiftcode/sc-ng-commons-public/commit/86015291dee8f0eb528845c96c1bca28894bef79))
- **modules:** remove deprecated ng modules ([9449828](https://github.com/shiftcode/sc-ng-commons-public/commit/9449828b9bc639e9292979024e1416098a15c80b))
- **node-console-log-transport:** use colorizeForConsole from @shiftcode/utilities ([e7119f1](https://github.com/shiftcode/sc-ng-commons-public/commit/e7119f1c4777e128016716aaee9140dcf41d92aa))
- **origin:** remove no longer needed origin providers (`provideOrigin` function) ([c4145cd](https://github.com/shiftcode/sc-ng-commons-public/commit/c4145cd4560d2bdd600559cd66f7e817c78de893))

### Features

- **angular:** update to angular 14.0.0 ([bf3346f](https://github.com/shiftcode/sc-ng-commons-public/commit/bf3346fe8a2004666cc297dff0ab4d56e32a6418))
- **angular:** update to angular@15 ([c848401](https://github.com/shiftcode/sc-ng-commons-public/commit/c848401fc4776d87dbbfa3892062f7efefcf742a))
- **angular:** updating to angular 21 ([0ac6e00](https://github.com/shiftcode/sc-ng-commons-public/commit/0ac6e0075e79fe4078e387668d561cd4dc51727d))
- **angular:** updating to angular 21 ([7108822](https://github.com/shiftcode/sc-ng-commons-public/commit/710882206cae284ce1a4603b3a0031675b8fc7f1))
- **angular:** upgrading dependencies ([a5b375d](https://github.com/shiftcode/sc-ng-commons-public/commit/a5b375daa2b70ca01802acb5c7ae9d9594a2965b))
- **angular:** use angular 16 ([6d34a53](https://github.com/shiftcode/sc-ng-commons-public/commit/6d34a534d7ce2a88f2ecfee6429b226ce493d20b))
- **angular:** use angular 18 ([4610203](https://github.com/shiftcode/sc-ng-commons-public/commit/46102035f219c1c54cd5799879216cfd3e15f32e))
- **angular:** use angular 19 ([2907ec9](https://github.com/shiftcode/sc-ng-commons-public/commit/2907ec944420ce01e38b11a9e2fb6b03a8543a7f))
- **angular:** using toThrow error instead of deprecated toThrowError ([0105a03](https://github.com/shiftcode/sc-ng-commons-public/commit/0105a03a53021b0b7f1d6b93093ab66f1dc6458f))
- **aws:** update cloud watch service to write logs to APIGateway ([8db28be](https://github.com/shiftcode/sc-ng-commons-public/commit/8db28be48d469ef65d4132442bbdfed510b8fa6b))
- **client-id.service:** expose information whether clientId was created in current session ([ad94501](https://github.com/shiftcode/sc-ng-commons-public/commit/ad94501785996f96685b74cf6a85a04a220e1fc9))
- **core:** replace abstract class LogRequestInfoProvider with provider function for better DX ([7ce3626](https://github.com/shiftcode/sc-ng-commons-public/commit/7ce362631b1b6358cc7e774def042a2ebefbeb6a))
- **core:** update angular to version 17 ([1352165](https://github.com/shiftcode/sc-ng-commons-public/commit/1352165888d7488080b6c5297f3c33fdee5af819))
- **core:** update to angular 20 ([31fadb7](https://github.com/shiftcode/sc-ng-commons-public/commit/31fadb7cf557d7cce0df5e399b81df76129ffb65))
- **ensure-origin.interceptor:** introduce interceptor to prepend the origin on requests ([453b6e1](https://github.com/shiftcode/sc-ng-commons-public/commit/453b6e13be325447f8d6bb46afa9f2c4deb616a4))
- extend eslintrc files ([5bec34b](https://github.com/shiftcode/sc-ng-commons-public/commit/5bec34bbb18006127f13a763dc24a367f7fd6aad))
- **is-input-element:** new helper function ([faebe03](https://github.com/shiftcode/sc-ng-commons-public/commit/faebe03eafccd9cfbc144c8d731c5050d5a4611a))
- **lint:** update eslint configs to only include necessary rules ([21af752](https://github.com/shiftcode/sc-ng-commons-public/commit/21af752ef3e939260bdcd3dbb91fe28098fd81bf))
- **local-storage:** add provide function ([9c5cc2b](https://github.com/shiftcode/sc-ng-commons-public/commit/9c5cc2b21f3cd930d6bf14dab349ea2c8678f2e7))
- **local-storage:** flag indicating whether the real LocalStorage is used ([72cfb45](https://github.com/shiftcode/sc-ng-commons-public/commit/72cfb45504fd2212574d7833ec248380a13d8e0c))
- **log-transport:** new function to provide the log transport with its config to the environment ([5abdfe6](https://github.com/shiftcode/sc-ng-commons-public/commit/5abdfe6fdf7d7383316c31d59bf135680dc07567))
- **logger:** implement base logger from @shiftcode/logger ([8561742](https://github.com/shiftcode/sc-ng-commons-public/commit/8561742b0053c5c41a324c8d479d5ea3ebcc0c34))
- **logger:** support Feature pattern to provide LogTransports ([9e97248](https://github.com/shiftcode/sc-ng-commons-public/commit/9e972485fed0fabfee6f537357a38b215c5732db))
- **origin:** new environment provider function for the ORIGIN token ([b957ebe](https://github.com/shiftcode/sc-ng-commons-public/commit/b957ebe602924556a60cbcc8f903085a61dc3701))
- **provide-origin-from-env:** introduce origin provider function for ssr ([03d10c2](https://github.com/shiftcode/sc-ng-commons-public/commit/03d10c2004b48c532f6183a517e9a67054a5a35b))
- remove tslint, add .eslintrc.cjs files ([8bebbd9](https://github.com/shiftcode/sc-ng-commons-public/commit/8bebbd9aa3cd17d8a6e3d7ed8f81bce9147eb87a))
- replace tslint to eslint ([ad6c76c](https://github.com/shiftcode/sc-ng-commons-public/commit/ad6c76cc40b89ab3fd3833dc0e8679a1a2165503))
- **resolve-fn-to-can-activate-fn:** new utility to transform a ResolveFn to a CanActivateFn ([40cd715](https://github.com/shiftcode/sc-ng-commons-public/commit/40cd7153dbaecc8faf68d973980fb6c80c89a9bf))
- **root:** tslint -> eslint and yarn -> npm migrations ([e6c4786](https://github.com/shiftcode/sc-ng-commons-public/commit/e6c47865872529e169848b6f4ea5e421a76a24fb))
- run @angular/core:inject migration ([dafceb0](https://github.com/shiftcode/sc-ng-commons-public/commit/dafceb0c74a8559c7cd3c3e3d267c0b57393e383))
- **rxjs:** add observable factory `onDestroy` which uses the new `DestroyRef` ([f8410de](https://github.com/shiftcode/sc-ng-commons-public/commit/f8410de470088619103791b902a39d1ba3c58270))
- **script-loader-service:** degrade the log level for script loading issues ([9438afa](https://github.com/shiftcode/sc-ng-commons-public/commit/9438afa1cc4ce2a60d165a1c5536511941f8108e))
- **to-promise:** static util function to ensure returned value is a promise ([5e89db0](https://github.com/shiftcode/sc-ng-commons-public/commit/5e89db0541c70f383c9ed4f3ccecd063abc2a3f7))
- update @shiftcode/logger to version ^3.0.0 and @shiftcode/utilities to version ^4.0.0 ([727a2cb](https://github.com/shiftcode/sc-ng-commons-public/commit/727a2cb68d00a0993dfb8a9c755d6c8283aab44f))
- update to angular 20 ([0ff5267](https://github.com/shiftcode/sc-ng-commons-public/commit/0ff5267a5e666153a4714bd80978a0a944f486a0))

### BREAKING CHANGES

- **logger:** - the LOG_REQUEST_INFO token does no longer exist

* `provideLogRequestInfo` no longer exists. use `withRequestInfoFn` instead

- **logger:** - the LoggerFeature type and LoggerFeatureKind enum are no longer exported
- **core:** Requires Angular ^20
- Requires Angular ^20
- **core:** The abstract class LogRequestInfoProvider is no longer available please provide the value using
- **core:** logGroupName was removed from CloudWatchLogTransportConfig
- requires @shiftcode/logger ^3.0.0,
  requires @shiftcode/utilities ^4.0.0
- **deps:** Implementing @shiftcode/logger leads to the consumer having to change the imports
- **angular:** requires angular@19
- **angular:** requires angular@18
- **origin:** for ssr use `@angular/ssr` and refactor accordingly
- **core:** requires angular 17.1.1 as a peer dependency
- **modules:** All ng-module classes have been removed. Import standalone Components/Directives directly.
- **angular:** requires angular@16
- **local-storage:** It's necessary to call `provideLocalStorage` or to provide an implementation for LocalStorage on your own
- **origin:** determinateOrigin renamed to determineOrigin
- **angular:** now requires angular@15
- **node-console-log-transport:** now requires @shiftcode/utilities@^1.2.0

peer dependency 'ansi-styles' is no longer required

- **angular:** now requires @angular/core@^14.0.0

# [12.1.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@12.0.0...@shiftcode/ngx-core@12.1.0) (2025-10-02)

### Features

- **ensure-origin.interceptor:** introduce interceptor to prepend the origin on requests ([453b6e1](https://github.com/shiftcode/sc-ng-commons-public/commit/453b6e13be325447f8d6bb46afa9f2c4deb616a4))
- **provide-origin-from-env:** introduce origin provider function for ssr ([03d10c2](https://github.com/shiftcode/sc-ng-commons-public/commit/03d10c2004b48c532f6183a517e9a67054a5a35b))

# [12.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@11.1.0...@shiftcode/ngx-core@12.0.0) (2025-09-09)

### Bug Fixes

- **logger:** ensure `requestInfo` is optional in log data and improve injection syntax ([91f9bb9](https://github.com/shiftcode/sc-ng-commons-public/commit/91f9bb9abffbb4f69b39d586cf02955e820b8cfc))
- **logger:** make the `LogRequestInfo` feature working again ([0e3d49d](https://github.com/shiftcode/sc-ng-commons-public/commit/0e3d49d6df80a866cc67c7c3973b75182c93d65f))

### Code Refactoring

- **logger:** do not expose internals ([8601529](https://github.com/shiftcode/sc-ng-commons-public/commit/86015291dee8f0eb528845c96c1bca28894bef79))

### BREAKING CHANGES

- **logger:** - the LOG_REQUEST_INFO token does no longer exist

* `provideLogRequestInfo` no longer exists. use `withRequestInfoFn` instead

- **logger:** - the LoggerFeature type and LoggerFeatureKind enum are no longer exported

# [11.1.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@11.0.0...@shiftcode/ngx-core@11.1.0) (2025-08-21)

### Features

- **script-loader-service:** degrade the log level for script loading issues ([9438afa](https://github.com/shiftcode/sc-ng-commons-public/commit/9438afa1cc4ce2a60d165a1c5536511941f8108e))

# [11.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@10.0.0...@shiftcode/ngx-core@11.0.0) (2025-06-30)

### Bug Fixes

- remove our ng-dev-mode type, since this is no part of @angular/core ([ba7a44f](https://github.com/shiftcode/sc-ng-commons-public/commit/ba7a44f2ed02efcf2eb203a21d9b2a4ce3d737ca))

### Features

- **core:** update to angular 20 ([31fadb7](https://github.com/shiftcode/sc-ng-commons-public/commit/31fadb7cf557d7cce0df5e399b81df76129ffb65))
- run @angular/core:inject migration ([dafceb0](https://github.com/shiftcode/sc-ng-commons-public/commit/dafceb0c74a8559c7cd3c3e3d267c0b57393e383))
- update to angular 20 ([0ff5267](https://github.com/shiftcode/sc-ng-commons-public/commit/0ff5267a5e666153a4714bd80978a0a944f486a0))

### BREAKING CHANGES

- **core:** Requires Angular ^20
- Requires Angular ^20

# [10.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@9.0.0...@shiftcode/ngx-core@10.0.0) (2025-06-30)

### Bug Fixes

- **core:** also allow undefined for log request info values ([5f6e51d](https://github.com/shiftcode/sc-ng-commons-public/commit/5f6e51dbabeefbe3438d047a05b2223962cad293))
- **core:** remove self reference in import ([bc7a1af](https://github.com/shiftcode/sc-ng-commons-public/commit/bc7a1af281dd3438d6cdeb56cde58dabcd3ce6d8))

### Features

- **core:** replace abstract class LogRequestInfoProvider with provider function for better DX ([7ce3626](https://github.com/shiftcode/sc-ng-commons-public/commit/7ce362631b1b6358cc7e774def042a2ebefbeb6a))

### BREAKING CHANGES

- **core:** The abstract class LogRequestInfoProvider is no longer available please provide the value using

# [9.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@8.0.0...@shiftcode/ngx-core@9.0.0) (2025-05-22)

### Build System

- **core:** update version ([523eab9](https://github.com/shiftcode/sc-ng-commons-public/commit/523eab9cda067c911b0f30eaaa087259ba243885))

### BREAKING CHANGES

- **core:** logGroupName was removed from CloudWatchLogTransportConfig

# [8.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@7.0.0...@shiftcode/ngx-core@8.0.0) (2025-05-21)

### Bug Fixes

- **cloud-watch-service:** adjust handleRetry logic to retry API ([6aaacd0](https://github.com/shiftcode/sc-ng-commons-public/commit/6aaacd0731ee8e4defded262c361ed21a3fa6a48))
- **cloud-watch-service:** ensure all log events wait for logStream ([dec6eda](https://github.com/shiftcode/sc-ng-commons-public/commit/dec6edadb278e020ebf4856e7b9a83c100087f4e))
- **cloud-watch-service:** improve retry logic for log event sending to avoid race conditions ([57d6058](https://github.com/shiftcode/sc-ng-commons-public/commit/57d6058d6008e1db863a08e9feaca3d8f26fe377))
- **cloud-watch-service:** remove redundant wait call ([235fe64](https://github.com/shiftcode/sc-ng-commons-public/commit/235fe6411c9b525daef398275b68c9aceb913a71))
- **cloud-watch-service:** use retry instead of deprecated retryWhen ([b0a0eed](https://github.com/shiftcode/sc-ng-commons-public/commit/b0a0eedaea5ed6aa2d1eed7394d588945da71c0c))

### Build System

- **deps:** update @shiftcode/logger to version 1.1.0 ([558223d](https://github.com/shiftcode/sc-ng-commons-public/commit/558223de7a250531ce8d1c2cd0f0003f7ad1ee8d))

### Features

- **aws:** update cloud watch service to write logs to APIGateway ([8db28be](https://github.com/shiftcode/sc-ng-commons-public/commit/8db28be48d469ef65d4132442bbdfed510b8fa6b))
- **logger:** implement base logger from @shiftcode/logger ([8561742](https://github.com/shiftcode/sc-ng-commons-public/commit/8561742b0053c5c41a324c8d479d5ea3ebcc0c34))
- update @shiftcode/logger to version ^3.0.0 and @shiftcode/utilities to version ^4.0.0 ([727a2cb](https://github.com/shiftcode/sc-ng-commons-public/commit/727a2cb68d00a0993dfb8a9c755d6c8283aab44f))

### BREAKING CHANGES

- requires @shiftcode/logger ^3.0.0,
  requires @shiftcode/utilities ^4.0.0
- **deps:** Implementing @shiftcode/logger leads to the consumer having to change the imports

# [7.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@6.0.0...@shiftcode/ngx-core@7.0.0) (2025-01-20)

### Bug Fixes

- **libs:** solve review comments ([1216b96](https://github.com/shiftcode/sc-ng-commons-public/commit/1216b9698f8d9e147accd35853613ac9483b7ccb))
- remove unnecessary eslint rules ([5423000](https://github.com/shiftcode/sc-ng-commons-public/commit/542300063c58fd917a96765304e7e480bcb2f92e))
- revert version of --fix flag command and prettier scripts ([26d0f73](https://github.com/shiftcode/sc-ng-commons-public/commit/26d0f73a07905d6bc1bc29e40b3c0715c6f51d27))
- update sc deps and lint scripts ([64c7e18](https://github.com/shiftcode/sc-ng-commons-public/commit/64c7e18e7bfd8c51489a9670ee6cbf5a059c3af8))

### Features

- **angular:** use angular 19 ([2907ec9](https://github.com/shiftcode/sc-ng-commons-public/commit/2907ec944420ce01e38b11a9e2fb6b03a8543a7f))
- extend eslintrc files ([5bec34b](https://github.com/shiftcode/sc-ng-commons-public/commit/5bec34bbb18006127f13a763dc24a367f7fd6aad))
- **lint:** update eslint configs to only include necessary rules ([21af752](https://github.com/shiftcode/sc-ng-commons-public/commit/21af752ef3e939260bdcd3dbb91fe28098fd81bf))
- remove tslint, add .eslintrc.cjs files ([8bebbd9](https://github.com/shiftcode/sc-ng-commons-public/commit/8bebbd9aa3cd17d8a6e3d7ed8f81bce9147eb87a))
- replace tslint to eslint ([ad6c76c](https://github.com/shiftcode/sc-ng-commons-public/commit/ad6c76cc40b89ab3fd3833dc0e8679a1a2165503))
- **root:** tslint -> eslint and yarn -> npm migrations ([e6c4786](https://github.com/shiftcode/sc-ng-commons-public/commit/e6c47865872529e169848b6f4ea5e421a76a24fb))

### BREAKING CHANGES

- **angular:** requires angular@19

# [6.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@5.0.1...@shiftcode/ngx-core@6.0.0) (2024-07-13)

### Features

- **angular:** use angular 18 ([4610203](https://github.com/shiftcode/sc-ng-commons-public/commit/46102035f219c1c54cd5799879216cfd3e15f32e))

### BREAKING CHANGES

- **angular:** requires angular@18

## [5.0.1](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@5.0.0...@shiftcode/ngx-core@5.0.1) (2024-02-15)

### Bug Fixes

- update version range for rxjs ([b6a8f74](https://github.com/shiftcode/sc-ng-commons-public/commit/b6a8f748168eaeb8079e67e18641fe242692b8cb))

# [5.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@4.0.0...@shiftcode/ngx-core@5.0.0) (2024-02-13)

### Code Refactoring

- **origin:** remove no longer needed origin providers (`provideOrigin` function) ([c4145cd](https://github.com/shiftcode/sc-ng-commons-public/commit/c4145cd4560d2bdd600559cd66f7e817c78de893))

### Features

- **core:** update angular to version 17 ([1352165](https://github.com/shiftcode/sc-ng-commons-public/commit/1352165888d7488080b6c5297f3c33fdee5af819))
- **resolve-fn-to-can-activate-fn:** new utility to transform a ResolveFn to a CanActivateFn ([40cd715](https://github.com/shiftcode/sc-ng-commons-public/commit/40cd7153dbaecc8faf68d973980fb6c80c89a9bf))
- **to-promise:** static util function to ensure returned value is a promise ([5e89db0](https://github.com/shiftcode/sc-ng-commons-public/commit/5e89db0541c70f383c9ed4f3ccecd063abc2a3f7))

### BREAKING CHANGES

- **origin:** for ssr use `@angular/ssr` and refactor accordingly
- **core:** requires angular 17.1.1 as a peer dependency

# [4.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@3.0.0...@shiftcode/ngx-core@4.0.0) (2023-10-19)

### Bug Fixes

- **determine-origin:** ensure no trailing slash in origin ([f8f3171](https://github.com/shiftcode/sc-ng-commons-public/commit/f8f31715a5425a4fc7302c4dfef58e1ea7ef0bcb))

### Code Refactoring

- **modules:** remove deprecated ng modules ([9449828](https://github.com/shiftcode/sc-ng-commons-public/commit/9449828b9bc639e9292979024e1416098a15c80b))

### Features

- **angular:** use angular 16 ([6d34a53](https://github.com/shiftcode/sc-ng-commons-public/commit/6d34a534d7ce2a88f2ecfee6429b226ce493d20b))
- **rxjs:** add observable factory `onDestroy` which uses the new `DestroyRef` ([f8410de](https://github.com/shiftcode/sc-ng-commons-public/commit/f8410de470088619103791b902a39d1ba3c58270))

### BREAKING CHANGES

- **modules:** All ng-module classes have been removed. Import standalone Components/Directives directly.
- **angular:** requires angular@16

# [3.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@2.0.0...@shiftcode/ngx-core@3.0.0) (2023-05-02)

### Bug Fixes

- **local-storage:** handle when LS is not available ([fb22eee](https://github.com/shiftcode/sc-ng-commons-public/commit/fb22eee39bc4681a921291676c4e226238b1e67d))
- **script-loader-error:** remove property defined in super class ([1ea97f8](https://github.com/shiftcode/sc-ng-commons-public/commit/1ea97f8462dd5c0784af493d5646480d3f841f1b))

### Features

- **angular:** update to angular@15 ([c848401](https://github.com/shiftcode/sc-ng-commons-public/commit/c848401fc4776d87dbbfa3892062f7efefcf742a))
- **client-id.service:** expose information whether clientId was created in current session ([ad94501](https://github.com/shiftcode/sc-ng-commons-public/commit/ad94501785996f96685b74cf6a85a04a220e1fc9))
- **local-storage:** add provide function ([9c5cc2b](https://github.com/shiftcode/sc-ng-commons-public/commit/9c5cc2b21f3cd930d6bf14dab349ea2c8678f2e7))
- **local-storage:** flag indicating whether the real LocalStorage is used ([72cfb45](https://github.com/shiftcode/sc-ng-commons-public/commit/72cfb45504fd2212574d7833ec248380a13d8e0c))
- **log-transport:** new function to provide the log transport with its config to the environment ([5abdfe6](https://github.com/shiftcode/sc-ng-commons-public/commit/5abdfe6fdf7d7383316c31d59bf135680dc07567))
- **logger:** support Feature pattern to provide LogTransports ([9e97248](https://github.com/shiftcode/sc-ng-commons-public/commit/9e972485fed0fabfee6f537357a38b215c5732db))
- **origin:** new environment provider function for the ORIGIN token ([b957ebe](https://github.com/shiftcode/sc-ng-commons-public/commit/b957ebe602924556a60cbcc8f903085a61dc3701))

### BREAKING CHANGES

- **local-storage:** It's necessary to call `provideLocalStorage` or to provide an implementation for LocalStorage on your own
- **origin:** determinateOrigin renamed to determineOrigin
- **angular:** now requires angular@15

# [2.0.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@1.1.0...@shiftcode/ngx-core@2.0.0) (2022-10-17)

### Bug Fixes

- **logger-helper:** generate valid hex colors ([9b48ba2](https://github.com/shiftcode/sc-ng-commons-public/commit/9b48ba277bc929e63a246cdaafb6386e7b926ebb))

### Code Refactoring

- **node-console-log-transport:** use colorizeForConsole from @shiftcode/utilities ([e7119f1](https://github.com/shiftcode/sc-ng-commons-public/commit/e7119f1c4777e128016716aaee9140dcf41d92aa))

### Features

- **angular:** update to angular 14.0.0 ([bf3346f](https://github.com/shiftcode/sc-ng-commons-public/commit/bf3346fe8a2004666cc297dff0ab4d56e32a6418))

### BREAKING CHANGES

- **node-console-log-transport:** now requires @shiftcode/utilities@^1.2.0

peer dependency 'ansi-styles' is no longer required

- **angular:** now requires @angular/core@^14.0.0

# [1.1.0](https://github.com/shiftcode/sc-ng-commons-public/compare/@shiftcode/ngx-core@1.0.0...@shiftcode/ngx-core@1.1.0) (2022-06-14)

### Features

- **is-input-element:** new helper function ([faebe03](https://github.com/shiftcode/sc-ng-commons-public/commit/faebe03eafccd9cfbc144c8d731c5050d5a4611a))

# 1.0.0 (2022-01-22)

**Note:** Version bump only for package @shiftcode/ngx-core
