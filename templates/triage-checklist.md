# Finding Validation Checklist

Run through this before writing a report. A finding that passes every item is
worth submitting.

## Is it real
- [ ] Reproduced reliably from a clean state (fresh session or stated role).
- [ ] Reproduced at least twice, including after clearing cookies and cache.
- [ ] Not a false positive from a scanner that you have not manually confirmed.
- [ ] Not self-inflicted (does not require the victim to attack themselves).

## Is it in scope
- [ ] The affected asset is explicitly in scope.
- [ ] Every action used to find and prove it is allowed by the rules.
- [ ] No out-of-scope system was touched during testing.

## What is the impact
- [ ] Clear statement of what an attacker gains.
- [ ] Preconditions identified (authentication, role, user interaction).
- [ ] Affected users or data identified.
- [ ] Demonstrated with minimal, non-destructive evidence using test accounts.

## How severe
- [ ] CVSS v3.1 vector and score assigned.
- [ ] Mapped to the platform's severity taxonomy.
- [ ] Severity is honest, not inflated.

## Is it novel
- [ ] Checked the program's known issues and your own prior reports.
- [ ] Considered whether it chains with another issue for higher impact.

## Evidence captured
- [ ] Minimal request and response saved.
- [ ] Screenshots or a short recording where helpful.
- [ ] Incidental sensitive data redacted.

## Ready to write
- [ ] You can explain the root cause in one sentence.
- [ ] You can state the fix in one sentence.
- [ ] You have the matching WebMap entry for remediation and detection.
