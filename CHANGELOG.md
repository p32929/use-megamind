# Changelog

What changed in each version of use-megamind, newest first. There are no tags or releases; the versions are the numbers in `package.json`, dated the day they were set.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- A test server and a test app with one example page for each feature (basic call, parameters, button click, callbacks, options, append, clear and reset, API errors, global validation), each with a "show code" view.
- Docs: a Sponsor button (Buy Me a Coffee), a funding link in `package.json`, and a contributing section.

### Changed

- Docs: README rewritten in plain English, with a share and support footer and a "You might also like" row of other apps. The hire and paid support text was removed.

## [1.0.8] - 2024-10-14

### Added

- Global validation: `setGlobalValidateOnSuccess` and `setGlobalValidateOnError` decide for every hook whether `onSuccess` or `onError` should run.
- Per-hook `validateOnSuccess` and `validateOnError` options that do the same for one hook.
- `callToAppend` adds new results to the data you already have instead of replacing it.

### Changed

- Works with both `import` and `require` (ES module and CommonJS builds).
- Docs: README rewritten around the new features.

## [1.0.7] - 2024-08-25

### Fixed

- `clear` now also lets the same call run again right away.

## [1.0.6] - 2024-08-25

### Added

- A `cache` option that keeps results in memory and returns them for the same call.

### Fixed

- Calls are now told apart by function name and parameters, so two different calls no longer block each other.

## [1.0.5] - 2024-07-06

### Fixed

- The call counter used by `maxCalls` now goes up after every successful call.

## [1.0.4] - 2024-07-03

### Added

- `reset`, which clears the data and error and also resets the call count and the saved result.
- When `maxCalls` is 1, the first result is saved and reused.

### Fixed

- The `callRighAway` option is now spelled `callRightAway`.

## [1.0.3] - 2024-07-02

### Added

- Descriptions (TSDoc) for every option, callback and returned value, so editors show help as you type.

## [1.0.2] - 2024-07-02

### Changed

- Docs: README updates.

## [1.0.1] - 2024-07-02

### Changed

- Debug logging is now off by default.

## [0.0.3] - 2024-07-02

### Changed

- Docs: README updates.

## [0.0.2] - 2024-07-01

### Changed

- Version number only, no code changes.

## [0.0.1] - 2024-07-01

### Added

- First version: a React hook that runs any async function and gives back `data`, `error` and `isLoading`, with `call` and `clear`.
- Options: call right away on mount, a minimum delay between calls, a maximum number of calls, and debug logging.
- Callbacks for loading start and finish, loading change, success and error.
