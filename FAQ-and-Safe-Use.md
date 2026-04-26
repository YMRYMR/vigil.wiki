# FAQ and Safe Use

This page is intentionally written for mixed audiences. It aims to answer the
questions a careful non-specialist asks first, without watering down the
answers that an experienced security operator expects.

## Does an alert mean I am definitely hacked?

No.

Vigil is an explainable local defense tool, not an oracle. A high score means
"this deserves attention and may justify containment," not "malware proven."

The right workflow is:

1. read the score reasons
2. inspect the process path and parent
3. check whether the remote destination makes sense
4. contain when the activity is clearly wrong, clearly risky, or too uncertain
   to leave running

## Can I use Vigil safely without being a security expert?

Yes, if you stay conservative.

The safest simple rule is:

- look first
- suspend or isolate when unsure
- use destructive actions only when the activity is clearly not acceptable

You do not need to understand every internal heuristic to use the main screens
responsibly.

## What is the safest first action when I am unsure?

Usually one of these:

- `Suspend process` if you want to preserve process state
- `Kill connection` if the network session is the immediate concern
- `Isolate machine` if you no longer trust the host to stay online safely

Those choices preserve decision space better than rushing directly into broad
cleanup.

## What should make me worry most?

Pay particular attention when several of these stack together:

- suspicious process path
- suspicious parent chain
- script host or LoLBin making network connections
- reputation hit
- pre-login activity
- recent file drop followed by a connection
- DGA-like hostname
- repeated beaconing pattern

Any one signal can be noisy. Several independent signals together are much more
meaningful.

## What should make me less worried?

You should be calmer when:

- the process is familiar and expected on this machine
- the executable path is legitimate
- the parent chain is ordinary
- the remote destination matches the program's normal purpose
- no stronger corroborating signals are present

That does not mean "ignore it forever." It means "investigate proportionally."

## Can Vigil block things automatically?

Yes, but the project is intentionally conservative about that.

Vigil supports:

- built-in auto-response settings
- operator-authored YAML response rules

Dry-run mode exists so you can see what would have happened before letting the
tool take real containment actions.

## Is automatic response on by default?

No. Vigil defaults toward operator review rather than silent enforcement.

That is a trust choice, not a missing feature.

## Can I trust the score alone?

No.

Treat the score as:

- a triage priority
- a summary of stacked reasons
- a hint that you should read the surrounding context

Do not treat it as a replacement for path, parent, user intent, or platform
visibility quality.

## Why does Vigil care so much about process path and parentage?

Because network activity without process context is often not enough to make a
good decision.

Operators usually need to know:

- what program is speaking
- where it came from on disk
- what launched it
- whether it should be present at all

That is why Vigil is process-first rather than just socket-first.

## Why can the same machine look different on different operating systems?

Because Vigil's backend depth is not identical everywhere.

- Windows currently has the strongest released collection and response path.
- Linux is strong when capabilities or root are available.
- macOS is currently a fallback-oriented implementation and should be treated as
  partial visibility.

Absence of alerts on macOS should be interpreted more cautiously than absence
of alerts on a well-privileged Windows or Linux deployment.

## Why are some controls missing or greyed out?

Usually because one of these is true:

- the current platform does not support that action fully
- the app lacks the privileges needed for it
- the selected event does not have enough resolved context
- the event is synthetic or no live process is available

This is normal. Vigil avoids pretending an action is safe or possible when it
is not.

## Why does Vigil insist on `.sha256` sidecars for some files?

Because operator-managed inputs like blocklists and response-rule YAML files can
change security behavior.

The sidecar requirement makes Vigil fail closed instead of quietly loading a
missing or tampered input.

At the same time, Vigil records first-seen and changed hashes so intentional
local edits remain visible instead of being misclassified as corruption.

## What does "integrity quarantine" mean?

It means Vigil found a problem with a Vigil-owned forensic artifact set and
moved it out of the trusted evidence area.

That is a safety feature. It prevents corrupted or tampered evidence from
remaining mixed with trusted artifacts.

## Is a trusted process fully exempt from detection?

No.

Trusted processes skip some lower-confidence penalties, but strong signals
still apply. The trust list is a noise-reduction mechanism, not a blindfold.

## When should I enable forensics?

Enable it when:

- you have enough disk space
- you have a plan for reviewing or preserving dumps and captures
- you care about evidentiary follow-up for high-confidence alerts

Leave it off if you only want lightweight monitoring and containment.

## When should I use allowlist-only mode?

Use it carefully and deliberately.

It is a restrictive posture intended for tightly controlled environments, not a
casual default for general-purpose developer or personal workstations.

Start with dry-run. Review what would be blocked. Only then decide whether to
move into real enforcement.

## How should a non-specialist interpret Vigil in one sentence?

Vigil helps you see which program is talking to the network, why that behavior
looks normal or suspicious, and how to stop it in a reversible way when needed.

## How should an experienced defender interpret Vigil in one sentence?

Vigil is a local, explainable, process-centric workstation defense tool with
conservative enrichment, reversible containment, and integrity-aware local
state handling.
