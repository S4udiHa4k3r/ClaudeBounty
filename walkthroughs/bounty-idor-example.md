# Walkthrough Two: A Bug Bounty Finding from Lead to Report

A narrated example of how Claude helps a researcher take an authorized bug
bounty lead to a validated finding and a paid report. The target is an in-scope
asset on a program the researcher is enrolled in. Every step is in scope and
non-destructive, using the researcher's own test accounts.

## The setup

The program's scope includes `app.example.com`. The researcher has two test
accounts they created on the app: user A and user B. They notice that opening an
invoice loads a URL like `/api/invoices/1050`.

## Step 1: Confirm scope and authorization

Claude first confirms the asset is in scope and the action is allowed, and that
the researcher is using their own test accounts. See `references/scope-and-ethics.md`.
With that confirmed, it proceeds.

## Step 2: Form the hypothesis

A numeric, sequential identifier in the URL is a classic access-control signal.
Claude's hypothesis: the endpoint may return an invoice by id without checking
that it belongs to the requesting user. This is the IDOR pattern from the WebMap
broken access control entry.

## Step 3: Test it safely with your own accounts

As user A, the researcher notes their own invoice id, say 1050. The safe test is
whether user A can read an invoice that belongs to user B. Rather than probing
strangers' data, the researcher uses user B (their own second account) to create
invoice 1051, then, as user A, requests `/api/invoices/1051`.

- If the app returns user B's invoice to user A, authorization is missing: a
  confirmed IDOR, demonstrated entirely with the researcher's own data.
- If it returns 403, the control is present and the hypothesis is wrong.

Using two owned accounts proves the issue without ever touching a real victim's
data, which is exactly how impact should be demonstrated.

## Step 4: Validate and score

Claude runs the finding through `templates/triage-checklist.md`: reproduced from
a clean state, in scope, impact clear (any user can read any other user's
invoices by changing an id), not self-inflicted, novel. It assigns a CVSS vector
reflecting an authenticated attacker reading other users' confidential data and
checks it against the platform's severity taxonomy.

## Step 5: Write the report

Using `templates/report-template.md`, Claude drafts:

- Title: Broken object-level authorization on `/api/invoices/{id}` lets any user
  read other users' invoices.
- Severity and CVSS with a one-line justification.
- Steps to reproduce: the exact two-account sequence above.
- Proof of impact: the response showing user B's invoice returned to user A,
  with the researcher's own data, redacted as needed.
- Remediation: enforce an ownership check on the server before returning the
  object, from the WebMap IDOR entry.
- Detection: alert when one account reads many distinct invoice ids.

## Step 6: Follow up

Claude reminds the researcher to follow the program's disclosure policy, respond
promptly to triage questions, and keep the tone factual. A clean, reproducible,
in-scope report like this is the kind that gets validated quickly and rewarded.

## The through-line

Find it (hypothesis from a signal), prove it (two owned accounts, no victim
data), score it (honest CVSS), write it (clear repro and impact), fix it
(server-side authorization), detect it (anomalous id access). That is the whole
craft in one finding.
