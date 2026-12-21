# Change Log

All notable changes to the "laravel-pint" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [Unreleased]

## [2.5.1] - 2026-12-21

### Changed

- Added a link to Tusk PHP in the extension README.
- Use trusted publishing for marketplace releases.

## [2.5.0] - 2026-10-17

### Added

- **Blade formatting**: opt in with the `laravel-pint.formatBlade` setting to format `*.blade.php` files and include them when formatting the workspace. Requires Laravel Pint 1.30.0 or newer (and Node.js where Pint runs); older Pint releases skip Blade files and keep formatting PHP as before [#94]
- `pint.json` autocompletion for the `Pint/laravel_blade` rule

## [2.4.1] - 2026-08-11

### Fixed

- Respect resource-scoped Laravel Pint settings for each folder in multi-root workspaces and monorepos [#75]

## [2.4.0] - 2026-08-11

### Changed

- Unified local Pint, Laravel Sail, Docker, and global Pint process execution behind a single command runner

### Fixed

- Fall back to `php` when VS Code's `php.validate.executablePath` setting is unset or empty on Windows [#72]
- Support Herd-style `php.bat` PHP executables and preserve native Windows Pint launchers (`.cmd`, `.bat`, `.exe`) [#72]
- Added Windows CI regression coverage for the PHP fallback and Herd executable paths [#72]

## [2.3.0] - 2026-08-10

### Changed

- The `Format document using Laravel Pint` command now always formats the open PHP buffer in memory and never saves the file as part of formatting [#78]
- Document formatting now sends source to Pint through stdin (`-` and `--stdin-filename`) and applies Pint's stdout as a VS Code text edit, removing temporary-file round trips
- Docker document formatting now forwards stdin with `docker exec -i`

### Fixed

- Preserve Pint stdout exactly when formatting documents, including final newlines
- Run macOS integration tests against the modern VS Code `Code` executable when the legacy `Electron` launcher is unavailable

## [2.2.1] - 2026-08-10

### Fixed

- Enable Laravel Pint by default, including in VS Code Remote environments [#84]
- Skip `node_modules` while resolving workspace executables and configuration files to avoid slow pnpm projects [#81]
- Match excluded directories as path segments so excluding `app` does not exclude `app-modules` [#82]
- Allow configurable Pint rules to be enabled or disabled with a boolean in `pint.json` [#68]
- Version publishing on open-vsx (affecting Codex and VSCodium) were being tagged as pre-release (all v2)

## [2.2.0] - 2026-08-10

### Added

- Docker-based integration test workflow [#85] (thanks @luigimannoni)

### Changed

- Refined the generated Pint rule schema and its test coverage
- Run integration tests for pull requests using a downloaded VS Code test binary

### Fixed

- Docker test paths on Windows and native container CLI execution
- Removed retired README badges (Microsoft VSCode marketplace)

## [2.1.0] - 2026-03-09

### Added

- Cross-platform VS Code tasks for compile, lint, test, package, and Laravel Sail test runs
- More detailed Laravel Pint output logs, including resolved executable paths, arguments, working directory, duration, and captured stdout / stderr

### Changed

- Manual document formatting now uses direct file formatting for clean files and the in-memory edit path for dirty buffers
- Integration tests now run with a deterministic temp root and a higher format-on-save timeout for slower runners

### Fixed

- Workspace command resolution now caches executable and config lookups and invalidates them when extension settings change
- Laravel Sail document formatting now rewrites host absolute paths to workspace-relative paths before entering the container
- Process spawning now handles native Windows launchers more reliably and treats Laravel Pint's `FIXED` exit status as a successful formatting run
- Workspace exclude patterns are now reloaded from `pint.json` without forcing a window reload
- Format-on-save no longer double-runs the Pint process through a second ad hoc save hook
- Integration coverage is now stable for manual formatting, custom executable/config usage, global fallback, Laravel Sail, workspace formatting, and `dirtyOnly`

## [2.0.0] - 2026-03-09

### Added

- Support for the `empty` Laravel Pint preset in extension settings and schema validation
- A generated integration-test playground that downloads pinned Laravel Pint `v1.27.1` during test runs
- End-to-end extension coverage for local Pint, custom executable/config, global fallback, Laravel Sail, workspace formatting, and `dirtyOnly` workspace formatting

### Fixed

- Corrected the `cache-file` property key and description in the Pint schema [#80] (thanks @patrickcarlohickman)
- Added the `--repair` flag to Pint command execution [#79] (thanks @saade)
- Closed command stdin explicitly to avoid hanging subprocesses
- Awaited Pint command completion so formatting failures surface correctly
- Applied Laravel Sail resolution in the actual formatting path, not only during readiness checks
- Improved Windows command execution for native global Pint launchers (`.cmd`, `.bat`, `.exe`)
- Returned the formatting promise from the `laravel-pint.format` command
- Reworked document formatting so the provider returns real text edits for the active buffer

## [1.3.0] - 2025-01-17

### Fixed

- Fix casing on case-insensitive filesystems [#67] (thanks @adrum)

### Changed

- Pint config json schema updated to PHP CS Fixer 3.56.2

### Removed

- Pint config json schema with Laravel Pint own fixers (`Laravel/laravel_phpdoc_alignment`)

## [1.2.1] - 2024-07-05

### Fixed

- Fix compatibility with Laravel Herd on Windows [#62] (thanks @vikas5914)

## [1.2.0] - 2024-03-13

### Added

- Pint `--dirty` option as a extension setting [#60] (thanks @tobinguyenn)

## [1.1.7] - 2024-02-15

### Fixed

- Windows paths [#55 #57] (regression from d421f4b3c58fb2dc42c0096db084eaa06974088e, thanks @balthild)

### Changed

- Pint config json schema updated to PHP CS Fixer 3.49.0

## [1.1.6] - 2023-12-26

### Fixed

- Use relative path as Pint uses current working directory (cwd) [#50 #51] (thanks @mho22)
- Ignore VSCode excluded paths so Pint executable can be found [#46 #45] (thanks @fritz-c)

### Changed

- VSCode minimum version upgraded (`1.68.0` to `1.82.0`)
- Pint config json schema updated to PHP CS Fixer 3.41.1

## [1.1.5] - 2023-06-28

### Added

- `PER` preset to JSON schema and config [#41]
- Fixes to JSON schema generator [#40 #42] (thanks @yaegassy)

## [1.1.4] - 2022-11-24

### Fixed

- Issue resolving fallback to global Pint binary [#28] (thanks @jasonvarga)

## [1.1.3] - 2022-10-16

### Added

- Extension published to Open VSX for VSCodium users: https://open-vsx.org/extension/open-southeners/laravel-pint

## [1.1.2] - 2022-08-30

### Changed

- Use global context for extension initial installation auto-config [#24]

## [1.1.1] - 2022-08-16

### Fixed

- Custom config file path resolution (now yes, thanks to @adrum for the PR) [#23]
- Workspace files format command

### Changed

- `laravel-pint.configPath` now is also being used by the extension's exclude paths

## [1.1.0] - 2022-08-12

### Added

- More logging debug information (only enabled by setting the option `laravel-pint.enableDebugLogs`)

### Changed

- Format workspace was formatting all workspaces, now it formats only current active document's workspace (otherwise it complains about it on the Output logs tab of VS Code)

### Fixed

- Custom config file path resolution [#22]
- File formatting triggers under the whole workspace [#21]
- Minor bug with extension version debug info getting logged

## [1.0.2] - 2022-08-04

### Fixed

- Order of command arguments on PHP when running in Windows (thanks @serdartaylan) [#18]

## [1.0.1] - 2022-08-03

### Fixed

- Hide status bar with others document languages
- Show disabled status bar with active files that are excluded by Laravel Pint
- Fix command execution on Windows wasn't made properly

### Added

- First extension enable pre-setting workspace language-scoped (PHP) config: `editor.formatOnSave` and `laravel-pint.enable`
- Some output messages

## [1.0.0] - 2022-08-03

### Fixed

- Support to run Laravel Pint or Laravel Sails with PHP on Windows [#18]

### Added

- Support for multi-workspace environment
- Spanish translation for extension settings
- Extension category to _Formatters_ (now it works like a proper VS Code formatter) [#17]
- More debugging messages (can be enabled by the setting option `laravel-pint.enableDebugLogs`)
- Status bar that shows extension debug output on click (still work in progress...)
- Security support for untrusted workspaces (limited functionality to just global)
- Add fallback to global Laravel Pint command whenever local binary isn't found in any workspace (supporting both Windows & Linux/Mac OS), configurable by the setting `laravel-pint.fallbackToGlobalBin` [#20]

### Changed

- Major codebase refactor

### Removed

- VS Code task provider for workspace formatting (in favour of the same format project command **which now works with multiple workspaces**)

## [0.7.3] - 2022-07-10

### Fixed

- Regression introduced in a3b67a5ef1cb4126d5605f062861c62deda3fbf5 (#15)

## [0.7.2] - 2022-07-07

### Fixed

- Minor changes to code style and internal fixes

## [0.7.1] - 2022-07-05

### Fixed

- Fix psr12 preset on `pint.json` autocompletion (thanks @yaegassy)

## [0.7.0] - 2022-06-30

### Added

- Format workspace files command.
- Format task provider.

## [0.6.1] - 2022-06-29

### Fixed

- Regression on alerts when projects aren't using Laravel Pint (#1).

## [0.6.0] - 2022-06-28

### Added

- `pint.json` JSON schema validator for validation and autocompletion.

## [0.5.0] - 2022-06-27

### Added

- Laravel Sail compatibility, adding options `runInLaravelSail` (default: false) and `sailExecutablePath` (default: `vendor/bin/sail`).

### Fixed

- Make default settings all compatible with Windows paths.
- Format command visible even when extension has not been activated.

## [0.4.0] - 2022-06-27

### Added

- Option `auto` for preset to leave it empty on the executable arguments.

### Changed

- `configPath` default behaviour (out of the box) to auto align and improve user experience and extension maintenance alignment with the official Laravel Pint.

## [0.3.0] - 2022-06-26

### Changed

- Extension's default preset to be `laravel` as of v0.2.0 release of Laravel Pint (before was `psr-12`) (#8, thanks @zepfietje)

## [0.2.1] - 2022-06-23

### Changed

- Added an hi-res version of the icon (#3, thanks @caneco)

## [0.2.0] - 2022-06-23

### Added

- `preset`, `config` and `formatOnSave` settings ([check this for more info about presets configuration](https://github.com/laravel/pint/tree/main/resources/presets))

### Fixed

- Settings auto reload on save

### Removed

- Alerts when executablePath setting isn't available in local project (#1)

## [0.1.0] - 2022-06-23

### Added

- Initial release
