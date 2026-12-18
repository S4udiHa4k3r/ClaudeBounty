# Scope, Authorization, and Ethics

This is the most important reference in the skill. Staying in scope is what
separates a paid researcher from a criminal case. Read the program's own rules
first; this is the general framework.

## Authorization is the gate

Only test what you are explicitly authorized to test:

- A bug bounty program you are enrolled in, within its published scope.
- A CTF or lab you have lawful access to.
- Systems you own.

If you do not have authorization for a target, you do not test it. There is no
"just checking" exception. Unauthorized access to computer systems is a crime in
most jurisdictions, regardless of intent.

## Reading a program's scope

Before any testing, write down:

- In-scope assets: exact domains, apps, IP ranges, APIs.
- Out-of-scope assets: everything else, including look-alike or related hosts.
- Allowed actions and forbidden actions: automated scanning, brute force, DoS,
  social engineering, physical, phishing of staff, testing third-party
  services.
- Rate limits and testing windows.
- Data handling rules: what you may access, and the requirement to stop and
  report rather than exfiltrate.
- Disclosure policy and timelines.

If an asset is not clearly in scope, treat it as out of scope.

## Minimize impact

- Do not degrade or deny service.
- Do not access, copy, or exfiltrate real user data. Prove impact with the
  least intrusive evidence, ideally using your own test accounts.
- Do not pivot deeper than needed to demonstrate the issue.
- Do not modify or destroy data.

## If you find something serious

- Stop escalating once impact is demonstrated.
- Report promptly through the program's channel.
- Do not disclose publicly before the policy permits.
- For critical issues outside a program (for example on your own discovery of a
  third party flaw), follow coordinated disclosure: contact the vendor's
  security channel and give them time to fix.

## Data protection and privacy

- Handle any incidental data as confidential. Redact it in reports.
- Never retain, share, or sell data encountered during testing.
- Respect local data protection law.

## Professional conduct

- Be honest about severity and reproducibility.
- Do not threaten disclosure to pressure a payout.
- Cooperate with triage.

A researcher who is reliably in scope, low impact, and honest gets private
invitations, higher trust, and more income over time. Discipline is the career.
