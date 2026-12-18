# Walkthrough One: Solving a CTF Web Challenge

A narrated example of how Claude approaches a web CTF challenge. The target is a
deliberately vulnerable practice challenge on a CTF platform or a local lab, so
it is lawful to solve. The point is the reasoning, not a copy-paste recipe. For
the mechanics of the class involved, this references the WebMap entries.

## The challenge

A CTF web challenge presents a small app: a greeting page that takes a `name`
parameter and prints "Hello, <name>". The flag is said to be on the server. No
source is given.

## Step 1: Observe

Claude looks at the behavior first. It loads the page and notes that whatever is
put in `name` is reflected back in the response. Reflection is a signal: the
input reaches the output. The two classes that reflection most often points to
are cross-site scripting and server-side template injection. In a server-side
CTF where the goal is "on the server", template injection is the stronger
hypothesis because it can reach server execution, while XSS runs in a browser.

## Step 2: Form a hypothesis

Claude predicts: if the app concatenates `name` into a server-side template, a
template expression will be evaluated. The standard, harmless identification
probe for this is a math expression, because a vulnerable engine computes it and
a safe one prints it literally. This is the canonical test described in the
WebMap SSTI entry.

## Step 3: Test the prediction minimally

Claude suggests sending the probe `{{ 7*7 }}` as the `name` value. If the page
responds with "Hello, 49", the input is being evaluated as a template; if it
responds with "Hello, {{ 7*7 }}", it is not. This single, non-destructive test
confirms or kills the hypothesis without doing anything harmful.

Suppose the response is "Hello, 49". The class is confirmed: server-side
template injection.

## Step 4: Reach the objective

Now Claude reasons about the specific engine (the response style and errors hint
at which one) and how its template context exposes objects. In a CTF, the
intended path is usually to read a file or run a command through the engine's
object model to retrieve the flag. Claude explains the engine's evaluation model
and helps the user navigate from the confirmed injection to the challenge's
intended objective, one reasoned step at a time, on this lawful target.

## Step 5: Capture the learning

After the solve, Claude writes a short note with the user: the signal
(reflection), the hypothesis (SSTI), the confirming test (`{{7*7}}`), the engine,
and the path to the flag. That note is a writeup and a reusable mental model.

## The defensive mirror

Claude closes by connecting the solve to defense: this challenge was vulnerable
because user input was rendered as template source. The fix, from the WebMap SSTI
entry, is to pass user data as context variables to a static template, never to
build template source from input. Understanding the attack is what lets you
recognize and prevent it.
