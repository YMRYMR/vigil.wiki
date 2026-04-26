# Vigil Wiki

<img src="images/vigil-logo.png" alt="Vigil logo" width="139" />

Vigil is a cross-platform endpoint defense tool for Windows, Linux, and macOS. It watches live network and process activity on the local machine, explains why something looks risky, and can take reversible containment actions when the operator decides intervention is warranted.

This wiki is meant to work for two audiences at the same time:

- a practitioner who wants enough detail to understand Vigil's detection model, trust boundaries, platform backends, and containment semantics
- a non-specialist operator who needs clear guidance on installation, safe day-to-day use, and what to do when Vigil raises an alert

![Current Vigil desktop UI](images/vigil-current.png)

The screenshot above shows the current process-first desktop interface: Activity
and Alerts on the left, the selected process and connection context on the
right, and the operator controls surfaced in the same working view.

## Start here

- [Getting Started](Getting-Started) — what Vigil is, what it is not, and the fastest way to become productive
- [Installation and Platform Requirements](Installation-and-Platform-Requirements) — platform-by-platform install, prerequisites, and privilege expectations
- [Using Vigil Day to Day](Using-Vigil-Day-to-Day) — how to read the UI and investigate alerts
- [FAQ and Safe Use](FAQ-and-Safe-Use) — plain-language answers to common questions, with the same boundaries the code enforces

## Core concepts

- [Detection Model, Scoring, and Badges](Detection-Model,-Scoring,-and-Badges) — how Vigil decides that a connection is suspicious
- [Active Response and Containment](Active-Response-and-Containment) — what each intervention action does, when to use it, and how recovery works
- [Configuration Reference](Configuration-Reference) — every major `vigil.json` setting, default, and operational meaning
- [Response Rules and Automation](Response-Rules-and-Automation) — YAML rules, dry-run behavior, cooldowns, and allowlist-only mode

## Trust, evidence, and internals

- [Forensics, Integrity, and Update Trust](Forensics,-Integrity,-and-Update-Trust) — audit trail, manifests, quarantine, protected state, and signed releases
- [Platform Backends and Privilege Model](Platform-Backends-and-Privilege-Model) — ETW, eBPF, DTrace-assisted fallback, and why privilege changes what Vigil can see or do
- [How Vigil Works Internally](How-Vigil-Works-Internally) — architecture, data flow, enrichment pipeline, and where detections come from
- [Command Line, Service Mode, and Data Paths](Command-Line,-Service-Mode,-and-Data-Paths) — operational flags, service install/remove, break-glass recovery, and local-state layout

## Operations and project context

- [Operational Playbooks and Troubleshooting](Operational-Playbooks-and-Troubleshooting) — common investigation and containment workflows
- [Development, Security, and Roadmap](Development,-Security,-and-Roadmap) — contributor workflow, supported versions, vulnerability reporting, and planned work

## What Vigil is for

Vigil is designed for local machine protection first. Its strongest use cases are:

- spotting suspicious outbound activity quickly
- tying a network event back to the local process, parentage, and executable context
- giving the operator reversible containment controls instead of forcing irreversible actions
- preserving an auditable trail of what was seen and what was done

Vigil is not a cloud EDR platform today. It does not provide a hosted fleet console in the current open-source release, and the current macOS implementation is intentionally described as a fallback path rather than full parity with Windows and Linux.

## Current feature scope at a glance

- Real-time Windows monitoring through ETW
- Near-real-time Linux monitoring through eBPF when capabilities are present, with polling fallback
- macOS fallback monitoring through DTrace-assisted polling when available, then polling-only when not
- Multi-signal scoring, reputation enrichment, and passive persistence-style signals
- Manual and rule-driven containment actions with audit logging
- Windows-focused forensic capture for high-confidence alerts
- Protected policy state, integrity scans, operator-file provenance tracking, and signed update manifests

## Recommended reading order

If you are new to Vigil:

1. [Getting Started](Getting-Started)
2. [Installation and Platform Requirements](Installation-and-Platform-Requirements)
3. [Using Vigil Day to Day](Using-Vigil-Day-to-Day)
4. [Operational Playbooks and Troubleshooting](Operational-Playbooks-and-Troubleshooting)

If you already know security tooling and want the engineering model:

1. [How Vigil Works Internally](How-Vigil-Works-Internally)
2. [Platform Backends and Privilege Model](Platform-Backends-and-Privilege-Model)
3. [Detection Model, Scoring, and Badges](Detection-Model,-Scoring,-and-Badges)
4. [Forensics, Integrity, and Update Trust](Forensics,-Integrity,-and-Update-Trust)
