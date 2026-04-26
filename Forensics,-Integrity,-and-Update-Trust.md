# Forensics, Integrity, and Update Trust

## Why this matters

If a security tool cannot protect its own policy, explain where evidence came from, or help an operator verify updates, it creates as much uncertainty as it removes.

Vigil's later phases focus heavily on this problem.

## Audit trail

Vigil writes an audit stream as JSON Lines in `logs/vigil-audit.jsonl` under the Vigil data directory.

The audit trail is used to record things like:

- manual response actions
- automatic response actions
- rule dry-runs and rule failures
- break-glass lifecycle events
- honeypot touches
- integrity scan outcomes
- quarantine actions
- forensic capture metadata

The released documentation also describes audit chaining and startup verification so log tampering becomes visible.

## Protected policy state

The authoritative `vigil.json` policy file is not treated as an ordinary unchecked text file. The project documents:

- local integrity signatures
- signed backup or last-known-good restore behavior
- restoration when tampering is detected
- privilege-gated policy edits for sensitive settings

That means Vigil tries to fail closed for its own policy state rather than silently accepting changes.

## Operator-managed files versus Vigil-owned files

This is an important distinction.

### Operator-managed files

Examples:

- blocklists
- response-rule YAML

These are expected to change because the operator may edit them. Vigil therefore:

- can verify sidecar hashes for exact-match integrity
- records first-seen and changed hashes in a protected provenance registry
- treats intentional edits as something to surface, not automatically as corruption

### Vigil-owned files

Examples:

- generated state
- protected internal metadata
- forensic artifact manifests and related files

These are expected to remain consistent unless corruption or tampering occurs. Vigil treats them more strictly.

## Integrity quarantine

For Vigil-owned artifacts, the project includes a quarantine helper that moves corrupted or untrusted files under:

`quarantine/integrity/`

inside the Vigil data directory.

This is intentionally limited to Vigil-generated files, not operator-managed files. The idea is to stop mixing untrusted artifacts with trusted evidence.

## Forensic capture

On Windows today, Vigil can capture:

- process memory dumps
- short packet captures
- TLS sidecar metadata
- provenance manifests with SHA-256 and alert context

These are controlled by settings such as:

- `process_dump_on_alert`
- `process_dump_min_score`
- `pcap_on_alert`
- `pcap_min_score`

Forensic capture is optional and off by default.

## TLS sidecars and manifests

When packet capture exists, Phase 12 work allows Vigil to derive TLS ClientHello metadata such as SNI and JA3-related tuple information into sidecar data that can be reused later for matching context.

The broader trust model is that artifacts should be explainable, checksummed, and attributable.

## Startup integrity scan

At startup, Vigil checks:

- protected policy state
- operator-managed configured inputs
- forensic artifact manifests and related evidence

The intended operator-visible outcomes are:

- warnings for changed or newly seen operator-managed files
- failures for unreadable or tampered protected inputs
- quarantine for corrupted Vigil-owned artifact sets

## Signed updates

Vigil publishes a signed update manifest with each release. The current code shows:

- schema version `1`
- channel `stable`
- tag and version fields that must match
- per-asset SHA-256 digests
- Ed25519 signature verification with an embedded public key

The CLI can verify a manifest offline:

```bash
vigil --verify-update-manifest MANIFEST.json MANIFEST.json.sig
```

## Why the update model is useful

This gives operators a local trust anchor for release metadata. Instead of trusting download naming alone, they can verify:

- the manifest parses correctly
- the schema and channel match expectations
- the tag and version agree
- the signature verifies under the embedded public key

## Practical operator advice

- keep the Vigil data directory backed up if you rely on local evidence
- review integrity warnings instead of ignoring them as noise
- distinguish changed operator files from corrupted Vigil-owned files
- verify release manifests for sensitive environments or staged rollout paths
