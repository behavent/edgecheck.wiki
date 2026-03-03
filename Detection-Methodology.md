EdgeCheck uses a Smart Hybrid Model.

We deliberately avoid:

- Aggressive browser fingerprinting
- Exploiting WebRTC for local IP leakage
- Third-party IP intelligence providers
- Data resale or enrichment APIs

## Why?

- Regulatory risk (GDPR, privacy law)
- Transparency
- Reproducibility
- Vendor independence
- Ethical design

## Smart Hybrid Model

Layer 1: Public IP & ASN
Layer 2: ASN keyword classification
Layer 3: Hosting pattern detection
Layer 4: VPN keyword match
Layer 5: Confidence scoring

This approach favors:
- Determinism
- Auditability
- Simplicity
- Privacy