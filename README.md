<p align="center">
  <img src="assets/banner.svg" alt="ClaudeBounty" width="100%">
</p>

<p align="center">
  <b>A Claude skill for authorized bug bounty and CTF work.</b><br>
  Scope a program, apply a structured methodology, validate findings, and write reports that get paid - with remediation and detection built in.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skill-BountyForge-6366f1?style=flat-square" alt="skill">
  <img src="https://img.shields.io/badge/scope-authorized%20only-ef4444?style=flat-square" alt="authorized">
  <img src="https://img.shields.io/badge/focus-bounty%20%7C%20CTF%20%7C%20BlueTeam-0ea5e9?style=flat-square" alt="focus">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=flat-square" alt="license"></a>
</p>

---

## What it is

ClaudeBounty turns Claude into a disciplined companion for authorized
offensive-security practice. It guides the full workflow: choose your platform
or program, confirm scope and authorization, run a structured testing
methodology mapped to the OWASP WSTG, validate a finding and score it with CVSS,
then produce a clear, reproducible report that gets triaged fast and paid. It
gives equal weight to the defensive side, pairing every finding with detection
and remediation.

The installable skill is named **BountyForge** (a Claude skill name cannot
contain "claude"). This repository is the home and documentation for it.

## What it is not

It is a methodology and reporting companion, not an automated attack tool. It
works only on authorized targets: your own systems, deliberately vulnerable
labs, or a bug bounty program you are enrolled in, within its rules. It will not
attack systems you are not authorized to test, register accounts for you, or
produce weaponized exploits against live third party systems. See
[references/claude-tools.md](references/claude-tools.md).

## What is inside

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
```

## How it works

When the skill activates, Claude opens with a short intake: which mode (bug
bounty, CTF, report writing, remediation, or self-assessment), which platform or
program, and confirmation that you are authorized. Then it routes to the right
reference and walks the workflow with you, keeping you in scope and teaching the
technique as it goes.

<p align="center">
  <img src="assets/demo-scan.png" alt="Example: an authorized self-assessment conversation" width="85%">
</p>

<p align="center"><i>Illustrative example: an authorized self-assessment of the user's own site, reporting on security headers. Not a scan of any third party.</i></p>

## Platforms covered

Bug bounty: HackerOne, Bugcrowd, Intigriti, YesWeHack, BugBounty.sa.
CTF and practice: FlagYard, CTFtime, Hack The Box, TryHackMe, PortSwigger Web
Security Academy, and local labs (Juice Shop, DVWA, WebGoat).

## Learn by example

- [Solving a CTF web challenge](walkthroughs/ctf-web-example.md)
- [A bug bounty finding from lead to report](walkthroughs/bounty-idor-example.md)

## Install

See [INSTALL.md](INSTALL.md) for exact steps (Claude app and Claude Code).

## Companion project

For the mechanics, detection, and remediation of each vulnerability class this
skill tests for, see the WebMap reference: a defense-focused map of web
vulnerabilities.

## License

[MIT](LICENSE).

## Disclaimer

For authorized security work only. Test only systems you own or have explicit
written permission to assess. Unauthorized testing is illegal in most
jurisdictions. You are responsible for how you use this skill.
