# Vulnerability Report Template

Copy this and fill each section. Keep it minimal, reproducible, and honest.

---

## Title
<Vulnerability type> in <feature> on <in-scope asset> leading to <impact>

## Severity
- Rating: <Critical | High | Medium | Low | Informational>
- CVSS v3.1: <score> (<vector string>)
- Justification: <one line on why this rating>

## Affected asset
- Host or app: <exact in-scope target>
- Endpoint: <path and method>
- Parameter or feature: <name>
- Account or role required: <none | authenticated | specific role>

## Summary
<Two to three sentences: what the flaw is and why it matters.>

## Steps to reproduce
1. <Start state: fresh session, specific role.>
2. <Action, with exact request if relevant.>
3. <Action.>
4. <Observed result that proves the issue.>

Example request:

```
<method> <url>
<relevant headers>

<body>
```

## Proof of impact
<What the attacker gains, demonstrated with the least intrusive evidence. Use
your own test accounts. Attach screenshots or a short recording. Redact any
incidental sensitive data.>

## Remediation
<Concrete fix: secure code pattern or configuration change. Reference the
relevant WebMap entry and OWASP cheat sheet.>

## Detection
<How a defender could detect exploitation attempts: what to log, what signature
or alert catches this.>

## References
- <OWASP WSTG or cheat sheet link>
- <CWE identifier>
- <Any other relevant reference>

---

Before submitting, check:
- The asset and every action are in scope.
- The steps reproduce from a clean state on the first try.
- Impact is demonstrated, not just asserted, and not overstated.
- No real user data was accessed or included.
- The report follows the program's disclosure policy.
