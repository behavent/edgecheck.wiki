## Overview

EdgeCheck is a privacy-first network context validation tool.

Security and responsible disclosure are core principles of this project.  
We welcome reports of vulnerabilities and will respond promptly and professionally.

This document explains:

- What qualifies as a security issue
- How to report vulnerabilities
- What to expect from us
- Scope boundaries
- Safe testing expectations

---

## Supported Versions

We support the latest minor release on the current major version.

| Version | Supported |
|----------|------------|
| 0.x (latest) | ✅ Yes |
| Older minor versions | ❌ No |

Security fixes will only be applied to supported versions.

---

## What Is Considered a Security Issue

Please report issues involving:

- Remote code execution
- Injection vulnerabilities
- Authentication or authorization bypass
- Sensitive data exposure
- Improper input validation
- API abuse vectors
- Denial-of-service amplification
- Dependency vulnerabilities that create exploitable risk
- Misconfiguration leading to privilege escalation

If you are unsure whether something qualifies, report it anyway.

---

## Out of Scope

The following are NOT considered security vulnerabilities:

- Detection inaccuracies (false positives / false negatives)
- ASN classification disagreements
- Minor information disclosure of public ASN metadata
- Theoretical attacks without practical exploitability
- Attacks requiring local system compromise
- Browser-based fingerprinting concerns (we do not implement invasive fingerprinting)
- Issues caused by unsupported versions

Feature requests and enhancement suggestions should be opened as normal GitHub issues.

---

## How to Report a Vulnerability

Please DO NOT open a public issue for security vulnerabilities.

Instead, report via one of the following:

Email: security@behavent.io  
Subject: [EdgeCheck Security Report]

Include:

- Description of the vulnerability
- Steps to reproduce
- Proof-of-concept (if safe)
- Impact assessment
- Suggested remediation (if available)

You may encrypt your message using PGP if required (public key available upon request).

---

## Disclosure Process

Our process:

1. Acknowledge receipt within 48 hours.
2. Perform internal validation.
3. Assess severity.
4. Develop and test fix.
5. Coordinate disclosure timeline with reporter.
6. Publish advisory (if applicable).

We aim to resolve validated critical issues within 7–14 days where feasible.

---

## Responsible Disclosure Expectations

We ask researchers to:

- Avoid accessing or modifying data that does not belong to you.
- Avoid automated exploitation attempts.
- Avoid service degradation testing without coordination.
- Avoid public disclosure before coordinated resolution.

We commit to:

- Acting in good faith
- Transparent communication
- Attribution (if requested)
- No legal action for good-faith research

---

## Security Design Principles

EdgeCheck follows these principles:

- Privacy by design
- No invasive fingerprinting
- No third-party IP reputation dependencies
- Minimal data collection
- Stateless API architecture
- Deterministic scoring logic

Security fixes will always preserve these design boundaries.

---

## Dependency Management

- Automated dependency scanning enabled
- Secret scanning enabled
- Code scanning enabled (where supported)

If a vulnerability exists in a dependency:

- We will patch promptly
- If patch unavailable, we will evaluate mitigation or removal

---

## Data Handling

EdgeCheck does not:

- Persist IP addresses by default
- Store user identifiers
- Track device fingerprints
- Retain historical network activity

If a vulnerability relates to potential data exposure, remediation will be prioritized.

---

## Safe Harbor

We consider security research conducted under this policy to be authorized.

We will not pursue legal action against researchers who:

- Act in good faith
- Follow this disclosure process
- Do not exploit data beyond proof-of-concept
- Do not violate applicable laws

---

## Hall of Thanks

We may publicly acknowledge researchers who responsibly disclose valid vulnerabilities (optional and with consent).

---

## Questions

For any clarification regarding this policy:

security@behavent.io