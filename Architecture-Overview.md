# Architecture Overview

EdgeCheck follows a layered architecture:

1. Client Layer (Browser)
2. API Layer
3. Classification Layer
4. Scoring Engine

## Client Layer

Collects non-invasive signals:

- Public IP (via API)
- User agent (normalized)
- Timezone
- Basic network hints
- TLS characteristics (server-side)

No:
- Canvas fingerprinting
- Audio fingerprinting
- WebRTC local IP leakage
- Browser exploit techniques

## API Layer

Responsible for:

- Public IP resolution
- ASN lookup
- Geo metadata
- Lightweight heuristics
- Score calculation

Stateless design.
Can run serverless (Lambda / Cloudflare Workers).

## Classification Layer

File-based ASN keyword classifier.

No third-party IP reputation APIs.

Classification is derived from:
- ASN organization name
- Known hosting keywords
- Known VPN provider patterns
- Corporate identifiers

## Scoring Engine

Weighted scoring model:

- Residential score
- Corporate score
- Hosting score
- VPN probability
- Ambiguity threshold

Output:
{
  environment: "residential | corporate | vpn | hosting | unknown",
  confidence: 0-100,
  signals: []
}