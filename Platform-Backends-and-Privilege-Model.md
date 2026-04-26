# Platform Backends and Privilege Model

## Why backend quality matters

Vigil is cross-platform, but its collection quality is not identical across operating systems. Understanding the backend in use is necessary if you want to interpret both what Vigil sees and what it might miss.

## Windows

### Preferred backend

Windows uses ETW as the real-time monitoring path.

The project describes:

- near-real-time TCP event collection
- startup snapshot polling for pre-existing connections
- hybrid operation so polling still helps close gaps and remove stale state

### Why Windows is strongest today

Windows currently has:

- the most mature real-time backend
- broad active-response support
- the broadest released forensic capture support

### Privilege impact

Administrator rights are important for ETW-backed monitoring and many response actions. Without elevation, Vigil falls back to slower monitoring behavior.

## Linux

### Preferred backend

Linux uses eBPF through `aya` when the system supports it and the required capabilities are present.

The documented Linux real-time attachment point is:

- `tracepoint:sock:inet_sock_set_state`

### Fallback

If eBPF is not available, Vigil falls back to polling of system networking state such as `/proc/net/tcp`.

### Response model

Linux active response relies on platform tools and primitives such as:

- iptables for isolation and IP blocking
- `ss -K` for TCP connection termination
- `SIGSTOP` and `SIGCONT` for suspend and resume
- `/etc/hosts` manipulation for domain blocking

### Privilege impact

Linux capabilities materially change Vigil's power. Without them, real-time detection and containment both degrade.

## macOS

### Current released state

macOS is explicitly a degraded path in current releases.

The project documents:

- DTrace-assisted fallback when available
- polling-only fallback when DTrace is unavailable
- no native Endpoint Security backend yet

### What that means operationally

On macOS:

- absence of evidence should be interpreted more cautiously
- response surface is narrower than on Windows and Linux
- privileged use may require starting the app from an elevated shell

## Shared logic above the backend

Even though collection differs by platform, much of Vigil's logic is shared once an event becomes a `ConnInfo`-style record. That includes:

- process enrichment
- geo and ASN enrichment
- blocklist checks
- file-drop correlation
- reverse DNS
- behavioral baseline processing
- score calculation
- response-rule evaluation
- audit recording

## Practical operator guidance

- On Windows, use elevation when you want Vigil's strongest released behavior.
- On Linux, decide whether to run with capabilities or root before judging coverage.
- On macOS, treat Vigil as useful but currently partial.
- Always check the app's visible backend or privilege state before assuming your visibility is complete.
