# Changelog

## Unreleased

### Fixed
- The root-owned checkout guard no longer lets through a makefile from outside the checkout whose path has a space (`make -f`)
- Security review: when monitors change, the form that loses the login drops its attempt and password, and only the form that started an attempt answers greetd; a late greetd reply to a cancelled attempt (a Quickshell 0.3.2 bug) can no longer start a login that sent no password; the session is fixed at Enter; a typed but unsent password is cleared after a minute or on Escape and never shows its last character; the log no longer records the login name, PAM text or the session command, `rememberUser = false` stops saving the name, and `make diagnose` shares only start and error lines, without control codes
- A greeter that fails to load no longer loops: unless its log shows greetd accepted a session, the launcher falls back to `agreety` (Codex audit)
- Security: `make diagnose` reads the greeter log as the `greeter` user, not root; the session log is created private (0600) from the start, and logging is skipped if that fails (Codex audit)

### Added
- Decision records in `docs/adr/`: eight ADRs for the repo's existing decisions
- Copied from `NobodyOne04/sddm-login` at `b58cb01` under a name that matches what it is: a greetd + Quickshell greeter (no SDDM)
- CI runs `make lint` on every PR, in an Arch container; `make lint` now also runs `Hyprland --verify-config`
  on the greeter's own `system/hyprland.lua`
- `CLAUDE.md`: how to work on this repo with Claude Code

### Changed
- Every target run as root, and `make deps` and `diagnose`, stop on a checkout anyone but root could change (archminimal-setup ADR-0013); install, update and recovery steps use the root-owned checkout
- Sibling repos renamed: links and paths say `archminimal-setup` (was `linux_setup`) and `archminimal-hypr`
  (was `hyprland`), incl. the hint in `make diagnose`
- Apache-2.0 license: LICENSE file, linked from the README

### Fixed
- Safety net: when Hyprland is installed but can't run (no 3D in a VM, a crash after an update), the launcher
  now falls back to the text login instead of greetd restarting a broken greeter in a loop
- The password only answers a hidden PAM prompt; a visible one (username, a code asked first) gets
  "unsupported prompt" instead of the password typed into it
- The session log (`~/.local/state/archminimal-session.log`) is readable by its user only
- `make lint` never ran qmllint on Arch (it lives in `/usr/lib/qt6/bin`, not on PATH)
- README after the rename: paths, file list (`LoginState.qml`, `diagnose.sh`), what the safety net covers
