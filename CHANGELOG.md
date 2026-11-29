# Changelog

## [Unreleased]

### Fixed
- The PriceSpy RSS feed now declares RSS version `2.0` instead of the invalid `3.0`. RSS 3.0 is not a real version, so feed readers and PriceSpy's importer could reject or misread the feed.

### Review carefully
- The feed's root `<rss>` version attribute changed. Confirm PriceSpy still accepts the feed after deployment.
