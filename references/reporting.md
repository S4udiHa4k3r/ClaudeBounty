# Writing a Report That Gets Paid

The report is the product. Triage teams read many submissions a day; a clear,
reproducible, well-scoped report is validated fast and rewarded well. A great
finding with a poor report often loses to a modest finding with a great report.

## What a strong report contains

1. Title. One line: the vulnerability, the asset, and the impact. For example,
   "Stored XSS in profile bio on app.example.com leads to session theft".
2. Severity and CVSS. Give the vector string and the score, and a one-line
   justification. Match the platform's taxonomy (HackerOne severity, Bugcrowd
   VRT).
3. Affected asset. The exact in-scope host, endpoint, parameter, and any
   account or role needed.
4. Summary. Two or three sentences: what the flaw is and why it matters.
5. Steps to reproduce. Numbered, minimal, and reliable from a clean state.
   Include the exact request. Anyone on the triage team should reproduce it on
   the first try.
6. Proof of impact. Show the consequence, not just that input was accepted.
   Demonstrate impact with the least intrusive evidence possible, and never use
   real victim data.
7. Remediation. A concrete fix: the secure code pattern or configuration. This
   speeds triage and shows depth.
8. References. Link the relevant standard (OWASP WSTG or cheat sheet, CWE).

## Impact: say it precisely

Triagers reward demonstrated impact. State exactly what an attacker achieves
(account takeover, reading other users' data, privilege escalation) and the
conditions required (authenticated or not, user interaction or not). Avoid
inflated claims; overstating impact erodes trust and can get a report closed.

## Severity and CVSS quick guide

Use CVSS v3.1. The vector captures attack vector, complexity, privileges
required, user interaction, scope, and the confidentiality, integrity, and
availability impacts. Keep the justification short and honest. If the platform
uses its own taxonomy, map to it as well.

## Reproduction steps: the part that matters most

- Start from a described clean state (fresh session, specific role).
- One action per step. Include the exact URL, method, headers, and body that
  matter.
- Remove anything not needed to trigger the issue; a shorter reliable repro is
  stronger.
- If a race or timing is involved, say so and give the window.

## Evidence

- Include the minimal request and response that prove the issue.
- A short screen recording or screenshots help for XSS and UI issues.
- Redact your own and any incidental sensitive data.

## Tone and professionalism

- Factual and neutral. No hype, no pressure, no threats about disclosure.
- Follow the program's disclosure policy. Do not publish before it allows.
- Respond promptly to triage questions; a cooperative researcher gets more
  invitations.

## Common reasons reports are rejected

- Out of scope asset or action.
- Not reproducible, or repro depends on unusual preconditions not explained.
- Theoretical issue with no demonstrated impact.
- Duplicate: someone reported it first. Reduce this by going deep on logic and
  chained issues that scanners miss.
- Self-inflicted: the "attack" requires the victim to attack themselves.

See `templates/report-template.md` for a ready structure.
