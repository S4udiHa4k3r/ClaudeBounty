# CTF Playbook

Category-by-category approach for Capture The Flag challenges. CTF targets are
deliberately vulnerable and lawful to solve on their platform, so the focus here
is learning the technique and reaching the flag, then writing it up.

General loop: read the prompt and any hints, enumerate what you are given,
form a hypothesis about the intended path, try the simplest thing first, and
keep notes you can turn into a writeup.

## Web

- Map the app: pages, parameters, cookies, hidden endpoints, source comments,
  robots.txt, JavaScript files.
- Match behavior to a vulnerability class from WebMap: injection, XSS, access
  control, SSRF, template injection, deserialization, file upload.
- Check client-side code for logic, hidden parameters, and leaked hints.
- The flag is often behind one specific intended bug; identify the class, then
  apply the technique from the matching WebMap entry.

## Cryptography

- Identify the scheme: classical cipher, XOR, RSA, AES mode, hashing, encoding.
- Encoding is not encryption: check base64, hex, and similar first.
- For RSA, look for small exponents, shared factors, or leaked parameters.
- For block ciphers, look for ECB patterns, padding oracle behavior, or reused
  nonces.
- Standard tooling and libraries (Python with a crypto library, CyberChef for
  encoding) handle most of the mechanics.

## Forensics

- Inspect files properly: file type, metadata, embedded data, strings.
- For images and media, check for steganography and appended data.
- For packet captures, follow streams and extract transferred files.
- For memory or disk images, use the standard forensic toolkits to list
  processes, files, and artifacts.

## Reverse engineering

- Triage the binary: file type, architecture, protections, strings.
- Use a disassembler or decompiler to read the logic and find the check that
  validates the flag.
- Work out the intended input by reading the comparison or transformation,
  rather than brute force where the logic is readable.

## Binary exploitation (pwn)

- Understand the vulnerability class: buffer overflow, format string,
  use-after-free, integer issues.
- Learn the protections present (stack canary, NX, PIE, RELRO) since they shape
  the intended path.
- Build the solution locally against the provided binary, then run it against
  the challenge service. This is practice for memory-safety concepts; the same
  understanding drives secure coding and detection on the defensive side.

## OSINT

- Work only from public information and only on the challenge's intended
  subject. Do not pivot to real private individuals.
- Use public records, archives, and metadata that the challenge points to.

## Writeups

After a solve, write a short note: the category, the key insight, the steps, and
the technique learned. A habit of writeups builds skill fast and doubles as a
public portfolio that attracts private bug bounty invitations.
