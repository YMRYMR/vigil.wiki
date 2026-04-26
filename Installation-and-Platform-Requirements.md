# Installation and Platform Requirements

## Release assets

Vigil publishes the following release assets from GitHub Releases:

- Windows installer: `Vigil-latest-windows-x86_64.exe`
- macOS disk image: `Vigil-latest-macos-aarch64.dmg`
- Linux AppImage: `Vigil-latest-linux-x86_64.AppImage`
- Combined bundle: `Vigil-latest-all-supported-os.zip`
- Signed update manifest and detached signature

Every published release is intended to carry artifact attestations, SLSA provenance, and a signed update manifest.

## Windows

### Install

1. Download the latest Windows installer from the releases page.
2. Run the installer.
3. Launch Vigil from the Start Menu or the installed shortcut.

### What elevation changes

On Windows, elevation matters a lot because the preferred monitoring backend is ETW. Without Administrator rights, Vigil can still run, but it falls back to slower polling behavior for monitoring and loses some response capability.

### Windows-specific requirements

- Windows installer path places Vigil under `Program Files`
- ETW-backed near-real-time monitoring requires Administrator rights
- Some active-response and service-management actions require elevation

### Windows developer notes

Building from source with full Windows icon embedding requires either:

- the Windows SDK `rc.exe`, or
- `llvm-rc`

If neither is present, the build still succeeds, but the custom icon embedding path is reduced.

## macOS

### Install

1. Download the latest DMG from GitHub Releases.
2. Drag `Vigil.app` into Applications.
3. Launch Vigil.

### Current macOS status

Current macOS releases do not have a native Endpoint Security backend. Instead:

- Vigil prefers DTrace-assisted polling when `dtrace` is available and permitted
- if that is not possible, Vigil falls back to polling-only monitoring

This means the macOS build is usable, but it should not be described as equal to the Windows ETW or Linux eBPF paths.

### Privilege model on macOS

Privileged features currently require launching Vigil from an elevated shell. In-app elevation is not yet the normal path on macOS.

## Linux

### Install

1. Download the latest AppImage.
2. Mark it executable:

```bash
chmod +x Vigil-*.AppImage
```

3. Launch it from the desktop or a terminal.

### Link-time and runtime requirements

For source builds, Linux needs GTK and AppIndicator-related packages for the UI backend:

```bash
sudo apt-get install libgtk-3-dev libxdo-dev libayatana-appindicator3-dev
```

### Capabilities and root

On Linux, Vigil can run in several modes:

- non-root with reduced visibility and reduced response capability
- non-root with Linux capabilities granted to the binary
- root with full access

For the strongest Linux monitoring and response paths, the project documents these capabilities:

```bash
sudo setcap cap_bpf,cap_net_admin,cap_perfmon,cap_dac_read_search,cap_dac_override+ep /path/to/vigil
```

These capabilities matter because:

- `CAP_BPF` and `CAP_PERFMON` are needed for the eBPF real-time path
- `CAP_NET_ADMIN` is needed for firewall-based isolation, IP blocking, and TCP kill actions
- `CAP_DAC_READ_SEARCH` and `CAP_DAC_OVERRIDE` help with process details owned by other users

Without the needed capabilities, Vigil falls back to polling on Linux.

## Where Vigil stores its local data

Vigil stores its local state in a per-user data directory:

- Windows: `%LOCALAPPDATA%\\Vigil`, then `%APPDATA%\\Vigil` as fallback
- macOS: `~/Library/Application Support/Vigil`
- Linux and other Unix-like systems: `$XDG_CONFIG_HOME/vigil`, then `~/.config/vigil`
- final fallback: a `vigil-data` directory beside the executable

This directory is where Vigil keeps:

- `vigil.json`
- logs
- audit data
- protected local state
- integrity-quarantine data
- optional forensic artifacts if no custom path is set

## Building from source

Basic source build:

```bash
git clone https://github.com/YMRYMR/vigil.git
cd vigil
cargo build --release
```

Useful commands:

```bash
cargo test
cargo build --release
```

If you use `just`, the project also documents:

```bash
just ci
```

## Safe deployment advice

- Use the official GitHub release assets when possible.
- On Windows and Linux, decide up front whether the machine will allow elevated operation.
- Do not assume macOS currently has equivalent backend depth.
- If you are deploying to sensitive systems, review [Forensics, Integrity, and Update Trust](Forensics,-Integrity,-and-Update-Trust) before relying on update or evidence workflows.
