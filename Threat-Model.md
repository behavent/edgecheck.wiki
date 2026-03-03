EdgeCheck aims to identify network trust context.

It is NOT intended to:

- Provide law enforcement attribution
- Guarantee anonymity detection
- Prevent sophisticated nation-state obfuscation

## Attacker Model

We consider:

- Casual VPN users
- Corporate proxy environments
- Hosting providers
- Basic anonymity infrastructure

We do NOT attempt to defeat:

- Residential proxy botnets
- Advanced Tor bridge obfuscation
- Custom ASN routing setups

## False Positives

Possible scenarios:

- Corporate employee working from home VPN
- ISP-owned business ASN
- Shared hosting environments

Confidence scoring is exposed to allow downstream logic.