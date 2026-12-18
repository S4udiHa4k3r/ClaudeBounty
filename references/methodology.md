# Authorized Testing Methodology

A repeatable method for assessing an in-scope web target. The aim is to
determine whether the application is vulnerable and to capture clean evidence,
never to cause damage. This mirrors the OWASP Web Security Testing Guide (WSTG)
and keeps you organized and in scope.

Use this only on targets you are authorized to test. Recheck the program's rules
on active scanning, rate limits, and forbidden actions before each stage.

## 1. Information gathering

- Identify in-scope domains and subdomains. Prefer passive sources first
  (certificate transparency, public DNS data) before any active enumeration.
- Fingerprint the technology stack (server, framework, CMS, libraries) to focus
  on relevant issue classes.
- Map the application: pages, endpoints, parameters, APIs, authentication and
  session flows, roles, and state-changing actions.
- Note anything unusual: debug endpoints, verbose errors, exposed files, old
  hosts. These are frequent sources of findings.

## 2. Configuration and deployment review

- Check for security misconfiguration: default pages, directory listing,
  exposed admin interfaces, verbose errors, missing security headers.
- Review TLS configuration (protocols, ciphers, certificate).
- Look for exposed secrets in client-side code, comments, and public
  repositories tied to the target.

## 3. Authentication and session testing

- Test the login flow for rate limiting and lockout, user enumeration, and
  weak password policy.
- Review session handling: cookie flags, session rotation on login, logout
  behavior, token expiry.
- For token-based auth, review JWT handling (algorithm, signature, expiry).
- See the WebMap entries for broken authentication, session management, and JWT.

## 4. Authorization testing

- Test object-level authorization (IDOR): can one user reach another user's
  objects by changing an identifier.
- Test function-level authorization: can a low-privilege user reach
  admin-only actions by calling the endpoint directly.
- Test for forced browsing to hidden but unprotected paths.
- This class is consistently high value. See the WebMap broken access control
  entries.

## 5. Input handling testing

Work through the injection and client-side classes that fit the target, using
the WebMap entries for the mechanics of each:

- Injection: SQL, NoSQL, command, template (SSTI).
- Cross-site scripting: reflected, stored, DOM-based.
- SSRF, XXE, path traversal, open redirect.
- Insecure deserialization and unrestricted file upload where those features
  exist.

For each, the objective is a minimal, safe proof that the input is mishandled,
enough to demonstrate impact, and nothing that damages data or availability.

## 6. Business logic testing

- Look for logic flaws that tools miss: skipping steps in a flow, replaying
  requests, tampering with prices or quantities, abusing race conditions,
  bypassing limits.
- These require understanding the application's intent and are often the most
  valuable and least duplicated findings.

## 7. Validation and evidence

- Reproduce the issue reliably from a clean state.
- Capture the minimal request and response that prove it.
- Determine real impact: what an attacker gains, and who is affected.
- Score it (CVSS) and sanity-check the severity against the platform's taxonomy.

## Principles

- Stay strictly in scope. One out-of-scope request can end your program access
  or worse.
- Minimize impact. Do not exfiltrate real user data, degrade service, or alter
  records. Prove the issue with the least intrusive evidence.
- Keep notes continuously; they become your report.
- When unsure whether an action is allowed, ask the program or stop. The rules
  of engagement win every time.
