# Detection Model, Scoring, and Badges

## Design goal

Vigil is intentionally explainable. Its scoring system is based on visible, additive reasons rather than a black-box model. The operator should be able to answer "Why did this score become high?" by reading the reasons and inspecting the process context.

## Default threshold

The default alert threshold is `3`.

That means a single weak signal may be enough to surface something worth looking at, while stronger stacked signals push an item much higher.

## Core score bands

The current released logic groups signals roughly like this:

- `+5`: strong, high-risk indicators such as known malware or C2 ports
- `+4`: LoLBins or system/script binaries making suspicious network activity
- `+3`: suspicious-but-still-contextual indicators such as suspicious parentage, suspicious location, reputation hit, recent file drop, or beaconing
- `+2`: medium-confidence indicators such as unsigned binary, DNS tunneling signal, pre-login activity, unexpected country, long-lived connection, DGA-like hostname, or mature baseline drift
- `+1`: lighter indicators such as unusual destination ports for untrusted processes

## Current documented score reasons

The project documents these representative signals in released builds:

- known malware or C2 port
- LoLBin making a network connection
- no executable path found
- suspicious directory
- suspicious parent process
- beaconing pattern
- IP reputation hit from configured blocklists
- recently dropped executable or script now making a connection
- unrecognized process
- unsigned binary
- DNS tunneling pattern
- connection observed before login
- unexpected country when `allowed_countries` is configured
- long-lived connection from an untrusted process
- DGA-like hostname based on Shannon entropy
- unusual destination port

## Why trusted processes are not ignored

Trusted processes suppress some low-confidence noise, but they do not make a process exempt from detection. For example, a trusted application dialing a known C2 port should still be surfaced.

That is deliberate. Trust in Vigil means "reduce routine noise," not "blind yourself."

## Phase 12 depth signals

The project's later detection-depth work adds more nuanced but still explainable signals, including:

- behavioral baselines for previously seen remotes, ports, and countries
- script-host inspection for PowerShell, cmd, WSH, mshta, regsvr32, rundll32, and related abuse patterns
- signed-but-malicious corroboration instead of naive signer trust
- ATT&CK-style tagging for operator orientation
- TLS ClientHello extraction and reuse when packet capture exists
- visibility or tamper blind-spot heuristics

These are intended to improve operator confidence without turning Vigil into a black box.

## Passive and synthetic signals

Not everything in Vigil depends on an ordinary live socket event. The project also surfaces passive or synthetic signals such as:

- registry autorun changes
- honeypot decoy touches
- pre-login activity
- startup integrity findings

These matter because a workstation defender often needs to notice persistence and tamper indicators, not just active outbound traffic.

## Reputation and telemetry enrichments

Several score paths depend on optional local enrichment:

- GeoLite2 databases for country and ASN
- operator-supplied IP blocklists
- reverse DNS for hostname-based analysis
- file-drop correlation

If those sources are not configured, Vigil still works, but some score reasons and badges simply will not be available.

## Common badges and what they mean

The exact badge set can evolve, but the released docs and help text describe badges such as:

- `REP`: reputation hit from a configured blocklist
- `DRP`: recent file-drop correlation
- `LL`: long-lived connection
- `DGA`: hostname looks machine-generated
- `PL`: observed before login
- `SCR`: script-host-related or script-chain detection depth context
- `BASE`: behavioral-baseline drift or novelty context

Treat badges as shorthand for why an item deserves closer review.

## How to read a score correctly

A score is most useful when read as:

- severity hint
- investigation priority
- summary of how many independent suspicious things are happening at once

A score is least useful when read as:

- proof of maliciousness
- an instruction to always kill the process immediately
- a substitute for process path, parent, or environment context

## Practical interpretation examples

### Example 1: familiar browser, low score

If a browser process connects to a common web port and nothing else looks unusual, the score should stay low or zero. That is normal.

### Example 2: PowerShell with network activity

If PowerShell makes a new outbound connection, especially with suspicious parentage or a suspicious path, multiple reasons can stack quickly. That combination is much more meaningful than any single signal by itself.

### Example 3: pre-login activity plus odd remote

A connection observed before login, headed somewhere unexpected, from an untrusted process is more concerning than the same connection after a user session is active.

## Tuning advice

- Raise the threshold if you need less noise in a stable environment.
- Lower the threshold only if you are willing to triage more aggressively.
- Build context first by watching Activity for a while before making large trust-list changes.
- Prefer enrichment and response rules over indiscriminate trust-list expansion.
