# Oracle provenance v1

Status: descriptive implementation reference for offline evidence supplied by a
caller. It covers frame identity, authentication and selected resolution rules.
The artifact-specific body schemas, resource bounds and interoperability vectors
are outside this reference.

## Canonical framing

All fixed-width multibyte fields are big-endian. Signed 64-bit values use
two's complement.

```text
content = "BETTPRV1" || kind:u8 || version:u16=1 || body_length:u32 || body
frame = content || authentication_count:u8 || authentication_entries
entry = role:u8 || scheme:u16=1 || public_key:32 || signature:64
```

The kinds are event (1), observation (2), resolution (3) and evidence bundle
(4). Roles are event author (0), publisher (1), collector or witness (2) and
resolution reporter (3). A frame is 16 bytes plus the body length and 99 bytes
per entry. Decode with exact consumption of the frame and nested frames.
Reject unsupported encodings, duplicate members and noncanonical order. Sort
unsigned inputs during construction before attaching signatures.

Use tagged SHA-256 as described in [peer negotiation v1](peer-negotiation-v1.md).
The content ID is the tagged hash of the complete content, using one of
`BETT/provenance/event/v1`, `BETT/provenance/observation/v1`,
`BETT/provenance/resolution/v1` or `BETT/provenance/bundle/v1`.
The blob tag is `BETT/provenance/blob/v1` and its input is the four-byte blob
length followed by the blob bytes. Keep authentication and content IDs separate.

```text
auth_context = kind:u8 || version:u16=1 || content_id:32 || role:u8
            || scheme:u16=1 || public_key:32
auth_message = tagged_sha256("BETT/provenance/auth/v1", auth_context)
entry_id = tagged_sha256("BETT/provenance/auth-envelope/v1",
                         auth_context || signature:64)
```

BIP340 verifies the 32-byte authentication message directly. An alternate
signature over the same event, observation or resolution leaves its content ID
stable and changes its entry ID. A bundle commits to its enclosed frames,
including their entries, so changing a nested signature changes the bundle ID.

## Verification and trust inputs

| Step | Check | Result |
| --- | --- | --- |
| Decode | Check the exact kind, version, lengths, field and collection constraints | Canonical unverified content |
| Authenticate | Compare independently pinned event, author and source identities and verify each applicable signature | Authenticated authorship for the declared role |
| Resolve | Validate the whole supplied observation set and required blob disclosure, then run the declared policy at an explicit evaluation time | A resolved result, an unresolved record, or a validation error |
| Compare | Independently recompute an imported resolution | Agreement with the record for the supplied inputs |

An event and an observation each require one authentication entry in the
verification profile. A resolution can have zero entries or one approved
reporter entry. An outer bundle has zero entries. Applications that require
a reporter signature must enforce that requirement explicitly.

A publisher signature attributes the native observation to that publisher.
A collector signature attributes the statement to the collector. It leaves the
underlying publisher unauthenticated. Obtain pins outside the bundle. A bundle
can omit evidence or declare incomplete relationships between sources.

## Deterministic policy examples

**Enumerated outcome.** Policy A requires an eligible assertion of a declared
outcome from the configured, independently approved publisher authority. The
configured minimum number of corroborator components must agree with that
outcome, counting each eligible component once and excluding the authority's
own component. Form components across the full approved source table by
transitive matches in the same identity field (signer, publisher, operator or
upstream). Sources without observations can connect other sources. A shared
`unknown` label connects sources within its field. A complete, linear revision
history without retraction contributes its latest eligible assertion.
Policy A uses slot zero and claimed measurement times from data end through
evidence cutoff, inclusive. An eligible assertion claims issuance by both cutoff
and the caller's evaluation time. Resolution requires evaluation at or after
cutoff and no unresolved reason. Any disagreement among current authenticated
assertion heads blocks resolution even when the threshold is met. A head has
no supplied child, so a late assertion or one with missing ancestry can still
expose a conflict.

**Fixed-point measurements.** Policy B uses explicit units and scale, bounded
slots, a minimum number of independent groups per slot and a maximum spread.
Within each slot, take the lower median after grouping. Use floor of the mean
across slot medians. For an invented two-slot example, take independent group
values `[-2, 0]` and `[-1, 1]`, with minimum two groups and maximum spread 2.
The slot medians are `-2` and `-1`, giving `-2` after flooring. This assumes
eligible linear observations, no other blockers and evaluation at or after
cutoff.

## Failure and assurance

Malformed or unauthenticated evidence fails the request as a whole. A valid
input can remain unresolved because of a revision fork, missing predecessor,
retraction, late amendment, insufficient independent contributions, or an
unsupported requirement to verify a chain proof. An unresolved record preserves
applicable reasons. A claimed timestamp and a signed chain report remain claims
by the signer. Verification supplies neither trusted chronology nor evidence
completeness.

These checks are offline and observational. Participant approval, oracle
attestation, chain fact, wallet authorization and spending remain separate.
