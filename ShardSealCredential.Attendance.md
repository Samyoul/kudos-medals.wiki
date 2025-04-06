# 📘 ShardSealCredential.Attendance

`ShardSealCredential.Attendance` is a W3C Verifiable Credential that proves an individual attended a specific `ShardSealCredential.Event` and successfully completed a **zero-knowledge challenge**. This credential is **self-issued** and cryptographically bound to the original event VC, using a zk-SNARK that proves knowledge of a shared secret.

---

## ✅ Key Uses

- 🎟️ Proves a DID holder attended a specific event  
- 🕵️ Privacy-preserving: no real-world identity or secret exposed  
- 🔗 Links securely to the anchor `ShardSealCredential.Event` credential  
- ✍️ Enables decentralised, self-issued attendance verification  

---

## 🧠 How It Works

1. An organiser publishes a `ShardSealCredential.Event` VC with a `challengeHash = Poseidon(secret)`.
2. At the event, attendees receive the `secret` (e.g. via QR or whispered phrase).
3. Each attendee generates a **zero-knowledge proof** that they know the secret.
4. This proof is embedded in their own `ShardSealCredential.Attendance` VC.
5. A verifier checks:
   - The `zkProof` is valid
   - The `publicSignals` match the published `challengeHash`

---

## 🧬 Unique Fields

| Field                       | Type        | Required | Description                                                        |
|----------------------------|-------------|----------|--------------------------------------------------------------------|
| `credentialSubject.id`     | `string`    | ✅       | The attendee’s DID                                                 |
| `credentialSubject.event`  | `object`    | ✅       | Event metadata (must include `id` and `name`)                      |
| `zkProof`                  | `object`    | ✅       | ZK proof that Poseidon(secret) = challengeHash                     |

---

> 🧩 This replaces older models based on `challengeResponse`, using a modern ZK setup for better privacy and decentralisation.

---

## 📐 JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/shardseal/attendance.json",
  "title": "ShardSealCredential.Attendance",
  "description": "A verifiable credential that proves attendance via zero-knowledge proof of event secret.",
  "allOf": [
    {
      "$ref": "https://example.org/schemas/shardseal/base.json"
    },
    {
      "type": "object",
      "properties": {
        "type": {
          "type": "array",
          "items": { "type": "string" },
          "contains": {
            "const": "ShardSealCredential.Attendance"
          },
          "default": [
            "VerifiableCredential",
            "ShardSealCredential",
            "ShardSealCredential.Attendance"
          ]
        },
        "credentialSubject": {
          "type": "object",
          "required": ["id", "event"],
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
            }
          },
          "additionalProperties": true
        },
        "zkProof": {
          "type": "object",
          "required": ["type", "circuitId", "publicSignals", "proof"],
          "properties": {
            "type": {
              "type": "string",
              "enum": ["PreimageProof"]
            },
            "circuitId": {
              "type": "string",
              "description": "The identifier of the circuit used to generate the proof."
            },
            "publicSignals": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "proof": {
              "type": "object",
              "description": "The zk-SNARK proof object.",
              "properties": {
                "pi_a": {
                  "type": "array",
                  "items": { "type": "string" }
                },
                "pi_b": {
                  "type": "array",
                  "items": {
                    "type": "array",
                    "items": { "type": "string" }
                  }
                },
                "pi_c": {
                  "type": "array",
                  "items": { "type": "string" }
                }
              },
              "required": ["pi_a", "pi_b", "pi_c"],
              "additionalProperties": true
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
  "id": "urn:uuid:7b47ae1a-4f82-4a3f-9e03-6b5983baf30b",
  "type": [
    "VerifiableCredential",
    "ShardSealCredential",
    "ShardSealCredential.Attendance"
  ],
  "issuer": "did:self:0x123456789abcdef",
  "issuanceDate": "2025-05-10T08:00:00Z",
  "credentialSubject": {
    "id": "did:self:0x123456789abcdef",
    "event": {
      "id": "did:web:team.status.im/events/offsite-2025-split",
      "name": "Status Offsite – Croatia 2025"
    }
  },
  "zkProof": {
    "type": "PreimageProof",
    "circuitId": "poseidon-preimage-v1",
    "publicSignals": ["0xdeadbeef..."],
    "proof": {
      "pi_a": ["0x1", "0x2"],
      "pi_b": [["0x3", "0x4"], ["0x5", "0x6"]],
      "pi_c": ["0x7", "0x8"]
    }
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2025-05-10T08:01:25Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:self:0x123456789abcdef#key-1",
    "jws": "eyJhbGciOiJFZERTQSJ9..c2hhcmRzZWFs..A1bC2dE3fG4h"
  }
}
```