# Authorized Recon Checklist

Use only against in-scope assets. Check the program's stance on active scanning
and rate limits before running anything active. Prefer passive techniques first.

## Scope capture
- [ ] In-scope domains, apps, IP ranges, and APIs listed.
- [ ] Out-of-scope assets listed and avoided.
- [ ] Rules on automation, rate limits, and testing windows noted.

## Passive discovery (no direct interaction with the target)
- [ ] Subdomains from certificate transparency and public DNS datasets.
- [ ] Technologies and frameworks from public fingerprinting data.
- [ ] Public code and documents for leaked endpoints or secrets tied to the
      target (only public sources).
- [ ] Archived versions of the site for old endpoints.

## Active discovery (only if the program allows active scanning)
- [ ] Live-host probing of in-scope targets.
- [ ] Content discovery on in-scope apps, within rate limits.
- [ ] Technology and version fingerprinting.
- [ ] TLS configuration review.

## Application mapping
- [ ] Pages, endpoints, and parameters catalogued.
- [ ] Authentication and session flows understood.
- [ ] Roles and privilege boundaries identified.
- [ ] State-changing actions listed (these are high-value test targets).
- [ ] APIs and their documentation reviewed.

## Notes
- [ ] A per-program notes file is open and being updated.
- [ ] Every tested asset recorded with what was tried and what was found.

Tool choices for each step map to the WebMap Top 20 tools reference. Keep every
action inside scope and within the program's rules.
