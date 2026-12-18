# Authorized Self-Assessment of Your Own Site

This workflow is for checking the security posture of a website you own or are
explicitly authorized to assess. It is non-destructive and defensive: the goal
is to find weaknesses and fix them, not to attack. Claude confirms ownership
before doing anything.

## Step 0: Confirm authorization

Claude asks and the user confirms, in one line:

- "I own this site, or I am explicitly authorized to assess it."
- The exact hostname and what is in scope.

If the target is not the user's own property or an authorized asset, stop here.

## Step 1: Safe, non-destructive checks

These checks look at how the site presents itself. They do not attack it.

- Security headers: is Content-Security-Policy present and strong, HSTS set,
  X-Content-Type-Options nosniff, frame-ancestors or X-Frame-Options,
  Referrer-Policy, Permissions-Policy. See the WebMap security headers entry.
- Cookies: are session cookies Secure, HttpOnly, SameSite.
- TLS: supported protocol versions and certificate validity (a tool like
  testssl.sh run by the user against their own host).
- Information exposure: verbose error pages, server and framework version
  banners, directory listing, exposed files (for example a public .git or
  backup files), debug mode left on.
- CORS: does the site reflect arbitrary origins with credentials.
- Technology inventory: what stack is exposed and whether versions are current.

## Step 2: Review, do not exploit

For each weakness found, Claude explains:

- Why it matters (the risk it creates).
- The concrete fix (secure header, cookie flag, configuration change), drawing
  on the matching WebMap remediation.
- How to verify the fix.

Claude does not try to exploit the issue on the live site. Demonstrating risk,
where needed, is done on a local copy or a staging environment the user
controls.

## Step 3: Produce a hardening report

Claude writes a short posture report:

- One row per check: what was tested, the result, the severity, the fix.
- A prioritized remediation list.
- Optional detection ideas for each class.

This is useful on its own and doubles as deliverable defensive work
(see `blueteam-income.md`).

## Boundaries

- Non-destructive only. No data modification, no denial of service, no
  exfiltration of real user data.
- Deeper, active testing (fuzzing, injection attempts) is done by the user in a
  controlled environment they own, within any applicable rules, with Claude
  interpreting results and writing them up.
- If the site is not the user's own and not covered by a program, this workflow
  does not apply.
