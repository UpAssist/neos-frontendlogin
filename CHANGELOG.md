# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [8.5.8](https://github.com/UpAssist/neos-frontendlogin/compare/8.5.7...8.5.8) (2026-12-21)


### Bug Fixes

* `frontenduser:create` gives the account the role passed with `--role`; it was ignored and every user got `UpAssist.Neos.FrontendLogin:User`. A role that does not exist is refused, closes [#1](https://github.com/UpAssist/neos-frontendlogin/issues/1)

### [8.5.7](https://github.com/UpAssist/neos-frontendlogin/compare/8.5.6...8.5.7) (2026-11-23)


### Bug Fixes

* deleting a user who has an open password reset token no longer fails on the foreign key; the token is deleted with the account. **Run `./flow doctrine:migrate`** after updating (migration `Version20261123140000`)

### [8.5.6](https://github.com/UpAssist/neos-frontendlogin/compare/8.5.5...8.5.6) (2026-11-23)


### Bug Fixes

* opening a password reset link with an unknown or already used token shows the invalid-link message instead of a 500

### [8.5.5](https://github.com/UpAssist/neos-frontendlogin/compare/8.5.4...8.5.5) (2026-11-23)


### Bug Fixes

* plugins rendered on the 404 page (e.g. a login form in the layout) can build their form targets and links again. On Neos 8.4 this used to loop the request forever, because the absorbed routing exception re-rendered the form while its backtrace was logged (neos/flow-development-collection#3487)

### [8.5.4](https://github.com/UpAssist/neos-frontendlogin/compare/8.5.3...8.5.4) (2026-11-19)


### Bug Fixes

* only build the mail message when a template is configured, so registering users works without neos/swiftmailer installed

### Chores

* constraints set to what is tested: `neos/neos ^8.3` (was `*`), `php ^8.1`, `neos/fusion-form ^2.0 || ^3.0`; Neos 9 is not supported
* `neos/swiftmailer` added as suggestion (needed for password reset mails)
* README: compatibility table

### [8.5.3](https://github.com/UpAssist/neos-frontendlogin/compare/8.5.2...8.5.3) (2025-07-14)

### [8.5.2](https://github.com/UpAssist/neos-frontendlogin/compare/8.5.1...8.5.2) (2025-06-11)


### Bug Fixes

* labels are not showing in the interface ([8fb0813](https://github.com/UpAssist/neos-frontendlogin/commit/8fb08136cda19bed011232bc472dbbcdfa363c94))

### [8.5.1](https://github.com/UpAssist/neos-frontendlogin/compare/8.5.0...8.5.1) (2025-04-22)


### Bug Fixes

* possible error in removing token ([7dd0068](https://github.com/UpAssist/neos-frontendlogin/commit/7dd00680c8654b18b1640a360c15a456230374ce))

## [8.5.0](https://github.com/UpAssist/neos-frontendlogin/compare/8.4.0...8.5.0) (2025-04-02)


### Features

* command to clean up old tokens ([e3c812c](https://github.com/UpAssist/neos-frontendlogin/commit/e3c812cd3444ef1806aeb3f4029f83652b4724cd))

## [8.4.0](https://github.com/UpAssist/neos-frontendlogin/compare/8.3.1...8.4.0) (2024-02-28)


### Bug Fixes

* using another translationpackage did not result in all labels updated ([5a76495](https://github.com/UpAssist/neos-frontendlogin/commit/5a7649521cc425ab13f5e0af01dea90288de03a5))

### [8.3.1](https://github.com/UpAssist/neos-frontendlogin/compare/8.3.0...8.3.1) (2024-02-06)

## [8.3.0](https://github.com/UpAssist/neos-frontendlogin/compare/8.2.0...8.3.0) (2024-02-02)

## [8.2.0](https://github.com/UpAssist/neos-frontendlogin/compare/8.1.3...8.2.0) (2024-02-02)


### Features

* signup by email address ([d762e41](https://github.com/UpAssist/neos-frontendlogin/commit/d762e41f10390705d62d4c544e18d9758944bfe2))
* signup functionality ([6c2bc1d](https://github.com/UpAssist/neos-frontendlogin/commit/6c2bc1d97e470412ffbeb370c558185902269557))

### [8.1.3](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.1.2...8.1.3) (2023-09-13)

### [8.1.2](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.1.1...8.1.2) (2023-07-20)


### Bug Fixes

* better handling redirects ([2eb7321](https://bitbucket.org/upassist/upassist-neos-frontendlogin/commit/2eb73217e11eba3a62aab02b50b231eb09ef5866))

### [8.1.1](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.1.0...8.1.1) (2023-03-20)


### Bug Fixes

* error class on input should be on container ([af3eb9b](https://bitbucket.org/upassist/upassist-neos-frontendlogin/commit/af3eb9b10a9678fa85698f5530d3b2f636d04d4e))

## [8.1.0](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.0.6...8.1.0) (2023-03-20)


### Features

* password reset option ([ea89f99](https://bitbucket.org/upassist/upassist-neos-frontendlogin/commit/ea89f99a4938f27f9da107fbc159265af1c70560))

### [8.0.6](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.0.5...8.0.6) (2023-03-17)

### [8.0.5](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.0.4...8.0.5) (2023-03-17)

### [8.0.4](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.0.3...8.0.4) (2023-03-17)


### Bug Fixes

* casing inconsistency ([99f75c8](https://bitbucket.org/upassist/upassist-neos-frontendlogin/commit/99f75c8452f553f45e489b5069e951c9cff93b33))

### [8.0.3](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.0.2...8.0.3) (2023-03-17)


### Bug Fixes

* command controller is not working ([58b1d44](https://bitbucket.org/upassist/upassist-neos-frontendlogin/commit/58b1d44210dad2cfcb872f9cdedd36f3afe8b968))

### [8.0.2](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.0.1...8.0.2) (2023-03-17)

### [8.0.1](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/8.0.0...8.0.1) (2023-03-16)


### Bug Fixes

* incorrect build scripts ([79974ac](https://bitbucket.org/upassist/upassist-neos-frontendlogin/commit/79974acb43325aa0ee49861db977e79df6740098))

## 8.0.0 (2023-03-16)

## [7.4.0](https://bitbucket.org/upassist/upassist-neos-frontendlogin/compare/5.1.1...7.4.0) (2022-10-05)
