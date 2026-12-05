# Peer negotiation v1

Status: descriptive implementation reference. This covers the experimental
Bitcoin regtest packet profile and its consent states. A complete independent
implementation would also need the terms-body schema, oracle TLV rules and
conformance evidence.

## Packet framing and commitments

Integers in this profile use unsigned big-endian encoding. The outer transport
and the signed packet have separate lengths. The local TCP transport carries a
four-byte packet length followed by the packet. It checks the 8,192-byte limit
before allocating the packet.

```text
unsigned = "BETTNEG1" || version:u16 || genesis:32 || kind:u8
        || session:32 || contract:32 || created:u32 || expires:u32
        || previous:32 || body_length:u16 || body
packet = unsigned || signature:64
```

Fixed byte arrays carry no length prefix. The profile selects version 1 and the
regtest genesis hash in consensus byte order. The session is a nonzero
caller-supplied 32-byte value. The contract is a deterministic commitment to the
canonical terms. The kind determines the permitted role and body.

| Kind | Message | Signer | Body |
| --- | --- | --- | --- |
| 1 | Offer | A | Canonical terms |
| 2 | Accept | B | Empty |
| 3 | Reject | B | Empty |
| 4 | Confirm | A | Empty |

The terms bind ordered peer identities and collateral, outcome labels and
allocations, oracle key and event, the canonical oracle announcement, fee
parameters, and closing and refund timing. The announcement limit is 4,096 bytes,
and the terms support at most 32 outcomes.

Tagged SHA-256 hashes the concatenation of the ASCII tag hash twice and the
payload. The tag hash is SHA-256 of the tag bytes.

| Tag | Payload |
| --- | --- |
| `BETT/negotiation/contract/v1` | Canonically encoded terms |
| `BETT/negotiation/message/v1` | Unsigned packet bytes. The resulting digest is the BIP340 message. |
| `BETT/negotiation/link/v1` | Complete preceding signed packet. The offer uses a zero previous link. |
| `BETT/negotiation/transcript/v1` | Packet count as one byte, followed by each packet with a two-byte length prefix, in order |

Decode the selected version strictly and consume all bytes. Unsupported versions
or networks, unknown kinds, extra data, incorrect lengths, mismatched links and
invalid signatures fail validation. Verify against the peer identities and oracle
configuration obtained independently of the packet.

## Consent states

| Verified sequence | State |
| --- | --- |
| Offer | Offered |
| Offer, accept | Accepted |
| Offer, reject | Rejected |
| Offer, accept, confirm | Agreed |

All transitions bind the same terms commitment, session, creation and expiry.
The caller supplies an evaluation time. A live packet requires
`created <= now < expires`, a lifetime within local policy and expiry no later
than the oracle maturity. A new offer on different terms requires a new session. If the final confirm is
lost after the sender commits it, the recipient can remain Accepted while the
sender is Agreed. Exact-byte retry at the expected step can deliver the missing
confirm. Duplicate admission remains an error.

An independent check should distinguish a valid signature on the wrong session
from an invalid signature, and exercise expiry, reversed roles, invalid links,
truncated packets and transport lengths above the cap. Agreement verification
covers the peer transcript. Settlement preparation and authorization are separate
stages described in the [architecture](../architecture.md).
