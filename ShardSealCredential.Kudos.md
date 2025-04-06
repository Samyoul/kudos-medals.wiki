## 📘 ShardSealCredential.Kudos

`ShardSealCredential.Kudos` is a Verifiable Credential that expresses peer-to-peer or organisational recognition for a contributor's positive actions, character, or outcomes. It is used to represent social and cultural value in decentralised teams.

Kudos can optionally be tagged with a category (such as `Impact`, `Mentor`, `Steward`, `Catalyst`, or `Props`) to describe the nature of the recognition.

---

### ✅ Key Uses

- 👏 Peer-to-peer praise within a team or organisation
- 🧱 Acknowledging ongoing support, guidance, or leadership
- 🎯 Highlighting specific impactful contributions
- 🌟 Encouraging a culture of appreciation and trust

---

### 🧱 Unique Fields in `ShardSealCredential.Kudos`

```markdown
| Field                         | Type     | Required | Description |
|------------------------------|----------|----------|-------------|
| `credentialSubject.id`       | `string` | ✅       | DID of the person being recognised |
| `credentialSubject.comment`  | `string` | ❌       | Optional message or appreciation text |
| `credentialSubject.tags`     | `array`  | ❌       | Optional tags from a controlled list (e.g., Impact, Steward, etc.) |
```

---

### 🧾 Schema: `ShardSealCredential.Kudos`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/shardseal/kudos.json",
  "title": "ShardSealCredential.Kudos",
  "allOf": [
    { "$ref": "https://example.org/schemas/shardseal/base.json" },
    {
      "type": "object",
      "properties": {
        "type": {
          "type": "array",
          "items": { "type": "string" },
          "contains": { "const": "ShardSealCredential.Kudos" }
        },
        "credentialSubject": {
          "type": "object",
          "required": ["id"],
          "properties": {
            "id": { "type": "string", "format": "uri" },
            "comment": { "type": "string" },
            "tags": {
              "type": "array",
              "items": {
                "type": "string",
                "enum": ["Impact", "Steward", "Catalyst", "Mentor", "Props"]
              }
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

### ✅ Example: Kudos Credential

```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://example.org/contexts/shardseal/kudos-v1"
  ],
  "id": "urn:uuid:fea821c4-3e85-44de-8b9f-d2dfdfbdbb1f",
  "type": [
    "VerifiableCredential",
    "ShardSealCredential",
    "ShardSealCredential.Kudos"
  ],
  "issuer": {
    "id": "did:web:team.status.im",
    "name": "Core Contributor"
  },
  "issuanceDate": "2025-04-06T17:30:00Z",
  "credentialSubject": {
    "id": "did:example:carol",
    "comment": "Thanks for running such a thoughtful onboarding session!",
    "tags": ["Mentor", "Props"]
  },
  "display": {
    "title": "Kudos: Mentor + Props",
    "subtitle": "Issued by Core Contributor",
    "description": "Recognition for mentoring and thoughtful contribution to team onboarding.",
    "image": "https://shardseal.org/assets/kudos-mentor.png"
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2025-04-06T17:30:30Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:web:team.status.im#key-1",
    "jws": "eyJhbGciOiJFZERTQSJ9..xyzSignaturePayload"
  }
}
```

