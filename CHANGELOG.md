All notable changes are documented in this file.

## 26.1 - 2026-12-18

- New version of `octez`: (security fixes): Ushuaia2 protocol

## 26.0 - 2026-11-30

- New version of `octez`: (security UAU): Ushuaia2 protocol

## 25.3 - 2026-10-20

- New version of `octez`: (robustness and reliability fixes): Ushuaia protocol

## 25.2 - 2026-09-04

- New version of `octez`: (security and robustness fixes): Ushuaia protocol
- Made DAL node directory explicit to fix some errors encountered with Ushuaia

## 25.0 - 2026-06-20

- New version of `octez`: Ushuaia protocol (Tallinn still active).

## 24.4 - 2026-04-17

- New version of `octez` (bugfixes): Tallinn protocol
- Documentation: corrected a mistake (useless command in section "Upgrade from the previous versions")

## 24.3 - 2026-04-07

- New version of `octez` (security fix): Tallinn protocol
- Moved documentation pages to `documentation/`

## v24.2_2 - 2026-03-01

- Documentation: set the new interactive tools (wizard and CLI) as the default workflow
  - Streamlined `README.md`: alternative (manual) sections now link to `MANUAL-OPS-REFERENCE.md` instead of inlining all details
  - Renamed `README-NEW-FEATURES.md` to `CLI-REFERENCE.md`
  - Renamed `maintenance-cheat-sheet.sh` to `manual-ops-cheat-sheet.sh`
  - Added `MANUAL-OPS-REFERENCE.md` as the reference document for the manual workflow
- `tezos-baker`: clarified the "help" command
- `tezos-baker`: added shell auto-completion for bash and zsh
  - Completion files installed automatically by `install-tezos-baker.sh` into system-wide directories (`/usr/local/share/`)
  - Works for all users (root or dedicated account), with or without `bash-completion` installed
  - New `tezos-baker completion bash|zsh` command for manual activation via `eval`
  - Covers all commands, sub-commands, and key arguments (including `yay|nay|pass` for `vote ballot`)

## v24.2 - 2026-02-28

- New version of `octez` (bugfixes): Tallinn protocol
- Made Tezpay double-check the previous `$TEZPAY_INTERVAL` cycles to prevent missed payouts after downtime.
- Introduced interactive setup wizard (`tezos-baker-setup.sh`) for guided initial configuration
  - Safe for existing installations: automatically creates backups and loads current values as defaults
  - Step-by-step prompts with input validation (Tezos addresses, numbers, etc.)
  - Automatic detection of system architecture and existing configuration
- Introduced modern CLI tool (`tezos-baker`) for simplified maintenance operations
  - Reusable helper functions for better maintainability
  - Commands: `setup`, `start`, `stop`, `restart`, `upgrade`, `upgrade-tezpay`, `stake`, `vote`, `history-mode`, `enable-bls`, `status`, `logs`
  - Support for `--version` flag to display `tezos-baker` version
- Added centralized version management in `tezos-constants.sh` (`TEZOS_BAKER_VERSION`)
- Added comprehensive documentation for new user-friendly features (`README-NEW-FEATURES.md`)
- Updated README.md with new setup and maintenance workflows
- Improved error handling in start/stop scripts for optional components (TezPay, Etherlink)
- Enhanced `stop-octez.sh` to stop all Octez processes more gracefully (baker, accuser, DAL, node)
- Added validation checks in `start-tezpay.sh` and `start-etherlink.sh` before launching services
- Adapted `install-tezos-baker.sh` to properly handle executable files without `.sh` extension
- Added `--branch` parameter to `install-tezos-baker.sh` for testing unreleased code from specific branches
- Replaced ghostnet by tallinnnet further to deprecation

## v24.1 - 2026-01-24

- New version of `octez` (bugfixes): Tallinn protocol.

## v24.0 - 2026-01-08

- New version of `octez`: Tallinn protocol (Seoul still active).
- Corrected upgrade instructions

## v23.3_2 - 2026-01-04

