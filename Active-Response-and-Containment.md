# Active Response and Containment

## Philosophy

Vigil is designed around explicit, reversible intervention. It is not meant to silently take destructive action behind the operator's back.

The main containment features are there to let the operator stop harm, buy time, and preserve decision space.

## Main response actions

Depending on platform and privilege, Vigil can perform actions such as:

- kill a live TCP connection
- suspend or resume a process
- kill a process
- block a remote IP for `1h`, `24h`, or permanently
- block a process by executable path
- block a domain through hosts-file manipulation
- isolate the machine from the network
- apply a quarantine profile
- restore networking

## What each action is best for

### Kill connection

Best when:

- the urgent problem is a single live network session
- you want to interrupt communication without immediately ending the process

### Suspend process

Best when:

- you want to stop execution while preserving process state
- you may want to resume later after inspection

### Kill process

Best when:

- the process itself is clearly malicious or broken
- preserving its live state is less important than stopping it immediately

### Block remote

Best when:

- a destination is known bad
- you want firewall-level containment that can expire automatically

### Block process

Best when:

- the executable should not communicate at all
- you want a more durable operator control than killing one current socket

### Block domain

Best when:

- the hostname is known and meaningful
- you want to redirect name resolution locally rather than only block one resolved address

### Isolate network

Best when:

- you no longer trust the machine's network behavior
- containment speed matters more than granularity
- you need time for investigation or evidence capture

### Quarantine profile

Quarantine is a bundled response. In the documented Windows flow it can include:

- network isolation
- executable-path blocking when known
- process suspension when possible
- disabling USB storage
- pausing non-Microsoft scheduled tasks

Clear-quarantine attempts to restore what it changed where restoration is supported.

## Safety rails

Vigil intentionally includes response safety features:

- confirmation prompts for destructive actions
- countdowns and unblock controls for temporary blocks
- dry-run mode for response rules and automation
- break-glass recovery for isolation
- audit logging for manual and automatic actions

## Temporary versus permanent controls

Use temporary controls when:

- you are investigating
- you are unsure whether the activity is malicious
- you need a reversible pause rather than a final policy choice

Use permanent controls when:

- you have confirmed a bad remote
- the executable should never talk on this machine
- you have already completed investigation and want a durable local control

## Isolation and break-glass recovery

Vigil treats isolation as serious enough to require automatic recovery planning.

When isolation is active, Vigil:

- keeps heartbeat state
- schedules a watchdog-style recovery mechanism
- restores networking if the heartbeat goes stale beyond the configured timeout

This is meant to reduce operator lockout risk if the app crashes during containment.

## Platform reality

Active response is not identical on every OS.

- Windows and Linux have the most complete released response surfaces.
- Linux uses iptables and related platform tools for many actions.
- macOS currently has a narrower and more fallback-oriented response story.

Read [Platform Backends and Privilege Model](Platform-Backends-and-Privilege-Model) before assuming full equivalence across operating systems.

## Good operator habits

- inspect before killing when time permits
- suspend before kill when preserving state matters
- isolate before broad cleanup when you are not sure how extensive a compromise may be
- prefer temporary blocks during triage
- rely on the audit log after action so you can explain exactly what happened
