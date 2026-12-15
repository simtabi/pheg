# Changelog

All Notable changes to `pheg` will be documented in this file.

## [Unreleased]

### Fixed
- `composer update` resolves this package's own dependencies again. Two things were stopping
  it, and both had to go: `simtabi/json-objects` is not on Packagist and no `repositories`
  entry pointed at it, so it could not be found at all; and with no `minimum-stability` the
  default of `stable` then rejected it, because that package carries no tag and offers only
  `dev-main` and its `1.0.x-dev` alias. Verified by resolving to completion.
- Corrected the claim made for the `repositories` entry when it landed. It was described as
  fixing resolution **for consumers of this package**. It does not: composer reads only the
  root package's `repositories`, so a consumer still has to declare the `simtabi/json-objects`
  repository in its own manifest. `simtabi/smart-pricing-sdk` already does, which is why that
  consumer worked throughout and nothing surfaced this.

