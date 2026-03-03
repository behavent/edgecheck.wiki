EdgeCheck does not rely on commercial IP reputation APIs.

Instead, it uses a file-based ASN keyword classifier.

## How it works

Each ASN record includes:

- ASN number
- Organization name
- Country
- Description

We run keyword classification against the organization name.

Example patterns:

Hosting keywords:
- "DigitalOcean"
- "Amazon"
- "Google Cloud"
- "Azure"
- "OVH"
- "Hetzner"
- "Linode"

VPN indicators:
- "VPN"
- "Proxy"
- "Privacy"
- "Tunnel"
- "Security Services"

Corporate indicators:
- "Ltd"
- "Pty Ltd"
- "Corporation"
- "University"
- "Bank"
- "Telecommunications"

Residential ISPs:
- Major retail broadband providers
- Fiber providers
- Cable ISPs

## Scoring Model

Each keyword match increments a weighted score.

Final environment classification is based on:

max(score_category) > threshold