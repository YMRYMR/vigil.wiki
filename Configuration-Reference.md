# Configuration Reference

Vigil stores its main configuration in `vigil.json` inside the per-user Vigil data directory. The file is treated as authoritative after first run, and the application saves it through an integrity-protected path.

This page focuses on the major released settings and what they mean operationally.

## Core monitoring settings

### `poll_interval_secs`

- Default: `5`
- Meaning: how often Vigil performs full polling passes when polling is active or used as fallback

Lower values can make fallback monitoring feel more responsive, but increase system work.

### `alert_threshold`

- Default: `3`
- Meaning: minimum score needed before Vigil surfaces an alert

### `log_all_connections`

- Default: `false`
- Meaning: whether normal, low-score connections are also written instead of only suspicious ones

### `autostart`

- Default: `false` in current config defaults
- Meaning: launch Vigil automatically at login

## Trust and baseline settings

### `trusted_processes`

- Default: a built-in curated list of common Windows services, browsers, collaboration apps, and similar software
- Meaning: lower-confidence penalties are reduced for these processes

Do not treat this as a blanket allowlist.

### `activity_history_cap`

- Default: `2048`
- Sanitized range: `256` to `16384`

### `alerts_history_cap`

- Default: `1024`
- Sanitized range: `128` to `8192`

### `ui_scale`

- Default: `1.0`
- Sanitized range: `0.8` to `1.8`

## Reputation and enrichment

### `geoip_city_db`

- Default: empty
- Meaning: path to the MaxMind GeoLite2 City database

### `geoip_asn_db`

- Default: empty
- Meaning: path to the MaxMind GeoLite2 ASN database

### `allowed_countries`

- Default: empty
- Meaning: countries considered normal for the system's expected traffic

When set, traffic outside the list can add score.

### `blocklist_paths`

- Default: empty
- Meaning: operator-managed plain-text IP or CIDR blocklists

These are integrity-checked and also tracked through the operator provenance registry.
Each listed file must have a matching `.sha256` sidecar or Vigil refuses to load it.

### `fswatch_enabled`

- Default: `true`
- Meaning: whether file-drop correlation is enabled

### `fswatch_window_secs`

- Default: `600`
- Meaning: time window in which a fresh file drop is treated as correlated with later network activity

### `long_lived_secs`

- Default: `3600`
- Meaning: age at which an untrusted connection can be treated as long-lived

### `reverse_dns_enabled`

- Default: `false`
- Meaning: whether Vigil performs reverse DNS lookups

It is off by default because reverse lookups can leak the fact that observation is happening to the OS resolver path.

### `dga_entropy_threshold`

- Default: `3.2`
- Meaning: threshold used for DGA-like hostname heuristics

## Auto-response settings

### `auto_response_enabled`

- Default: `false`

### `auto_response_dry_run`

- Default: `true`

### `auto_kill_connection`
### `auto_block_remote`
### `auto_block_process`
### `auto_isolate_machine`

- Default: `false`
- Meaning: whether those specific automated action types are enabled

### `auto_response_min_score`

- Default: `10`

### `auto_response_cooldown_secs`

- Default: `300`

## Allowlist-only mode

### `allowlist_mode_enabled`

- Default: `false`

### `allowlist_mode_dry_run`

- Default: `true`

### `allowlist_processes`

- Default: empty
- Meaning: explicit operator allowlist used by allowlist-only mode

## Response rules

### `response_rules_enabled`

- Default: `false`

### `response_rules_dry_run`

- Default: `true`

### `response_rules_path`

- Default: empty
- Meaning: path to the YAML rule file

The rule file is operator-managed and must have a matching `.sha256` sidecar or Vigil refuses to load it.

## Scheduled lockdown

### `scheduled_lockdown_enabled`

- Default: `false`

### `scheduled_lockdown_start_hour`

- Default: `23`

### `scheduled_lockdown_start_minute`

- Default: `0`

### `scheduled_lockdown_end_hour`

- Default: `6`

### `scheduled_lockdown_end_minute`

- Default: `0`

These define the routine isolation window when scheduled lockdown is enabled.

## Forensic capture

### `process_dump_on_alert`

- Default: `false`

### `process_dump_min_score`

- Default: `12`

### `process_dump_cooldown_secs`

- Default: `600`

### `process_dump_dir`

- Default: empty
- Meaning: custom directory for process dump output; if empty, use the normal Vigil data directory

### `pcap_on_alert`

- Default: `false`

### `pcap_min_score`

- Default: `12`

### `pcap_duration_secs`

- Default: `15`

### `pcap_cooldown_secs`

- Default: `300`

### `pcap_packet_size_bytes`

- Default: `0`
- Meaning: packet-size setting for capture flow; `0` keeps the project's default behavior

### `pcap_dir`

- Default: empty

## Honeypots

### `honeypot_decoys_enabled`

- Default: `false`

### `honeypot_auto_isolate`

- Default: `false`

### `honeypot_poll_secs`

- Default: `10`

### `honeypot_decoy_names`

- Default examples:
  - `Quarterly Payroll 2026.xlsx`
  - `Passwords-Do-Not-Open.txt`
  - `AWS-Root-Keys.txt`

## Break-glass recovery

### `break_glass_enabled`

- Default: `true`

### `break_glass_timeout_mins`

- Default: `10`

### `break_glass_heartbeat_secs`

- Default: `30`

These values control the safety mechanism for network isolation lockout recovery.

## Other built-in score inputs

The default configuration also carries supporting lists such as:

- `common_ports`
- `malware_ports`
- `suspicious_path_fragments`
- `lolbins`

These are part of Vigil's shipped heuristic model.

## Practical advice

- Keep `auto_response_dry_run` and `response_rules_dry_run` enabled until you understand your environment.
- Start with enrichment before aggressive automation.
- Keep custom forensic output paths on storage you control and monitor.
- Treat changes to `vigil.json` as security-relevant, because the project treats policy state as integrity-protected.
