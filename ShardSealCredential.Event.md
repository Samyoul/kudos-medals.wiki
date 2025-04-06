## `ShardSealCredential.Event` JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/shardseal/event.json",
  "title": "ShardSealCredential.Event",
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
            "ShardSealCredential.Event"
          ]
        },
        "credentialSubject": {
          "type": "object",
          "required": ["id", "name", "startDate", "endDate", "challengeHash"],
          "properties": {
            "id": {
              "type": "string",
              "format": "uri"
            },
            "name": {
              "type": "string"
            },
            "description": {
              "type": "string"
            },
            "startDate": {
              "type": "string",
              "format": "date-time"
            },
            "endDate": {
              "type": "string",
              "format": "date-time"
            },
            "location": {
              "type": "string"
            },
            "challengeHash": {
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

---

## 📝 Example: `ShardSealCredential.Event` VC – Split, Croatia Offsite

```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://example.org/contexts/shardseal/event-v1"
  ],
  "id": "urn:uuid:e0b24cb2-673d-426b-a0f4-8a6a4f109af6",
  "type": [
    "VerifiableCredential",
    "ShardSealCredential",
    "ShardSealCredential.Event"
  ],
  "issuer": {
    "id": "did:web:team.status.im",
    "name": "Core Team Coordinator"
  },
  "issuanceDate": "2025-04-06T09:00:00Z",
  "credentialSubject": {
    "id": "did:web:team.status.im/events/offsite-2025-split",
    "name": "Status Team Offsite – Split 2025",
    "description": "A multi-day team gathering for planning, alignment, and connection.",
    "startDate": "2025-05-06T09:00:00Z",
    "endDate": "2025-05-09T17:00:00Z",
    "location": "Split, Croatia",
    "challengeHash": "0x8123fcefa9a4d0cf33c26e0ef31a68b2bcfa3cd9f725eb7194f0c214dff10099"
  },
  "display": {
    "title": "Event: Split Offsite 2025",
    "subtitle": "May 2025 — Croatia",
    "description": "Defines the team offsite event. Use this as the source for attendance credentials.",
    "image": "https://shardseal.org/assets/event-split-2025.png"
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2025-04-06T09:00:00Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:web:team.status.im#key-1",
    "jws": "eyJhbGciOiJFZERTQSJ9..b2Q3a4x5z6=="
  }
}
```