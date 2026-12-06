# Changelog

## 0.2.8 - 2026-12-06
- Fix: `install.sh --repair` (and therefore `hy2-client restore`) kept any working core binary but
  wrote the pinned version into `state.core`. Restoring a backup made with an older core left the old
  binary running, `state.core` said otherwise, and `doctor` failed with "core binary: version mismatch".
  Repair now keeps the core only if it is the pinned version. Any other core is replaced by the pinned,
  sha256-verified one, and the replaced core is kept as `hysteria.previous`.

## 0.2.7 - 2026-12-06
- Pinned Hysteria2 core updated from `v2.13.0` to `v2.14.0` (UDP forwarding optimizations, `quic-go` v0.65.0).
- Documentation typos fixed and test suites/commands synced across `README.md` / `README.ru.md`; ShellCheck 0.10.0 compatibility fix in `tests/run.sh`.

## 0.2.6 - 2026-11-20
- `hy2-client endpoint ADDR`: changes the server address written into URIs and `client.yaml` after the server IP changes (IPv4 or DNS name). Only `state.json` changes (the server config and certificate do not contain the address, clients pin the certificate hash), so no restart is needed.

## 0.2.5 - 2026-11-12
- `hy2-client rotate NAME`: changes an identity's password without renaming it (for a compromised URI),
  with the same backup/rollback guarantees as `add`; prints the new URI.
- `hy2-client backup [FILE]`: root-only (mode 600) tarball of state, config, TLS key/cert, unit, sysctl
  file and the core binary; `hy2-client restore FILE` validates the archive, saves the current
  installation aside, extracts, fixes permissions and finishes through `install.sh --repair`.
- `hy2-client logs [-n N] [-f] [--since TIME]`: journalctl wrapper scoped to the service.
- Release tags (`v0.2.4`, `v0.2.5`, ...) for use with `HVK_REF`.

## 0.2.4 - 2026-11-12
- `install.sh --repair` now also updates `state.version`, so a repaired installation no longer looks
  outdated to `doctor` and `update.sh`.
- `hy2-client add/remove`: an unexpected failure between the backups and the verified restart now
  restores them (ERR trap = rollback / fail-closed) instead of only deleting the backups.
- `install.sh` bootstrap resolves an `HVK_REF` that names a remote branch (`origin/REF`), same as
  `update.sh`.
- `update.sh` fails with a clear message when the clone has no upstream branch instead of a confusing
  "update available"; after a rollback it says that the clone itself stays on the new commit.
- `hvk_restart_service` waits 2 s (was 1) and verifies that the UDP port is actually listening before
  reporting success.
- The self-signed certificate now carries `subjectAltName=DNS:<sni>` in addition to `CN`.

## 0.2.3 - 2026-11-08
- `HVK_REF` pins the kit to a tag or commit for `install.sh` (bootstrap) and `update.sh`; `update.sh` can move
  the clone between tags and back to `master`.
- `releases/hysteria.lock.json` describes the pinned core; `tools/update-lock.sh VERSION` updates it and
  `lib/common.sh` from the official `hashes.txt`; a test keeps both in sync.
- Client names may no longer contain a dot: the core splits `userpass` keys on dots, so `user.name` or an
  e-mail address produced a config it refuses to load (found by the new real-core test). `doctor` reports
  existing names with dots as a failure.
- CI feeds the rendered configs to the real pinned core (`tests/core-config.sh`).

## 0.2.2 - 2026-11-08
- `uninstall.sh --keep-config` marks the state `uninstalled`; `install.sh` then restores the installation
  with the same secrets, `update.sh` refuses to run on it.
- `uninstall.sh` works with a damaged `state.json`; `--help` needs no root.
- One ufw rule parser for installer and `doctor`: rules without protocol, port ranges and lists, first-match
  order, and deny rules are understood.
- The UDP buffer sysctl never lowers a larger value that is already set.
- Hysteria2 cannot start without identities: with none (install `--no-first-client`, removal of the last
  identity) the service stays stopped; `hy2-client add` starts it, `doctor` warns instead of failing.
- Endpoint detection tries four services, then the route source address.
- Secrets are no longer passed in `jq` arguments; `hvk_rand` is bounded.
- `update.sh` verifies the new core before it takes the backup and cleans up on failure.
- Unreadable `state.json` gives a permission error instead of "invalid JSON".

## 0.2.1 - 2026-11-04
- `doctor` fixes (UFW active detection, core exit status, sysctl values).

## 0.2.0 - 2026-11-04
- Reliability: exclusive lock, atomic state/config with rollback, fail-closed `remove`, `install.sh --repair`,
  ownership tracking, stricter validation. Added `hy2-client doctor`.

## 0.1.1 - 2026-10-26
- UDP buffer sysctl for QUIC.

## 0.1.0 - 2026-10-26
- First release: installer, `hy2-client`, update, uninstall, sandbox tests, CI.
