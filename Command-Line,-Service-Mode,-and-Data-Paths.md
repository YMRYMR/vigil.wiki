# Command Line, Service Mode, and Data Paths

This page explains the parts of Vigil that matter when you are operating it as
more than a desktop window: command-line entrypoints, background service mode,
break-glass recovery, and where the application keeps its local state.

## Command-line flags

Vigil is primarily a GUI application, but the main binary also exposes a small
set of operational flags:

- `--install-service`
- `--uninstall-service`
- `--break-glass-recover`
- `--verify-update-manifest MANIFEST.json MANIFEST.json.sig`
- `-h` or `--help`

Run the binary with no flags to launch the normal desktop application.

## What each flag does

### `--install-service`

Installs Vigil's boot-time background service or daemon for the current
platform.

Use this when you want Vigil to start monitoring before the user logs in.

Operationally, this matters for:

- pre-login network activity
- early persistence-style behavior
- workstation coverage that should survive user logoff

### `--uninstall-service`

Removes that service or daemon.

Use this when you no longer want boot-time monitoring or when you are cleaning
up an installation.

### `--break-glass-recover`

Runs Vigil's watchdog-style recovery entrypoint for stale isolation.

This is not meant to be called manually in ordinary use. Vigil schedules it
through platform-native task mechanisms while isolation is active so networking
can be restored if the primary process stops refreshing its heartbeat.

### `--verify-update-manifest`

Verifies a signed release manifest against Vigil's embedded trust anchor.

This is the command to use when you want offline confidence that the release
metadata itself is authentic before trusting a downloaded asset.

Example:

```bash
vigil --verify-update-manifest Vigil-latest-update-manifest.json Vigil-latest-update-manifest.json.sig
```

## Service mode by platform

Vigil's install and remove commands are platform-aware.

### Windows

Run from an elevated shell:

```powershell
vigil.exe --install-service
vigil.exe --uninstall-service
```

Windows service mode is the most mature deployment path and pairs naturally
with the ETW-first monitoring backend.

### Linux

Run from a privileged shell:

```bash
sudo vigil --install-service
sudo vigil --uninstall-service
```

Linux service mode is useful when you want coverage before login or want the
 monitor to run independently of a user desktop session.

### macOS

Run from a privileged shell:

```bash
sudo vigil --install-service
sudo vigil --uninstall-service
```

Because macOS monitoring is still a fallback-oriented path in the current
release, service mode should be understood as a deployment convenience, not as
evidence of parity with the Windows or Linux backends.

## Break-glass recovery model

Break-glass recovery exists to reduce the risk of operator lockout during
machine isolation.

The current design is:

1. Vigil applies temporary network isolation.
2. Vigil writes and refreshes heartbeat state while it remains healthy.
3. Vigil registers a scheduler entry that re-runs the same binary with
   `--break-glass-recover`.
4. If the heartbeat becomes stale past the configured timeout, that recovery
   path restores networking.

The scheduler mechanism differs by platform:

- Windows Task Scheduler
- Linux cron
- macOS launchd

This design matters because a containment feature that can strand the operator
indefinitely is not a safe workstation-defense control.

## Autostart versus service mode

These are not the same thing.

- Autostart means "launch the desktop app at login."
- Service mode means "run monitoring before or without a desktop session."

Autostart is a convenience feature. Service mode is a coverage feature.

## Elevated relaunch on Linux

On Linux, the desktop application can relaunch itself through `pkexec` when
the operator asks to run with elevated privileges.

That is useful for:

- firewall-backed containment
- stronger monitoring paths
- other privileged actions that are unavailable in an ordinary user session

If `pkexec` is unavailable, Vigil does not fake elevation. It surfaces that the
required helper is missing.

## Where Vigil stores local data

Vigil keeps local state in a per-user data directory, with platform-specific
resolution:

- Windows: `%LOCALAPPDATA%\\Vigil`, then `%APPDATA%\\Vigil` as fallback
- macOS: `~/Library/Application Support/Vigil`
- Linux and other Unix-like systems: `$XDG_CONFIG_HOME/vigil`, then
  `~/.config/vigil`
- Final fallback: a `vigil-data` directory beside the executable

## What lives in that directory

The data directory can contain:

- `vigil.json`
- protected policy-integrity metadata
- logs
- `logs/vigil-audit.jsonl`
- behavioral baseline state
- active-response state
- quarantine state
- break-glass heartbeat and scheduler state
- startup integrity reports
- operator provenance registry data
- optional forensic artifacts
- integrity quarantine content

## Important file families

### `vigil.json`

This is the main operator configuration file. It is not treated as an ordinary
unchecked JSON file; it is wrapped in Vigil's protected policy-store path.

### `logs/`

This contains rolling application logs and the structured audit stream.

### `artifacts/`

This is where forensic capture output can live when enabled, such as:

- PCAP or PCAPNG captures
- process dumps
- TLS sidecars
- per-artifact provenance manifests

### `quarantine/integrity/`

This is where Vigil moves corrupted or untrusted Vigil-owned forensic artifact
sets so they do not remain mixed with trusted evidence.

## Why these paths matter operationally

Security operators often need to answer:

- what configuration was active?
- what did Vigil record?
- what evidence was captured?
- what file changed?
- what did the tool quarantine or restore?

Knowing the data layout makes those answers faster and more defensible.

## Safe operator habits

- Back up the data directory if you rely on local evidence.
- Do not edit protected Vigil-owned state files by hand.
- Treat changes to blocklists and response-rule files as configuration events
  that should be intentional and reviewed.
- Verify the signed update manifest in sensitive environments before trusting a
  downloaded build.
