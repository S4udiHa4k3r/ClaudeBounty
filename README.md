<p align="center">
  <img src="assets/banner.svg" alt="ClaudeBounty" width="100%">
</p>

<h1 align="center">ClaudeBounty</h1>

<p align="center">
  <b>A Claude skill that turns bug bounty and CTF work into a disciplined, repeatable craft.</b><br>
  Scope a program, think like a tester, validate findings, and write reports that get paid - with detection and remediation built into every step.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skill-BountyForge-6366f1?style=for-the-badge" alt="skill">
  <img src="https://img.shields.io/badge/scope-authorized%20only-ef4444?style=for-the-badge" alt="authorized">
  <img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="license">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/bug%20bounty-HackerOne%20%7C%20Bugcrowd%20%7C%20Intigriti%20%7C%20YesWeHack%20%7C%20BugBounty.sa-0ea5e9?style=flat-square" alt="platforms">
  <img src="https://img.shields.io/badge/CTF-FlagYard%20%7C%20HTB%20%7C%20TryHackMe%20%7C%20PortSwigger-f59e0b?style=flat-square" alt="ctf">
  <img src="https://img.shields.io/badge/sides-Red%20%2B%20Blue-a855f7?style=flat-square" alt="sides">
</p>

---

## Table of contents

- [Overview](#overview)
- [Why ClaudeBounty](#why-claudebounty)
- [Features](#features)
- [How it works](#how-it-works)
- [See it in action](#see-it-in-action)
- [Repository layout](#repository-layout)
- [Quick start](#quick-start)
- [Platforms covered](#platforms-covered)
- [Learn by example](#learn-by-example)
- [The defensive edge](#the-defensive-edge)
- [Roadmap](#roadmap)
- [Author](#author)
- [License](#license)
- [Disclaimer](#disclaimer)

## Overview

ClaudeBounty is a Claude skill for authorized offensive-security practice. It
takes the vague impulse to "go find a bug" and replaces it with a professional
workflow: confirm scope and authorization, enumerate the authorized attack
surface, test methodically by vulnerability class, validate and score what you
find, and write a report that a triage team can reproduce on the first try. Then
it closes the loop with the fix and a detection idea, because the researchers who
earn the most are the ones who can find, prove, fix, and detect.

The installable skill is named **BountyForge** (a Claude skill name cannot
contain "claude"). This repository is its home and documentation.

## Why ClaudeBounty

Most people lose bounties not because they cannot find bugs, but because they
drift out of scope, cannot reproduce what they saw, or write a report that gets
closed as "not enough information." ClaudeBounty is built around the parts that
actually decide whether you get paid:

- Discipline over spray. One target, deep, in scope, documented.
- Validation before writing. A finding you fully understand beats ten maybes.
- Reports that triage fast. Clear title, honest severity, minimal reliable
  reproduction, demonstrated impact, concrete fix.
- A defensive mirror. Every finding ships with remediation and detection, which
  speeds triage and opens a second income stream.

It is a methodology and reporting companion, not an automated attack tool. It
works only on authorized targets and refuses anything else.

## Features

- Guided intake that routes every session: mode, platform, and authorization in
  one step.
- A structured testing methodology mapped to the OWASP Web Security Testing
  Guide.
- An attacker-mindset reference: how to think, and the probing patterns that
  find non-duplicate, high-value bugs.
- A platform guide for the major bug bounty and CTF sites, including BugBounty.sa.
- A CTF playbook across web, cryptography, forensics, reverse engineering, pwn,
  and OSINT.
- A professional report template, a validation checklist, and an authorized
  recon checklist.
- An authorized self-assessment workflow for your own site, non-destructive by
  design.
- Two full walkthroughs: a CTF web solve and an authorized bounty finding from
  lead to paid report.
- Clear limits: what Claude will and will not do, stated up front.
- Pairs with the WebMap reference for the mechanics, detection, and remediation
  of every vulnerability class.

## How it works

When the skill activates, Claude runs a short intake, confirms you are
authorized, and then walks the workflow with you, teaching the technique as it
goes.

```mermaid
flowchart LR
    A[Intake and authorization] --> B[Scope and rules]
    B --> C[Recon in scope]
    C --> D[Test by vulnerability class]
    D --> E[Validate and score]
    E --> F[Report that gets paid]
    F --> G[Remediate and detect]
    G -->|next lead| C
```

Each stage has a reference or template behind it, so the guidance is concrete at
every step rather than generic advice.

## See it in action

<p align="center">
  <img src="assets/demo-scan.png" alt="An authorized self-assessment conversation" width="88%">
</p>

<p align="center"><i>Illustrative example: an authorized, non-destructive self-assessment of the user's own site, reporting on security headers. Not a scan of any third party.</i></p>

## Repository layout

```
ClaudeBounty/
  SKILL.md                         the skill: intake and workflow
  references/
    platforms.md                   bug bounty and CTF platforms, how they work
    scope-and-ethics.md            authorization, scope, responsible disclosure
    methodology.md                 structured authorized-testing method (WSTG)
    mindset-and-techniques.md      how to think, and recurring probing patterns
    reporting.md                   writing a report that gets paid (plus CVSS)
    ctf-playbook.md                CTF by category: web, crypto, forensics, rev, pwn, OSINT
    self-assessment.md             authorized, non-destructive check of your own site
    claude-tools.md                how Claude helps, and its firm limits
    blueteam-income.md             earning on the defensive side
  templates/
    report-template.md             ready report structure
    triage-checklist.md            validate a finding before writing
    recon-checklist.md             authorized recon, in scope
  walkthroughs/
    ctf-web-example.md             a CTF web solve, narrated end to end
    bounty-idor-example.md         an authorized bounty finding, lead to report
  assets/                          logo, banner, demo image
  INSTALL.md                       exact install steps
  LICENSE
```

## Quick start

1. Install the skill. See [INSTALL.md](INSTALL.md) for the Claude app and Claude
   Code paths.
2. Start a session with a real intent, for example:
   - "Help me scope a HackerOne program and plan my testing."
   - "I own example.com - run an authorized self-assessment of its headers."
   - "Turn this IDOR finding into a professional report."
3. Answer the intake (mode, platform, authorization) and follow the workflow.

## Platforms covered

| Bug bounty | CTF and practice |
| --- | --- |
| HackerOne | FlagYard |
| Bugcrowd | CTFtime |
| Intigriti | Hack The Box |
| YesWeHack | TryHackMe |
| BugBounty.sa | PortSwigger Web Security Academy |
|  | Local labs: Juice Shop, DVWA, WebGoat |

## Learn by example

- [Solving a CTF web challenge](walkthroughs/ctf-web-example.md) - from the first
  observation to the flag, with the reasoning spelled out.
- [A bug bounty finding from lead to report](walkthroughs/bounty-idor-example.md)
  - an authorized IDOR, proven with your own test accounts, written up to pay.

## The defensive edge

ClaudeBounty treats offense and defense as one skill. Every finding comes with a
fix and a detection idea, which makes reports stronger and triage faster, and
turns the same knowledge into billable defensive work: remediation, secure code
review, detection engineering, hardening, and continuous scanning of assets you
own. See [references/blueteam-income.md](references/blueteam-income.md).

## Roadmap

- More worked walkthroughs across categories (SSRF, access control, logic flaws).
- A per-platform report-format helper.
- A growing library of detection ideas mapped to each vulnerability class.
- Deeper integration with the WebMap vulnerability reference.

Contributions and suggestions are welcome.

## Author

Created and maintained by **S4udiHa4k3r**.
GitHub: [@S4udiHa4k3r](https://github.com/S4udiHa4k3r) - Website: [1337te4m.online](https://1337te4m.online)

Part of a wider security toolkit that includes WebMap (a defense-focused map of
web vulnerabilities) and ClaudeX (a community skills pack for Claude).

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 S4udiHa4k3r.

## Disclaimer

For authorized security work only. Test only systems you own or have explicit
written permission to assess. Unauthorized access to or testing of computer
systems is illegal in most jurisdictions. ClaudeBounty is a methodology and
reporting companion, not an automated attack tool, and you are responsible for
how you use it.
