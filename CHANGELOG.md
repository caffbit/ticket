# Changelog

## [Unreleased]

### Changed
- Extracted `edit`, `ls`, `query`, and `migrate-beads` commands to plugins (ticket-extras)

### Fixed
- Partial ticket ID lookup now follows symlinked ticket directories

### Added
- `blocked` status for manually marking tickets as blocked
- `approved` status and `ready --approved` filtering; ready epics require all direct children to be closed
- `tree <id>` displays the selected ticket's parent hierarchy
- Automatically commit ticket changes from built-ins and successful plugins to an existing Git repository
- Plugin system: executables named `tk-<cmd>` or `ticket-<cmd>` in PATH are invoked automatically
- `super` command to bypass plugins and run built-in commands directly
- `TICKETS_DIR` and `TK_SCRIPT` environment variables exported for plugins
- `help` command lists installed plugins with descriptions
- Plugin metadata: `# tk-plugin:` comment for scripts, `--tk-describe` flag for binaries
- Multi-package distribution: `ticket-core`, `ticket-extras`, and individual plugin packages
- CI scripts for publishing to Homebrew tap and AUR

### Plugins
- ticket-factory 1.0.6: Support running an explicitly specified ticket ID without approval
- ticket-factory 1.0.5: Mark the ticket `blocked` when its Pi run fails
- ticket-factory 1.0.4: Add an elapsed-time heartbeat to factory sessions while Pi runs non-interactively
- ticket-factory 1.0.3: Always loads the `npm:@dietrichgebert/ponytail` Pi extension
- ticket-factory 1.0.2: Added `--model` (`-m`) and `--thinking` (`-t`) options for Pi runs
- ticket-factory 1.0.1: Renamed the `--concurrency` (`-c`) option to `--batch` (`-b`)
- ticket-factory 1.0.0: Run approved tickets in tmux sessions via wt worktrees and `pi -p /implement <id>`; optional concurrency (default 1)
- ticket-edit 1.0.1: Fixed partial ID lookup in symlinked ticket directories and empty-match counting
- ticket-ls 1.1.0: Added --tree parent hierarchy, creation-time sorting for flat lists, and successful empty-directory handling (also available as ticket-list)
- ticket-edit 1.0.0: Open ticket in $EDITOR (extracted from core)
- ticket-ls 1.0.0: List tickets with optional filters (extracted from core); `ticket-list` symlink for alias
- ticket-query 1.0.0: Output tickets as JSON, optionally filtered with jq (extracted from core)
- ticket-migrate-beads 1.0.0: Import tickets from .beads/issues.jsonl (extracted from core)

## [0.3.2] - 2026-02-03

### Fixed
- Ticket ID lookup now trims leading/trailing whitespace (fixes issue with AI agents passing extra spaces)

## [0.3.1] - 2026-01-28

### Added
- `list` command alias for `ls`
- `TICKET_PAGER` environment variable for `show` command (only when stdout is a TTY; falls back to `PAGER`)

### Changed
- Walk parent directories to find `.tickets/` directory, enabling commands from any subdirectory
- Ticket ID suffix now uses full alphanumeric (a-z0-9) instead of hex for increased entropy

### Fixed
- `dep` command now resolves partial IDs for the dependency argument
- `undep` command now resolves partial IDs and validates dependency exists
- `unlink` command now resolves partial IDs for both arguments
- `create --parent` now validates and resolves parent ticket ID
- `generate_id` now uses 3-char prefix for single-segment directory names (e.g., "plan" → "pla" instead of "p")

## [0.3.0] - 2026-01-18

### Added
- Support `TICKETS_DIR` environment variable for custom tickets directory location
- `dep cycle` command to detect dependency cycles in open tickets
- `add-note` command for appending timestamped notes to tickets
- `-a, --assignee` filter flag for `ls`, `ready`, `blocked`, and `closed` commands
- `--tags` flag for `create` command to add comma-separated tags
- `-T, --tag` filter flag for `ls`, `ready`, `blocked`, and `closed` commands

## [0.2.0] - 2026-01-04

### Added
- `--parent` flag for `create` command to set parent ticket
- `link`/`unlink` commands for symmetric ticket relationships
- `show` command displays parent title and linked tickets
- `migrate-beads` now imports parent-child and related dependencies

## [0.1.1] - 2026-01-02

### Fixed
- `edit` command no longer hangs when run in non-TTY environments

## [0.1.0] - 2026-01-02

Initial release.
