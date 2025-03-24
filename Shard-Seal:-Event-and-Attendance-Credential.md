1. ✅ `ShardSealEventCredential` (public)
2. ✅ `ChallengeResponse` (private, submitted by attendee)
3. ✅ `ShardSealAttendanceCredential` (public, issued upon successful verification)

## 📘 Shard Seal: Event & Attendance
### 🪩 Purpose
The Shard Seal Event and Attendance credential types are designed to recognise presence and participation at live, time-bound gatherings within the organisation — such as Town Halls, community syncs, working groups, or ceremonial events.

This model follows an attestation-first approach, where:
- The organiser attests to the event’s scope
- The participant proves attendance using a signed challenge
- The organiser (or organiser node) issues the final Attendance VC

This pattern avoids centralised tracking, allows for self-sovereign recognition, and is inspired by systems like POAP (Proof of Attendance Protocol) while remaining fully VC-compliant.

## 🧩 `ShardSealEventCredential` (issued by organiser)

```json
{
  "@context": ["https://www.w3.org/2018/credentials/v1"],
  "id": "urn:uuid:16688887-bbbc-4a4c-9f5b-b6e31dce1e0f",
  "type": ["VerifiableCredential", "ShardSealEventCredential"],
  "issuer": "did:web:status.im",
  "issuanceDate": "2025-03-24T16:42:29Z",
  "credentialSubject": {
    "id": "urn:shardseal:event:status-townhall-2025-04",
    "name": "Status Town Hall",
    "description": "Quarterly all-hands community sync",
    "location": "Status Discord",
    "scheduledStart": "2025-04-03T17:00:00Z",
    "validFrom": "2025-04-03T17:00:00Z",
    "validUntil": "2025-04-03T18:00:00Z",
    "challengeHash": "0x07e65db184de3489ef5e7ed09e02a40617cb9b3add46c96c0ee9248c6f7b785f",
    "tags": ["community", "event", "status"]
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2025-03-24T16:42:29Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:web:status.im#keys-1",
    "jws": "<organiser-signature>"
  }
}
```

---

## 🔐 `ChallengeResponse` (submitted by attendee)

```json
{
  "claimer": "did:ethr:0xabc123...",
  "message": "urn:shardseal:event:status-townhall-2025-04#onyx-lantern-crest@2025-03-24T16:42:29Z",
  "signature": "<claimer-signature>"
}
```

This message is verified to:
- Confirm the attendee knows the challenge preimage (`onyx-lantern-crest`)
- Prove signature came from the `claimer`'s DID
- Confirm timestamp is within the `validFrom`/`validUntil` window

---

## 🧾 `ShardSealAttendanceCredential` (issued by organiser node)

```json
{
  "@context": ["https://www.w3.org/2018/credentials/v1"],
  "id": "urn:uuid:bcfdc565-646c-4551-8b0f-8dcc0ebc35e1",
  "type": ["VerifiableCredential", "ShardSealAttendanceCredential"],
  "issuer": "did:web:status.im",
  "issuanceDate": "2025-03-24T16:42:29Z",
  "credentialSubject": {
    "id": "did:ethr:0xabc123...",
    "event": "urn:shardseal:event:status-townhall-2025-04",
    "challengeHash": "0x07e65db184de3489ef5e7ed09e02a40617cb9b3add46c96c0ee9248c6f7b785f"
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2025-03-24T16:42:29Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:web:status.im#keys-1",
    "jws": "<organiser-signature>"
  }
}
```

---

## 🔄 Process Flow

```plaintext
1. Organiser creates ShardSealEventCredential
   - Includes time window and challengeHash

2. During the event, organiser reveals the challenge (e.g. "onyx-lantern-crest")

3. Attendee signs a string:
   "<eventId>#<challenge>@<timestamp>"

4. Attendee submits their ChallengeResponse to the organiser node

5. Organiser verifies:
   - Hash(preimage) == challengeHash
   - Signature is valid for `claimer`
   - Timestamp is within `validFrom`–`validUntil`

6. If valid, organiser issues ShardSealAttendanceCredential
```

```mermaid
flowchart TD
    A[Organiser creates ShardSealEventCredential] --> B[Includes event metadata, challengeHash, and time window]
    B --> C[Organiser reveals secret challenge at event]
    C --> D[Attendee signs eventId#challenge@timestamp with their DID key]
    D --> E[Attendee submits ChallengeResponse to Organiser Node]
    E --> F[Organiser Node verifies hash, signature, and timestamp]
    F --> G{Is verification successful?}
    G -- Yes --> H[Organiser issues ShardSealAttendanceCredential to attendee]
    G -- No --> I[Reject response or flag for review]
```