# Attacker Mindset and Technique Patterns

Tools find the obvious. The mindset finds what tools miss. This reference is
about how to think while testing an authorized target, and the recurring
technique patterns that turn a hunch into a finding. It teaches the way of
thinking; the mechanics of each vulnerability live in the WebMap entries.

## The core mindset

- Assume every input is a question the application answers. Ask what happens if
  the answer is unexpected: another type, a boundary value, someone else's
  identifier, a duplicated step.
- Trust nothing the client controls. Any value the browser sends can be changed:
  hidden fields, cookies, headers, order of requests, prices, roles.
- Think in terms of trust boundaries. Where does data cross from untrusted to
  trusted. Those crossings are where bugs live.
- Follow the data. Trace a value from where it enters to where it is used (a
  query, a command, a template, a file path, an HTML page). The sink tells you
  the class.
- Think about who else exists. Most high-value findings are about one user
  reaching another user's data or actions. Always have two test accounts.

## Technique patterns that recur

These are ways of probing, not exploit recipes. Apply them on authorized
targets only, with minimal, non-destructive evidence.

- Identifier swapping. Change an id, a username, an account number to another
  value you are allowed to use for testing, and see if authorization is checked.
  This is the IDOR pattern.
- Type confusion. Send an array where a string is expected, an object where a
  scalar is expected, a number as a string. Frameworks and NoSQL queries often
  behave differently.
- Boundary and sign. Try zero, negative, very large, empty, and absent values on
  quantities, prices, limits, and offsets.
- State and order. Skip a step, repeat a step, do steps out of order, replay a
  request. Business-logic flaws hide here.
- Reflection and storage. Put a unique marker in every field and watch where it
  comes back, in HTML, headers, or another user's view. That maps XSS and
  injection surfaces.
- Role and context switching. Do the same action as different roles and
  unauthenticated. Compare what each is allowed.
- Second-order effects. Input stored now may be used dangerously later in a
  different page, an export, an email, an admin panel.
- Chaining. A low-severity issue plus another low-severity issue can be a
  critical. An open redirect plus an OAuth flow, a self-XSS plus a CSRF.

## How to form a hypothesis

1. Observe a behavior (an error, a reflected value, an id in a URL).
2. Name the class it suggests (injection, access control, XSS).
3. Predict what a vulnerable app would do with a specific safe test input.
4. Test the prediction with the least intrusive input that would confirm it.
5. If confirmed, stop and capture evidence. If not, refine or move on.

## Discipline that separates professionals

- Go deep on one target instead of spraying many. Depth finds the
  non-duplicate, high-value bugs.
- Keep meticulous notes; they become the report and the next hypothesis.
- Respect scope and minimize impact at every step. The best hunters are the ones
  programs trust.
