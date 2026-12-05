# Protocol architecture

An agreement binds participants, an event, a rule for conditional allocation,
and a settlement profile. An application can give those fields a domain-specific
meaning. An equipment delivery agreement, for example, might map a documented
acceptance result to payment or refund. The participants would still need to
approve the event and oracle, agree on the exact allocation, and authorize their
own settlement actions.

## From discovery to recovery

| Stage | Input and check | What the stage establishes |
| --- | --- | --- |
| Discover | Validate untrusted contact records, version, expiry and any signature. Pin the peer identity independently. | A candidate endpoint and identity binding for connection setup |
| Negotiate | Each peer validates the exact ordered identities, network, session, event, oracle and terms. Each transition binds the preceding signed packet. | Authenticated consent to one version of the terms within that session |
| Prepare settlement | Bind the verified agreement to the actual transaction templates, destinations, refund and signature readiness. | Evidence needed before a participant considers funding |
| Evaluate evidence | Check canonical bytes and authenticate authors using independent approvals. Evaluate only the supplied evidence under the selected policy. | A reproducible observational result or explicit unresolved reasons |
| Settle or recover | Use the pre-agreed transaction path and relevant native evidence. Verify chain state against Bitcoin Core or a verified chain backend. | The chain state observed under the chosen backend and confirmation policy |

Discovery is optional infrastructure. A relay can introduce participants and carry
messages. Each peer still verifies the agreement locally. An oracle publishes an
authenticated statement about an event. Participants retain authority over their
wallets, and settlement binds to the agreed oracle and outcomes.

## Independent authorities

A valid signature binds the signer to particular bytes. Confidence in a reported
fact depends on the source, event, trust assumptions and available evidence.
[Oracle provenance](specs/oracle-provenance-v1.md) preserves these distinctions.
A provenance result carries no authorization to sign an oracle attestation, use a
wallet, change a funded agreement or broadcast a transaction.

A Bitcoin DLC (discreet log contract) prepares contract execution transactions for
agreed outcomes and a refund path governed by the agreed timing. The architecture
requires a participant using the funded contract to retain the material needed
for recovery independently of the application and hosted service. Production
signer custody and recovery qualification remain open.

## Interoperability boundary

Bitcoin is the primary settlement network. A portable event or agreement
identifier can help applications refer to the same terms. A separate settlement
system would still need its own chain, asset, participants, deadlines, payouts,
authorization and recovery rules. Referencing one agreement from multiple
systems establishes neither a bridge nor atomic settlement.

The experimental [peer negotiation profile](specs/peer-negotiation-v1.md) uses
BETT-specific framing. Standard DLC wire compatibility and independent peer
interoperability require separate evidence.
