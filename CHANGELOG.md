# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `safecopy-resume`: `Store::kept_files` and `Expired::kept_files` say how many unfinished files
  are kept, beside the bytes they hold. `Expired` gained a public field, so code that builds it
  with a struct literal needs the new one.

[Unreleased]: https://github.com/cristiangirlea/safecopy/commits/main
