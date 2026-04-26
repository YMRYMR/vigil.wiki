# Development, Security, and Roadmap

## Contributor workflow

The project documents a conventional pull-request workflow:

1. open an issue first for non-trivial changes
2. create a feature branch
3. run formatting, linting, testing, and build checks
4. add tests for changed logic
5. update the roadmap when a backlog item is completed

The contributor documentation is clear that code touching detection logic should also carry tests.

## Main engineering standards

The contribution guidance emphasizes:

- `cargo fmt`
- `cargo clippy -- -D warnings`
- `cargo test`
- avoiding unnecessary `unsafe`
- meaningful fallbacks for platform-specific code
- `tracing` rather than casual `println!` logging in non-test code

## Supported version policy

The security policy states that the latest released version is the supported version. In practice, that means operators should update before reporting most issues unless the issue is known to affect an older release specifically.

## Security reporting

The project asks for private disclosure of vulnerabilities through GitHub Security Advisories when possible, and otherwise through the documented security contact email.

Public issues should not be used for active vulnerability disclosure before a fix or mitigation exists.

## Current dependency surface

The dependency inventory groups the codebase into several categories:

- async runtime and app shell
- serialization, logging, and time
- process, network, and detection data
- cryptography and integrity
- autostart, tray, and platform UI
- platform-specific monitoring

This is useful context for both contributors and auditors because Vigil is not just a UI app. It has privileged and security-sensitive code paths.

## Roadmap state

The roadmap shows completed open-source phases through:

- core monitoring
- ETW real-time detection
- GUI
- logging
- release automation
- enhanced detection
- reputation enrichment
- active response
- detection depth
- optimization
- hardening
- file integrity and anti-tamper

The next open backlog phases documented in the roadmap are:

- public vulnerability intelligence and advisory feeds
- protocol expansion
- cross-platform detection parity

Later phases describe PRO-hosted and business-oriented work such as:

- fleet console
- MSP multi-tenancy
- managed threat-intel feed
- compliance reporting
- identity context
- playbook builder and SaaS-session visibility

## How to read the roadmap correctly

The roadmap is not just a wish list. It is also a statement of current boundaries:

- features marked complete are part of the shipped story
- backlog features should not be described as already available
- cross-platform parity is still unfinished
- hosted multi-endpoint management is still future work

## Why the trust model matters for contributors

Because Vigil is a security tool, contributors should understand that changes to:

- monitoring backends
- response logic
- policy loading
- audit behavior
- integrity and update paths

have a higher bar than ordinary UI polish. Small changes in those areas can alter real operator trust.

## Good first improvement areas

For contributors who want safer entry points:

- documentation improvements
- tests around scoring or config round-trip logic
- UI polish that does not weaken trust signals
- platform-specific fallback clarity

## Areas that need extra care

- release and signing workflows
- policy integrity handling
- forensic artifact provenance
- containment semantics
- privileged platform backends
