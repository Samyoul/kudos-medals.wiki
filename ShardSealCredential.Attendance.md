## 📘 Description: ShardSealCredential.Attendance
`ShardSealCredential.Attendance` is a Verifiable Credential that proves an individual attended a specific `ShardSealCredential.Event` and completed a required attendance challenge during the event. It references the original event credential and includes a hashed response to a challenge that was issued by the organiser.

This credential is issued to participants who were physically or virtually present at an event and can demonstrate that they were there by solving a challenge. It is cryptographically bound to the `ShardSealCredential.Event` it references, ensuring that attendance claims are both tamper-resistant and verifiable.

### ✅ Key Uses
- 🎟️ Proves a DID holder attended a specific even
- 🧩 Can be used to verify presence without exposing real-world identities
- 🔗 Establishes a secure link to the anchor ShardSealCredential.Event credential
- 🔐 The challengeResponse defends against forgery or casual claiming of attendance

### 🧠 How It Works
- An event credential (ShardSealCredential.Event) is issued with a hidden challengeHash.
- The event organiser shares the challenge (e.g. a codeword or QR).
- Participants respond with a signed or hashed proof (challengeResponse).
- If valid, they receive an Attendance VC issued to their DID.

This schema proves that a specific participant attended an event and passed a challenge.

## ✅ Unique Fields in Attendance:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `credentialSubject.id` | `string` | ✅ | DID of the attendee |
| `credentialSubject.event.id` | `string` | ✅ | Link to the related event (DID or URI) |
| `credentialSubject.event.name` | `string` | ✅ | Event name (redundant but useful for display) |
| `credentialSubject.challengeResponse` | `string` | ✅ | Hashed or signed answer to the event challenge |

> 🎟️ This credential is bound to a `ShardSealCredential.Event` VC and proves active participation.

## ShardSealCredential.Attendance JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/shardseal/attendance.json",
  "title": "ShardSealCredential.Attendance",
  "allOf": [
    {
      "$ref": "https://example.org/schemas/shardseal/base.json"
    },
    {
      "type": "object",
      "properties": {
        "type": {
          "default": [
            "VerifiableCredential",
            "ShardSealCredential",
            "ShardSealCredential.Attendance"
          ]
        },
        "credentialSubject": {
          "type": "object",
          "required": [
            "id",
            "event",
            "challengeResponse"
          ],
          "properties": {
            "id": {
              "type": "string",
              "format": "uri"
            },
            "event": {
              "type": "object",
              "required": ["id", "name"],
              "properties": {
                "id": {
                  "type": "string",
                  "format": "uri"
                },
                "name": {
                  "type": "string"
                }
              }
            },
            "challengeResponse": {
              "type": "string"
            }
          },
          "additionalProperties": true
        }
      }
    }
  ]
}
```

## ✅ Example: ShardSealCredential.Attendance
```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://example.org/contexts/shardseal/attendance-v1"
  ],
  "id": "urn:uuid:b95ac764-9e92-4e30-8b8f-6d2f11f00d2b",
  "type": [
    "VerifiableCredential",
    "ShardSealCredential",
    "ShardSealCredential.Attendance"
  ],
  "issuer": {
    "id": "did:web:team.status.im",
    "name": "Core Team Coordinator"
  },
  "issuanceDate": "2025-05-10T08:00:00Z",
  "credentialSubject": {
    "id": "did:example:bob",
    "event": {
      "id": "did:web:team.status.im/events/offsite-2025-split",
      "name": "Status Offsite – Croatia 2025"
    },
    "challengeResponse": "0xd9a2e38be69cb3f4b42d8e99ecb2b0e5fdf8574297d86c31008b0f4ce9e0d5f7"
  },
  "display": {
    "title": "Attendance: Status Offsite – Croatia 2025",
    "subtitle": "Verified by Team Coordinator",
    "description": "This credential confirms that the holder participated in the offsite and passed the challenge response.",
    "image": "https://shardseal.org/assets/attendance-split2025.png"
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2025-05-10T08:01:25Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:web:team.status.im#key-1",
    "jws": "eyJhbGciOiJFZERTQSJ9..eyJpZCI6ImF0dGVuZGFuY2UifQ==..A1bC2dE3fG4h"
  }
}
```