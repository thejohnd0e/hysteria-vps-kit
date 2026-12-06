# Hysteria VPS Kit

**English** · [Русский](README.ru.md)

Hysteria2 (QUIC over UDP, Salamander obfuscation) server installer and the `hy2-client` command to
manage identities. A small sibling of [xray-vps-kit](https://github.com/thejohnd0e/xray-vps-kit) and
[awg-vps-kit](https://github.com/thejohnd0e/awg-vps-kit): same idea, same commands style.

Why it exists: where inbound TCP from foreign VPS ranges is throttled, a UDP transport can still run at full
speed. Measured through one home ISP on 2026-10-26: VLESS/TCP to a VPS gave about 2 Mbit/s, Hysteria2 to the same
VPS gave 110-170 Mbit/s. That can change at any time; use it as one more channel, not as the only one.

## Part of the VPS kit family

`hysteria-vps-kit` is one of several independent tools for the same workflow: evaluate a VPS first, then set up VPN/proxy services on it.

| Project | Purpose |
|---|---|
| [quality-vps-kit](https://github.com/thejohnd0e/quality-vps-kit) | read-only evaluation of a fresh VPS |
| [xray-vps-kit](https://github.com/thejohnd0e/xray-vps-kit) | VLESS/Reality server installer and client management |
| [awg-vps-kit](https://github.com/thejohnd0e/awg-vps-kit) | AmneziaWG server installer and client management |
| **hysteria-vps-kit** (this repo) | Hysteria2 server installer and client management |

The kits are independent: none of them modifies or requires the others.

## Requirements

| | Minimum | Notes |
|---|---|---|
| OS | **Debian 12 or 13**, Ubuntu 22.04 / 24.04 | systemd and `apt` are required |
| CPU | amd64 or arm64 | arm64 is pinned but not tested natively |
| Network | public IPv4, **UDP** port open | default UDP 443; open it in the provider's firewall too |
| Memory | about 100 MB free | the service runs with the core only |
| Access | root | |

Missing `curl`, `jq`, `openssl`, `qrencode` and CA certificates are installed through `apt` (`--no-remove`).

## Install

Run as root on the server:

```bash
curl -fsSL https://raw.githubusercontent.com/thejohnd0e/hysteria-vps-kit/master/install.sh | bash -s -- --first-client one_us
```

The script puts the kit in `/opt/hysteria-vps-kit-src`, downloads the pinned Hysteria2 core, **verifies its
SHA-256**, creates a system user, a self-signed certificate (10 years), the state in
`/etc/hysteria-vps-kit/` and the service `hysteria-vps-kit`, and prints the first client's URI and QR code.
If `ufw` is active it opens the port (`ufw allow PORT/udp`) unless an existing rule already allows it (a rule without protocol or a port range counts), and records that, so uninstall closes it again. An existing rule that denies the port is reported, never changed.
Nothing else in your firewall is touched.

| Option | Default | Meaning |
|---|---|---|
| `--port PORT` | `443` | UDP listen port. Canonical decimal (1-65535). If busy, the installer stops and asks for another |
| `--sni DNS` | `www.bing.com` | certificate name and the site the server impersonates for unauthenticated probes |
| `--first-client NAME` | `main-user` | first identity |
| `--no-first-client` | | do not create an identity; Hysteria2 cannot run without one, so the service stays stopped until `hy2-client add NAME` (the same happens after the last identity is removed) |
| `--endpoint IPV4/HOST` | detected | address written into client URIs (IPv4 or DNS domain) |
| `--no-obfs` | | turn Salamander obfuscation off (not recommended) |
| `--repair` | | resume an incomplete installation without regenerating existing secrets |
| `--force-secrets` | | with `--repair`: allow regenerating TLS key and certificate if missing or mismatched (invalidates all issued client profiles) |
| `--binary FILE` | download | use a local core binary (the SHA-256 is still checked) |
| `--non-interactive` | | use flags and defaults without questions |

## Clients

```bash
hy2-client add phone          # new identity with its own password, prints the URI
hy2-client list
hy2-client show phone         # hysteria2:// URI
hy2-client show phone --qr    # QR code
hy2-client show phone --yaml --http 0.0.0.0:9230 --socks 0.0.0.0:8230   # client.yaml for the Hysteria2 client
hy2-client rotate phone       # new password for an identity (re-issue the URI after it)
hy2-client endpoint 203.0.113.5  # new server address in URIs after an IP change (no restart)
hy2-client remove phone
hy2-client backup             # root-only tarball (state, config, cert/key, unit, sysctl, core)
hy2-client restore /root/hysteria-vps-kit-backup-....tgz   # extract + repair
hy2-client logs -n 50         # service journal (also: -f, --since "1 hour ago")
hy2-client doctor          # read-only diagnostics; exit 1 if a check failed
hy2-client version
```

Names: letters, digits, `_ @ -`, up to 32 (no dot: the core splits userpass keys on dots, so `user.name` would break the config; write `user@example_com`), starting with a letter or digit. Client names are unique case-insensitively (Hysteria 2 treats userpass names without case distinction).

Modifying operations (`install.sh`, `update.sh`, `uninstall.sh`, `hy2-client add/remove/rotate/endpoint/backup/restore`) hold an exclusive lock (`flock`) to prevent concurrent race conditions.
Adding an identity rolls back state on service restart failure. Removing an identity enforces a fail-closed policy (if the service fails to restart with the revoked identity removed, the service is stopped rather than silently restoring access). Connected clients notice after the QUIC idle timeout and reconnect on their own, measured about 30 seconds of interruption.

The URI looks like
`hysteria2://NAME:PASSWORD@HOST:PORT/?sni=...&insecure=1&pinSHA256=...&obfs=salamander&obfs-password=...#NAME`.
`insecure=1` only turns off chain validation of the self-signed certificate; the client still checks the
**pinned SHA-256 fingerprint**, so a different certificate is rejected.

**Run the same sysctl on the machine that runs the client** (`net.core.rmem_max = 7500000`, `net.core.wmem_max = 7500000`): the download stream lands there, and with the 208 KB default the kernel drops QUIC packets (seen as stalls under load).

To turn an identity into a local HTTP/SOCKS5 proxy (for a router or a LAN), run the Hysteria2 client with the
`--yaml` output: `hysteria client -c client.yaml`. A container is as good as a service; use host networking if
the Docker bridge drops the QUIC handshake.

## Update and uninstall

```bash
curl -fsSL https://raw.githubusercontent.com/thejohnd0e/hysteria-vps-kit/master/update.sh | bash   # or: bash /opt/hysteria-vps-kit-src/update.sh
bash /opt/hysteria-vps-kit-src/update.sh --check     # exit 0 = up to date, 10 = update available
bash /opt/hysteria-vps-kit-src/uninstall.sh          # remove everything; --keep-config keeps /etc/hysteria-vps-kit (restore later with `install.sh --repair`; secrets and clients are kept); --yes does not ask
```

**Pinning the kit version.** By default the install and update scripts follow `master`. To stay on a reviewed
release, set `HVK_REF` to a tag (or commit) for both the first install and every update:

```bash
curl -fsSL https://raw.githubusercontent.com/thejohnd0e/hysteria-vps-kit/master/install.sh | HVK_REF=v0.2.3 bash
HVK_REF=v0.2.4 bash /opt/hysteria-vps-kit-src/update.sh      # moves the clone to that tag
bash /opt/hysteria-vps-kit-src/update.sh                      # without HVK_REF: back to master
```

The pinned Hysteria2 core is described in `releases/hysteria.lock.json` (version, URLs, SHA-256 for amd64 and arm64);
`tools/update-lock.sh VERSION` rewrites it together with the constants in `lib/common.sh`.

An update fast-forwards the clone, downloads a new core if the kit pins one (SHA-256 checked, the old binary
is kept as `hysteria.previous`), synchronizes the systemd unit, re-renders the config from `state.json` and restarts.
If the updated service fails to start, the previous consistent bundle (core, config, state, unit) is automatically restored.
Clients, certificate, obfuscation password and port are kept.

Uninstall removes project-created resources (tracked in `state.json`). If a system user or firewall rule pre-dated the installation, it is kept. Removing `/etc/sysctl.d/99-hysteria-vps-kit.conf` removes the configuration file; active kernel buffer values remain until reboot or manual reconfiguration.

## Files

| Path | Content |
|---|---|
| `/etc/hysteria-vps-kit/state.json` | port, SNI, endpoint, certificate pin, obfuscation password, identities (root only) |
| `/etc/hysteria-vps-kit/config.yaml` | rendered server config; edit `state.json` and run `hy2-client add`/`remove`, not this file |
| `/etc/hysteria-vps-kit/server.{crt,key}` | self-signed certificate |
| `/opt/hysteria-vps-kit/hysteria` | pinned core binary |
| `/etc/sysctl.d/99-hysteria-vps-kit.conf` | raises `net.core.rmem_max`/`wmem_max` to at least 7.5 MB (never lowers a larger value already set): with the 208 KB default the kernel dropped QUIC packets under load (seen as stalls with two devices streaming) |
| `/etc/systemd/system/hysteria-vps-kit.service` | the unit (sandboxed: `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`) |

## Tests

```bash
bash tests/lint.sh         # bash -n + ShellCheck
bash tests/run.sh          # sandbox suites (validation, install, render, clients, locking, repair, stagec, update, uninstall, doctor, ref): no systemd, no network
bash tests/core-config.sh  # feeds rendered configs to the real pinned core
```

The sandbox suites and real-core config checks run in CI. Verified by hand on a Debian 13 VM: real install with download and hash check,
traffic through a local Hysteria2 client (SOCKS), add/remove of identities, recovery after a server restart,
`update.sh --check` and the update path with an older core, full uninstall, and real `ufw` allow/doctor detection on live VPS hosts.
**Not tested on a real host yet:** `ufw delete` during uninstall when the rule has a comment, arm64, Ubuntu images (only in CI sandbox), IPv6-only hosts.

## Limits

- IPv4 only; the endpoint in URIs is one address.
- One UDP port, no port hopping, no bandwidth limits in the config (Hysteria2's congestion control is the default).
- If the network starts to throttle or block QUIC-like UDP, this channel stops working like any other.
  Seen once: after a long full-speed test the data path stalled for a while while the handshake still passed.

## License

MIT
