# Response Rules and Automation

## Purpose

Vigil supports operator-supplied YAML response rules so you can encode local triage and containment policy without changing the application code.

These rules are intentionally limited and reuse the same active-response primitives that the UI already uses. That keeps actions auditable and behaviorally consistent.

## Basic model

- rules are read from a YAML file
- rules are evaluated in order
- first match wins
- rules can dry-run or execute
- trusted processes suppress rule-based automation

## Why Vigil is strict about rule-file trust

The rule file is operator-controlled, but it can change security behavior. Because of that, Vigil verifies it before parsing and records provenance observations about it.

The current code path is explicit that:

- the rules file is operator-managed
- a matching sidecar hash is used for integrity verification
- missing or tampered files are refused rather than silently accepted

## Major rule fields

The released rule model includes fields such as:

- `name`
- `min_score`
- `process_name_contains`
- `remote_contains`
- `require_unsigned`
- `require_pre_login`
- `require_reputation_hit`
- `require_dga`
- `require_recently_dropped`
- `require_long_lived`
- `action`
- `duration`

## Supported actions

Current documented actions:

- `kill_connection`
- `block_remote`
- `block_process`
- `quarantine`

## Duration handling

Some actions support a duration such as:

- `1h`
- `24h`

If the action is temporary, Vigil should reconcile expiry using the same general response machinery as the built-in controls.

## Example

The repository ships this example:

```yaml
rules:
  - name: quarantine_recent_drop
    min_score: 10
    require_recently_dropped: true
    require_unsigned: true
    action: quarantine

  - name: block_known_bad_remote
    min_score: 8
    require_reputation_hit: true
    action: block_remote
    duration: 24h

  - name: kill_dga_prelogin
    min_score: 9
    require_pre_login: true
    require_dga: true
    action: kill_connection

  - name: block_suspicious_powershell
    min_score: 7
    process_name_contains: powershell
    remote_contains: .example
    action: block_process
    duration: 1h
```

## Recommended rollout strategy

1. Start with `response_rules_enabled = true` and `response_rules_dry_run = true`.
2. Review the audit trail.
3. Confirm that the rules match what you would actually have wanted to happen.
4. Move one action family at a time into real execution.

## Auto response versus response rules

Vigil has both:

- built-in auto-response planner settings
- explicit YAML response rules

Use built-in auto response when you want broad, threshold-based automation.

Use response rules when you want narrow, auditable policy like:

- only block known reputation hits for one day
- only quarantine recently dropped unsigned processes above a higher score
- only kill pre-login DGA-like traffic

## Interaction with trusted processes

The rules engine intentionally avoids acting on trusted processes. This is a safety feature, but it also means careless trust-list expansion can suppress automations you expected to fire.

## Failure behavior

If the rules file cannot be verified or parsed, Vigil records the problem and does not silently continue as if the rules were loaded correctly. That is the right failure mode for a local defense tool.

## Safe authoring guidance

- keep rules narrow
- prefer dry-run first
- avoid very broad `process_name_contains` matches for common utilities
- pair powerful actions with higher score thresholds and corroborating requirements
- review audit output after every rule change
