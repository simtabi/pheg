# Changelog

All Notable changes to `pheg` will be documented in this file.

## [Unreleased]

### Fixed
- Declared the `simtabi/json-objects` VCS repository. That package is not on Packagist,
  so `composer update` on this package failed with "could not be found in any version"
  for anyone who had not declared the repository in their own root manifest.

