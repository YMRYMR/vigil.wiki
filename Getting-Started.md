# Getting Started

## What Vigil does

Vigil watches the local machine's network activity and tries to answer four questions:

1. Which process is responsible for this connection or alert?
2. Why does it look normal, unusual, or suspicious?
3. Does the operator need to intervene?
4. If the operator does intervene, what happened and where is the record?

That means Vigil is both a monitoring tool and a controlled response tool. It does not just list sockets. It enriches them with process, path, parent, publisher, reputation, timing, and persistence context, then makes that context visible in the UI.

![Current Vigil desktop UI](images/vigil-current.png)

If you are reading this for the first time, that screenshot is a useful mental
anchor: Vigil is meant to help you investigate from one place instead of
jumping between a socket list, a process explorer, and a firewall tool.

## What Vigil does not promise

Vigil does not claim that every alert is a confirmed compromise. The project is explicit about using explainable heuristics rather than opaque certainty. A high score means "investigate and possibly contain," not "malware proven."

It also does not currently provide:

- full macOS parity with Windows and Linux
- a hosted fleet-management console in the open-source release
- automatic vulnerability triage from public advisory feeds yet

## The shortest path to usefulness

If you want value quickly:

1. Install Vigil from the latest GitHub release for your operating system.
2. Launch it and, on Windows or Linux, elevate it when you need deeper visibility or active response.
3. Let it run long enough to see normal activity from your own machine.
4. Open the Activity view and learn which processes are normally noisy.
5. Review the Alerts view for anything above the default threshold of `3`.
6. Use the Inspector before taking action so you understand the process path, parent, remote endpoint, and score reasons.

## The main mental model

Think of Vigil as a local operator console with four layers:

- collection: gather network and process events
- enrichment: add context such as executable path, signer, country, ASN, blocklist hits, file-drop timing, and hostname features
- scoring: combine multiple weak or strong signals into a readable risk score
- response: let the operator kill, suspend, block, isolate, or gather evidence in an auditable way

## When to trust Vigil most

Vigil is strongest when:

- a process is network-active and can be tied to a real executable
- multiple independent signals stack together
- the operator can compare the event against their knowledge of the machine
- containment needs to be reversible and well logged

## When to be more cautious

Be more cautious when:

- the platform backend is degraded, especially on macOS
- the app is not elevated and therefore has reduced visibility or response capability
- the signal depends on optional enrichment you have not configured yet, such as GeoLite2 or blocklists
- the system is running unusual developer, lab, or malware-analysis workflows that legitimately resemble attacker behavior

## Suggested first-run checklist

- Confirm which backend Vigil is using on your platform.
- Check whether the app is running with the privileges you expect.
- Open Settings and confirm the alert threshold, autostart choice, and trusted-process defaults.
- Decide whether you want to configure GeoLite2, blocklists, response rules, or forensic capture.
- Read [Using Vigil Day to Day](Using-Vigil-Day-to-Day) before using any destructive action.

## If you are a non-specialist

You do not need to understand every heuristic to use Vigil safely. The simplest safe pattern is:

- look at the score and the reasons
- inspect the process path and parent
- check whether you intentionally ran that program
- contain only when the activity is clearly wrong or clearly risky

If you are unsure, suspend or isolate before using more destructive controls.
