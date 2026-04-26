# Using Vigil Day to Day

![Current Vigil desktop UI](images/vigil-current.png)

## The main screens

Vigil's day-to-day workflow revolves around four screens:

- Activity
- Alerts
- Inspector
- Settings

The Help tab is a built-in reference, but the first four are where operators spend most of their time.

The screenshot above is representative of the normal operator flow: select a
process-centered row on the left, then use the Inspector on the right to decide
whether to observe, suspend, block, isolate, or preserve evidence.

## Activity

The Activity view shows current and recently seen connections grouped around the local process. This is the best place to build intuition about what "normal" looks like on a given machine.

Use Activity when you want to:

- identify which process is talking to a remote system
- see whether a connection is long-lived or transient
- compare several related connections from the same process
- notice a process with unusual fan-out across many remotes or ports

## Alerts

The Alerts view is for things that crossed the configured threshold or produced a synthetic alert signal. This is where you usually begin triage if Vigil has already decided that something is noteworthy.

An alert does not mean confirmed compromise. It means the event deserves operator attention.

## Inspector

The Inspector is where Vigil becomes useful instead of noisy. When you select an item, the Inspector can show:

- process name and PID
- executable path
- publisher or signing context when available
- parent process context
- local and remote endpoint details
- score reasons
- enrichment context such as country, ASN, reputation, hostname, or timing badges
- active-response controls, depending on platform and privilege

If you are unsure what to do, pause here before acting.

## Settings

Settings are not just cosmetic. They control whether Vigil behaves as a monitor only, a response tool, a forensic collector, or all three.

Common things operators adjust:

- `alert_threshold`
- `poll_interval_secs`
- trusted processes
- autostart
- allowlist-only mode
- response-rule path and dry-run mode
- scheduled lockdown
- process dump and PCAP options
- honeypot decoys
- break-glass settings

## A safe investigation workflow

When an alert appears:

1. Open the alert and read the score reasons first.
2. Check the executable path.
3. Check the parent chain.
4. Check whether the remote endpoint or hostname makes sense for that program.
5. Look for corroborating signals such as recent file drop, DGA-like hostname, reputation hit, beaconing, or pre-login activity.
6. Decide whether to watch, suspend, block, isolate, or preserve evidence.

## When to use each action

- Use `Suspend` when you need to stop execution without immediately destroying process state.
- Use `Kill connection` when the network activity is the urgent part and the process itself may still be worth examining.
- Use `Block remote` when the remote address is the main problem and you want a reversible firewall control.
- Use `Block process` when that executable should not be allowed to talk at all.
- Use `Isolate network` when you are no longer comfortable letting the machine communicate.
- Use `Quarantine` when you want a bundled containment preset rather than one manual step.

## Trusting a process

Vigil allows operators to add a process to the trusted list. This should be done carefully.

Trusted processes skip some of the lower-confidence penalties, such as the generic "unrecognized process" and "unsigned binary" penalties. They do not become invisible. Stronger signals still apply.

Only trust a process when you understand:

- what it is
- where it lives on disk
- why it is expected on this machine
- whether it is likely to keep generating normal traffic

## Using the logs

Vigil writes normal logs and a structured audit trail into the per-user data directory under `logs/`.

Use the logs when you need to:

- explain why an action happened
- verify whether a rule fired in dry-run or real mode
- confirm an integrity warning or quarantine event
- correlate operator actions with alert timing

## Working as a non-specialist

If you are not a security professional, use this simple decision tree:

- If the process is clearly familiar and the destination makes sense, do not panic.
- If the process is unfamiliar but the path looks legitimate, investigate further before acting.
- If the path is suspicious, the parent is suspicious, and the connection looks wrong, contain first and ask questions second.
- If you are stuck, suspend or isolate before choosing a more destructive option.

## Working as an experienced security operator

Treat Vigil as a local, explainable decision aid:

- use its score as triage priority, not as gospel
- use parent/child, path, and publisher context to distinguish admin activity from abuse
- use its audit and integrity features to maintain confidence in operator actions and local evidence
- pay close attention to platform backend quality before making strong assumptions about absence of evidence
