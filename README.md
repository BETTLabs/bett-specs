# BETT Protocol specifications

BETT Protocol is Bitcoin-first infrastructure for peer agreements and
conditional settlement. It separates the application that presents an agreement
from the peers that approve it, the oracle that attests to an event, and the
network that determines whether a transaction is confirmed.

| Read | Use it to understand |
| --- | --- |
| [Protocol architecture](architecture.md) | How discovery, peer consent, observation, settlement and recovery fit together |
| [Peer negotiation v1](specs/peer-negotiation-v1.md) | The experimental regtest packet envelope, signing domains and agreement states |
| [Oracle provenance v1](specs/oracle-provenance-v1.md) | Canonical evidence framing, authentication, and deterministic offline resolution |
| [Project and stewardship](stewardship.md) | The roles of BETT Labs, BitBett, BitBett Labs and the proposed BETT Foundation |

The v1 pages are descriptive implementation references for bounded profiles.
They describe experimental behavior in local Bitcoin regtest and bounded
offline verification of supplied oracle evidence. Formal normative designation
requires separate approval.

BETT Protocol requires no protocol token. The settlement evidence described
here concerns local Bitcoin regtest. A regtest result establishes behavior in
the tested profile. Independent peer interoperability, public relay support and
production readiness remain open.

## License and attribution

Copyright © 2026 BitBett

BETT Protocol Documentation is licensed under the [Creative Commons Attribution
4.0 International License](https://creativecommons.org/licenses/by/4.0/legalcode).

The license covers the original text and descriptive examples in the five
Markdown files in this repository, to the extent of the licensor’s applicable
copyright and similar rights. See [LICENSE](LICENSE) for the legal text.

Preferred attribution: BETT Protocol Documentation — BETT Labs.

References to Bitcoin, Bitcoin Core, BIP340 and discreet log contracts identify
upstream technologies and standards. Third-party material, including the
Creative Commons legal text, remains subject to its own terms. The grant
excludes brand assets and private software implementations, including the
BitBett application. CC BY 4.0 grants no patent or trademark rights.
