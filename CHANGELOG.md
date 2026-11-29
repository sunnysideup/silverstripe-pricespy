# Changelog

## [Unreleased] — from 4b407b3 to 75aac74 (2026-11-29)

### Changed
- The module now depends on the `5.x-dev` branch of the Google Shopping feed package instead of `dev-master`, so it stays on the Silverstripe 5 compatible line rather than tracking whatever lands on master.

### Fixed
- The PriceSpy RSS feed now declares RSS version `2.0` instead of the invalid `3.0`. RSS 3.0 is not a real version, so feed readers and PriceSpy's importer could reject or misread the feed.

### Dependencies
- `sunnysideup/ecommerce-google-shopping-feed`: constraint changed from `dev-master` to `5.x-dev`. This is a branch switch, not a tagged release. The resolved code may differ on the next `composer update`.

### ⚠️ Review carefully
- The dependency constraint change means the next `composer update` may pull different code from the feed package. Test the feed output after updating.
- The feed's root `<rss>` version attribute changed. Confirm PriceSpy still accepts the feed after deployment.
