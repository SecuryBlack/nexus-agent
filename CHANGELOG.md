# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- **Linux installer**: reinstalling no longer stops the running agent before the download. If the installation fails halfway, the server stays connected with the version it had; before, it was left disconnected until someone started the service by hand.

## [0.2.27] - 2026-12-22

### Security
- **Dependencies**: all dependencies updated to their latest compatible versions, which picks up every published security fix available for Nexus. No behaviour changes.

## [0.2.26] - 2026-12-22

### Fixed
- **Linux compatibility**: Linux binaries need glibc 2.17 or later (built with cargo-zigbuild, as OxiPulse does since 0.4.1). They previously needed the glibc of the build machine, so the agent did not start on Debian 12 and systemd kept restarting it (`GLIBC_2.38 not found`). Local agents such as OxiPulse kept running, but their data never reached SecuryBlack.

## [0.2.25] - 2026-12-19

### Security
- **Release signing keys rotated**: sb-agent-core 0.4.4. Nexus now only accepts updates signed with the new SecuryBlack release keys; the previous private keys were lost (not leaked). Earlier versions cannot update themselves to this one: replace the binary by hand once (the panel shows how), and automatic updates work again from here.

## [0.2.24] - 2026-11-22

### Added
- **Allow the app tunnel from the panel**: the new `set_tunnel_apps` command writes `tunnel_apps` to `agent.toml` and restarts the agent, so the permission no longer needs a command on the server. The agent only obeys it with a valid signature from the SecuryBlack API, so the gateway cannot grant itself the permission.

## [0.2.23] - 2026-11-21

### Added
- **HTTP tunnel for deployed apps**: with `tunnel_apps = true` in `agent.toml`, the tunnel may also reach the local ports where CromoForge publishes the apps deployed from the panel (20000-29999), so an app on a machine without a public IP can be served on its own domain without listing a port per deployment. Off by default.

## [0.2.22] - 2026-11-21

### Added
- **HTTP tunnel (experimental, off by default)**: the gateway can ask the agent for a connection to a local port, and the agent pipes it through the tunnel it already keeps open, so a service on a machine without a fixed IP or open ports can be reached from a public domain. The agent only connects to `127.0.0.1`, and only to the ports listed in `tunnel_ports` in `agent.toml`. With the list empty, which is the default, it ignores these requests.

## [0.2.21] - 2026-11-14

### Fixed
- **Startup crash in 0.2.20**: the agent panicked when opening the tunnel ("Could not automatically determine the process-level CryptoProvider"). rustls now gets both `ring` and `aws-lc-rs` from the dependency tree, and tonic 0.12 builds the tunnel's TLS config without a provider. The agent now installs `ring` as the process default at startup. 0.2.20 was pulled.

## [0.2.20] - 2026-11-14

### Security
- **Dependencies**: `sb-agent-core` 0.4.3, which moves `self_update` to 1.3 and `zip` to 9.x (GHSA-m665-v7pm-7grj, GHSA-q7v9-x93c-xqv3, GHSA-8hxf-qr8p-62x4), and `rustls` 0.23.46. Releases are still verified with zipsign before installing.

## [0.2.19] - 2026-10-23

### Added
- **Signed commands (S4)**: Before running each order, the agent reports whether its signature checks out (`sig:ok` or the reason it does not) (sb-agent-core 0.4.2). Unsigned orders are still accepted: this only measures the fleet before signatures become mandatory.

## [0.2.18] - 2026-10-23

### Fixed
- **Logs**: Old log files are deleted again; only the last 7 days are kept (sb-agent-core 0.4.1). Rotated files (`nexus-agent.log.YYYY-MM-DD`) were never removed: a Windows install had 131 of them.

## [0.2.17] - 2026-10-16

### Security
- **Commands**: Forward S4 command signatures (`signature`, `expires_at` in `CommandRequest`) to local agents, and verify them for commands nexus runs itself (`update_now`). During the transition any verification failure (unsigned, invalid or expired) is accepted with a warning.

## [0.2.16] - 2026-10-14

### Security
- **Auto-update**: Only installs ed25519-signed releases (`sb-agent-core` 0.3).

## [0.2.15] - 2026-09-20

### Added
- **Registry**: Add local discovery and auto-installation support for `TitanVault` backup agent.
- **Registry**: Expand dynamic agent registration and status reporting for `CromoForge`.

## [0.2.14] - 2026-09-13

### Added
- **Registry**: Add discovery, health checking, and command routing for `CromoForge` container management agent.

## [0.2.13] - 2026-09-13

### Fixed
- **Windows**: Add `windows-static-crt` and PowerShell 5.1 / Windows Server 2019 compatibility fixes.
- **Registry**: Ensure binary lookup locates `.exe` extensions reliably on Windows.

## [0.2.12] - 2026-08-24

### Added
- **Commands**: Implement `update_now` command for nexus-agent itself to enable manual remote upgrades.

## [0.2.11] - 2026-08-24

### Fixed
- **Routing**: Correct `os_upgrade` socket naming by resolving target agent to socket binary name.

## [0.2.10] - 2026-08-24

### Fixed
- **CI**: Fix release tarball packaging and asset checksum generation.

## [0.2.9] - 2026-08-24

### Added
- **Tunnel**: Bi-directional command intake and command routing with `sb-agent-core` shared-token authentication.

## [0.2.8] - 2026-08-23

### Changed
- **Dependencies**: Consume `sb-agent-core` from crates.io.

## [0.2.7] - 2026-08-23

### Changed
- **Architecture**: Retrofit onto shared `sb-agent-core` runtime.

[Unreleased]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.16...HEAD
[0.2.16]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.15...v0.2.16
[0.2.15]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.14...v0.2.15
[0.2.14]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.13...v0.2.14
[0.2.13]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.12...v0.2.13
[0.2.12]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.11...v0.2.12
[0.2.11]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.10...v0.2.11
[0.2.10]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.9...v0.2.10
[0.2.9]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/SecuryBlack/nexus-agent/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/SecuryBlack/nexus-agent/releases/tag/v0.2.7
