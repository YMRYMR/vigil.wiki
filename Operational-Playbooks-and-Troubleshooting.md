# Operational Playbooks and Troubleshooting

## Playbook: suspicious PowerShell or script-host traffic

Use this when you see PowerShell, `cmd`, WSH, `mshta`, `regsvr32`, or similar tooling making network connections.

1. Open the alert in the Inspector.
2. Review the command line or process context if available through the UI clues and score reasons.
3. Check parentage carefully.
4. If the process should not be communicating, suspend it first if you want to preserve state.
5. Use `Block remote` or `Block process` depending on whether the remote or the executable is the clearer containment target.
6. If multiple suspicious signals stack and the machine looks unsafe, isolate it.

## Playbook: reputation hit on a remote IP

1. Confirm the `REP` context.
2. Check which process is responsible.
3. Decide whether the process itself is expected.
4. If the remote is clearly bad, use a temporary or permanent remote block.
5. Review whether the same executable should also be process-blocked.

## Playbook: pre-login or persistence-style activity

1. Treat pre-login connections seriously, especially when they come from unfamiliar processes.
2. Review autorun, parentage, and path context.
3. If you need time, isolate first.
4. Use audit and logs afterward to capture what was observed before login.

## Playbook: recent file-drop plus connection

1. Investigate the executable path and drop location.
2. Look for suspicious directory fragments such as temp or roaming-profile paths.
3. Check whether signer information is absent or unexpected.
4. If the activity remains suspicious, quarantine is often the cleanest single action.

## Playbook: machine isolation

Before isolating:

- know whether you are on a machine where accidental network loss is costly
- know whether break-glass recovery is enabled
- make sure you understand whether you still need live evidence collection

After isolating:

- review audit records
- confirm isolation state
- investigate the triggering process or processes
- restore networking only after you are comfortable doing so

## Common reasons an action may be unavailable

- the platform does not support that response path in the current release
- the app lacks the required privileges
- the selected row lacks enough process or hostname context
- the PID is unresolved or synthetic

## Common reasons a signal may not appear

- the backend is degraded or fallback-only
- optional enrichment sources are not configured
- reverse DNS is disabled
- the event did not meet the threshold
- the process is in the trusted list and only low-confidence reasons were present

## Troubleshooting macOS expectations

If a macOS build appears quieter than a Windows or Linux deployment, that is not necessarily a bug. Current released macOS monitoring is intentionally a fallback path.

## Troubleshooting Linux privileges

If Linux feels slow or response controls are missing:

- check whether the binary has the required capabilities
- check whether the app is running as root
- verify whether the environment permits eBPF

## Troubleshooting config or integrity warnings

If Vigil warns about:

- changed blocklists
- changed rule files
- missing sidecars
- corrupted artifacts

do not treat that as generic noise. It means either:

- the operator changed something intentionally
- the file is missing or broken
- the project is warning that trusted and untrusted evidence need to be separated

## Troubleshooting updates

If you need strong confidence in a downloaded release:

1. download the manifest and signature from the release
2. run the CLI verification command
3. only then compare the asset you downloaded against the expected release set

## Practical advice for incident use

- keep the machine stable before trying to make it clean
- prefer reversible controls first
- preserve evidence when the alert is high-confidence
- use the audit trail to explain every action later
