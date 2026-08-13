# Security Policy

## Reporting a vulnerability

Report security issues privately through GitHub's advisory form on the affected
repository — **Security → Report a vulnerability** — or by email to
security@diurn.io.

Please do not open a public issue for a security problem.

We aim to acknowledge a report within three business days and to give you an
assessment and a fix timeline within ten. If you do not hear back, assume the
message went astray and follow up.

## What to include

- Which repository and version or commit
- What an attacker can do with it
- Steps to reproduce, ideally a minimal test case
- Any suggested fix

## Scope

In scope: the code in this organization's repositories, and the diurn.io API
and website.

Out of scope, though we still want to hear about them as ordinary bugs:

- **Incorrect calendar or MIC data.** A wrong holiday is a serious defect and we
  treat it as one, but it is a data problem, not a vulnerability. Open a regular
  issue with the source that contradicts us.
- Denial of service from unauthenticated request volume against public
  endpoints, which is handled by rate limiting rather than by patching.

## Disclosure

We will credit reporters who want credit, and coordinate disclosure timing with
you. If a fix requires a release across several client libraries, we will
generally publish them together.
