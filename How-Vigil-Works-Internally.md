# How Vigil Works Internally

## High-level architecture

At a high level, Vigil looks like this:

1. collect raw connection events
2. resolve process and platform context
3. enrich with optional local data sources
4. score the resulting record
5. display it in the UI and optionally react
6. record actions and integrity outcomes in logs and audit data

The point of the architecture is not just detection. It is operator explanation.

## Main application shape

The project is a Rust application using:

- `tokio` for async and background task orchestration
- `egui` and `eframe` for the desktop UI
- platform-specific crates such as `windows` on Windows and `aya` on Linux

The main binary lives at `src/main.rs`.

## Monitor pipeline

The monitor module starts the backend collection path and then feeds an enrichment pipeline.

The monitor code shows shared integration with:

- ETW on Windows
- eBPF on Linux
- polling on all platforms as fallback or support path

Once a raw connection arrives, Vigil can add:

- process details
- parent and service context
- beaconing analysis
- GeoIP and ASN enrichment
- blocklist matches
- file-drop recency
- reverse DNS data
- long-lived connection state
- behavioral baseline state
- detection-depth heuristics
- tamper or visibility context

## Event transport

The monitor broadcasts events over a `tokio::sync::broadcast` channel so multiple receivers can subscribe.

This is a sensible fit for:

- UI consumers
- background analysis
- notification paths

## Configuration and persistence

Configuration is loaded from `vigil.json` in the per-user data directory. On first run, defaults are seeded. After that, the saved file is treated as authoritative.

That configuration path is not plain best-effort persistence. It is wrapped in policy-integrity handling.

## Why the architecture is conservative

Vigil repeatedly prefers:

- explicit fallbacks instead of pretending a backend is present
- readable reasons instead of opaque scoring
- reversible controls instead of silent destructive automation
- operator-visible integrity failures instead of silent recovery

That design choice is visible throughout the codebase and docs.

## UI philosophy

The UI is process-first rather than socket-first. This matters because operators usually reason about:

- which program is doing something
- where it lives
- who launched it
- whether it should be present

The connection list is important, but the process context is what makes decisions possible.

## Audit and evidence path

Manual actions, rule-based actions, integrity results, and forensic operations flow into the audit system. This gives Vigil a local memory of:

- what it saw
- what it did
- what failed
- why recovery or quarantine happened

## Update trust path

The update verification code uses an embedded Ed25519 public key to validate signed release manifests. This is separate from ordinary GitHub download trust and gives the application a project-controlled trust anchor for release metadata.

## What is intentionally not over-claimed

The code and docs are careful about not claiming:

- full macOS parity
- automatic certainty about maliciousness
- invulnerability of local state without the integrity checks being part of the story

That is a strength, not a weakness. For a security tool, honest boundaries are part of correctness.