- Added BLS/tz4 signing support (initial setup and maintenance)
- Updated outdated OpenTezos reference URLs to use docs.tezos.com tutorials instead
- Fixed the restarting process of the "Switch history mode from full to rolling" section in the maintenance cheat sheet

## v23.3 - 2025-12-15

- New version of `octez`: Seoul protocol.
- Fixed a bug in `install-octez.sh` that could prevent `arm64` architectures from installing properly.
- Introduced the `x86_64` value for the `BAKER_ARCH` environment variable, deprecating `amd64`.
- Updated the snapshot URL in `tezos-env.sh.template`.
- Introduced the `--interval` TezPay parameter.
- Minor documentation rewording.

## v23.2 - 2025-09-12

- New version of `octez`: Seoul protocol (Rio still active).
- Switched from protocol-specific to unified baker and accuser

## v22.1 - 2025-06-15

- New version of `octez` (bugfixes): Rio protocol.
- Removed Mailchain contact: unused
- Added swap to the minimal harware requirements

## v22.0 - 2025-04-14

- New version of `octez`: Rio protocol (Quebec still active).
- Added a delay between the startup of the Etherlink node and its health check

## v21.4 - 2025-02-28

- New version of `octez` (technical enhancements and fixes): Quebec protocol. 
- Corrected documentation mistakes

## v21.3_2 - 2025-01-27

- Introduced the `NODE_NETWORK` configuration variable to enable deploying on ghostnet, mainnet, or any other network.
- Integrated the Etherlink Smart Rollup observer node (optional).
- Removal of the deprecated `payouts-substitutor` TezPay extension.

## v21.3 - 2025-01-25

- New version of `octez` (minor technical enhancements): Quebec protocol. 
- start-octez.sh: Longer pause time after node startup before starting DAL, baker and accuser
- stop-octez.sh: Separate stopping of the DAL node

## v21.1_2 - 2025-01-19

- DAL node integration.

## v21.1 - 2024-12-21

- New version of `octez`: Quebec protocol (ParisC still active).

## v21.0 - 2024-11-15

- New version of `octez`: Quebec protocol (ParisC still active).
- Documentation: delegators payment is made optional

## v20.3 - 2024-10-03

- New version of `octez` (new storage version): ParisC protocol. 
- Made the node history mode configurable
- Changed the default configuration values for staking

## v20.2 - 2024-07-17

- New version of `octez` (minor bug fix): ParisC protocol. 

## v20.1_2 - 2024-06-30

- Corrections and clarifications in the documentation
- Made the maintenance cheat-sheet consistent with the new upgrade process introduced in v20.1
- Payouts account delegation to the baker
- TezPay Payout Fixer installation without activation (TezPay is running in continual mode by default)

## v20.1 - 2024-06-19

- Added this changelog.
- Added updater executable `install-tezos-baker.sh`.
- New version of `octez` (critical bug fix): ParisC protocol (ParisB still active). 

## v20.0_2 - 2024-06-17

- Integration of the `payouts-substitutor` TezPay extension.
- arm64 support (formerly: amd64 only).
- Proper support for any `user:group` configuration in executable permission settings.
- Minor enhancements.

## v20.0 - 2024-05-29

- New version of `octez`: ParisB protocol (Oxford2 still active). 
- Switched from Serokell to Tezos Gitlab packaging.

## v19.2-1 - 2024-04-18

- New version of `octez` (security fix): Oxford2 protocol. Serokell packaging.

## v19.1-1 - 2024-02-08

- New version of `octez` (security fix): Oxford2 protocol. Serokell packaging.

## v19.0-1 - 2024-01-24

- New version of `octez`: Oxford2 protocol (Nairobi still active). Serokell packaging.

## v18.1-1 - 2023-11-21

- New version of `octez`: Nairobi protocol. Serokell packaging.

## v18.0-4 - 2023-11-10

- New version of `octez` (optimization): Nairobi protocol. Serokell packaging.

## v17.3-3 - 2023-11-10

- Initial release, packaged late: Nairobi protocol (Mumbai still active). Serokell packaging.
