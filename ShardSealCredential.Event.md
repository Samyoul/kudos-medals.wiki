## `ShardSealCredential.Event` JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/shardseal/event.json",
  "title": "ShardSealCredential.Event",
  "description": "Defines a time-bounded event which may include a challenge for proof of attendance.",
  "type": "object",
  "required": ["@context", "type", "issuer", "issuanceDate", "credentialSubject", "id"],
  "properties": {
    "@context": {
      "type": "array",
      "items": {
        "anyOf": [
          { "type": "string" },
          { "type": "object" }
        ]
      },
      "default": [
        "https://www.w3.org/2018/credentials/v1",
        "https://example.org/contexts/shardseal/event-v1"
      ]
    },
    "type": {
      "type": "array",
      "items": { "type": "string" },
      "default": [
        "VerifiableCredential",
        "ShardSealCredential",
        "ShardSealCredential.Event"
      ]
    },
    "id": {
      "type": "string",
      "format": "uri"
    },
    "issuer": {
      "anyOf": [
        { "type": "string", "format": "uri" },
        {
          "type": "object",
          "required": ["id"],
          "properties": {
            "id": { "type": "string", "format": "uri" },
            "name": { "type": "string" }
          }
        }
      ]
    },
    "issuanceDate": {
      "type": "string",
      "format": "date-time"
    },
    "expirationDate": {
      "type": "string",
      "format": "date-time"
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
          "type": "string",
          "description": "The title or name of the event."
        },
        "description": {
          "type": "string",
          "description": "A short description of the event."
        },
        "startDate": {
          "type": "string",
          "format": "date-time",
          "description": "When the event begins."
        },
        "endDate": {
          "type": "string",
          "format": "date-time",
          "description": "When the event ends."
        },
        "location": {
          "type": "string",
          "description": "Optional location (virtual or physical)."
        },
        "challengeHash": {
          "type": "string",
          "description": "A hash of the event's attendance challenge."
        }
      },
      "additionalProperties": true
    },
    "proof": {
      "type": "object"
    }
  },
  "additionalProperties": true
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
  "id": "urn:uuid:3200cc8b-8364-432b-9a7e-ecad47ae3252",
  "type": [
    "VerifiableCredential",
    "ShardSealCredential",
    "ShardSealCredential.Event"
  ],
  "issuer": {
    "id": "did:web:team.status.im",
    "name": "Core Team Coordinator"
  },
  "issuanceDate": "2025-04-10T09:00:00Z",
  "credentialSubject": {
    "id": "did:web:team.status.im/events/offsite-croatia-2025",
    "name": "Team Offsite – Croatia 2025",
    "description": "A multi-day offsite for team alignment, deep-dive strategy sessions, async reflections, and IRL bonding.",
    "startDate": "2025-05-06T09:00:00Z",
    "endDate": "2025-05-09T17:00:00Z",
    "location": "Split, Croatia",
    "challengeHash": "0x38e7a84feff7b3e92841cfcc6a59a32de5ac3928d7d9e63a7357ab1943c6a3c9"
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2025-04-10T09:00:00Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:web:team.status.im#key-1",
    "jws": "eyJhbGciOiJFZERTQSJ9..uvWXyz789LM..."
  }
}
```