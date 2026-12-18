# Platforms

A reference to the main bug bounty and CTF platforms: what each is, how it
works, and the first thing to do on it. Always read a program's own scope and
rules before testing; the notes here are general and change over time.

## Bug bounty platforms

### HackerOne
One of the largest coordinated vulnerability disclosure and bug bounty
platforms. Programs publish a policy page with scope, rewards, and rules. You
submit a report, a triage team validates it, and the program decides severity
and bounty. Reputation and signal affect invitations to private programs.
- First steps: create a researcher account, complete your profile, read the
  Hacktivity feed to learn what good reports look like, and start with programs
  that have a wide scope and a clear policy.
- Site: https://www.hackerone.com/

### Bugcrowd
A major crowdsourced security platform similar in shape to HackerOne, with
public and private programs, a submission and triage flow, and a researcher
ranking (the Bugcrowd kudos and priority model).
- First steps: register, read the program brief carefully (scope, targets,
  exclusions), and check the VRT (Vulnerability Rating Taxonomy) to see how
  severity is assigned.
- Site: https://www.bugcrowd.com/

### Intigriti
A European bug bounty platform with public and private programs and a strong
researcher community.
- First steps: register, verify identity as required, and filter for programs
  whose scope matches your strengths.
- Site: https://www.intigriti.com/

### YesWeHack
A European coordinated and bug bounty platform operating globally, with public
and private programs.
- First steps: register, complete the profile, and read each program's scope
  and out-of-scope lists closely.
- Site: https://www.yeswehack.com/

### BugBounty.sa
Saudi Arabia's national bug bounty platform, connecting researchers with
participating Saudi organizations under a coordinated framework. Useful for
researchers in the Kingdom who want local programs and compliance with national
rules.
- First steps: register on the platform, read the participation terms and the
  scope of each program, and follow the national coordinated disclosure rules.
- Note: confirm current onboarding and legal terms on the official site, as
  national programs have their own requirements.

### Working across platforms
- Keep a per-program notes file: scope, rules, assets, what you tested, what you
  found.
- Never test an asset that is not explicitly in scope, even if it belongs to the
  same company.
- Respect rate limits and any ban on automated scanning.

## CTF platforms

### FlagYard
A CTF platform with challenges across categories (web, pwn, reversing, crypto,
forensics). Good for structured practice and events.
- First steps: register, pick a category you want to improve, start with lower
  difficulty, and write a short note on each solve.

### CTFtime
Not a challenge host but the calendar and scoreboard hub for CTF competitions
worldwide, and an archive of event writeups. Use it to find upcoming CTFs and to
study how others solved past challenges.
- Site: https://ctftime.org/

### Hack The Box
Online labs, machines, and challenges for hands-on practice, plus a learning
track (HTB Academy). Deliberately vulnerable by design, so practice is lawful
within the platform.
- First steps: start with the easier retired machines that have community
  writeups, so you can check your reasoning.

### TryHackMe
Guided, beginner-friendly rooms that teach security concepts step by step. A
good on-ramp before open-ended CTFs.

### PortSwigger Web Security Academy
Free, high-quality labs for every major web vulnerability class, maintained by
the makers of Burp Suite. The best place to practice web techniques safely and
to understand the exact mechanics behind each WebMap entry.
- Site: https://portswigger.net/web-security

### Local labs
Run deliberately vulnerable apps on your own machine for unlimited, fully lawful
practice: OWASP Juice Shop, DVWA, WebGoat. Ideal for trying techniques before a
real engagement.

## Choosing where to start
- New to the field: TryHackMe, then PortSwigger Academy, then easy Hack The Box.
- Ready for bounties: pick one platform, one program with a wide scope and a
  clear policy, and go deep rather than wide.
- In Saudi Arabia: BugBounty.sa for local programs, alongside a global platform.
