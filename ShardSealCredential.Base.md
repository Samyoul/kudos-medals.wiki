## ShardSealCredential.Base

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/shardseal/base.json",
  "title": "ShardSealCredential",
  "description": "Base schema for Shard Seal VCs. W3C VC 1.1 compliant without evidence.",
  "type": "object",
  "required": [
    "@context",
    "type",
    "id",
    "issuer",
    "issuanceDate",
    "credentialSubject",
    "proof"
  ],
  "properties": {
    "@context": {
      "type": "array",
      "items": {
        "anyOf": [
          { "type": "string" },
          { "type": "object" }
        ]
      },
      "description": "Include https://www.w3.org/2018/credentials/v1 and proof suite context"
    },
    "type": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Should include 'VerifiableCredential' and 'ShardSealCredential'"
    },
    "id": {
      "type": "string",
      "format": "uri",
      "description": "Unique identifier for this credential"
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
      ],
      "description": "DID or URI of the issuer"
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
      "required": ["id"],
      "properties": {
        "id": {
          "type": "string",
          "format": "uri"
        }
      },
      "additionalProperties": true
    },
    "display": {
      "type": "object",
      "description": "Optional rendering info for wallets",
      "properties": {
        "title": { "type": "string" },
        "subtitle": { "type": "string" },
        "description": { "type": "string" },
        "image": {
          "type": "string",
          "format": "uri"
        }
      },
      "required": ["title", "image"],
      "additionalProperties": true
    },
    "proof": {
      "type": "object",
      "description": "Required cryptographic proof (e.g., Ed25519Signature2020)"
    }
  },
  "additionalProperties": true
}
```

## 🧱 Example: ShardSealCredential VC (Base Only)
```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://example.org/contexts/shardseal/v1"
  ],
  "id": "urn:uuid:a01f4b29-4d76-4c3f-a9bb-78e61a303fed",
  "type": [
    "VerifiableCredential",
    "ShardSealCredential"
  ],
  "issuer": {
    "id": "did:web:status.im",
    "name": "Status Admin Bot"
  },
  "issuanceDate": "2025-04-06T12:00:00Z",
  "credentialSubject": {
    "id": "did:example:alice"
  },
  "display": {
    "title": "Shard Seal Credential",
    "subtitle": "Experimental use",
    "description": "This credential demonstrates a base-level Shard Seal VC without a specific type.",
    "image": "https://shardseal.org/assets/icons/shard-generic.png"
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2025-04-06T12:00:00Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:web:status.im#key-1",
    "jws": "eyJhbGciOiJFZERTQSJ9..abc123signature"
  }
}
```