## [0.1.2] - 2025-11-27
### Added
- `-c, --from-cwd` option for `ngt search` to start the search from the current working directory instead of the notebook base.

## [0.1.1] - 2025-10-27
### Fixed
- Friendly error when printing a note that was deleted after the display index was created. Suggests `ngt ls` or `ngt search` to refresh.
- Self heal cwd if cwd directory is deleted.