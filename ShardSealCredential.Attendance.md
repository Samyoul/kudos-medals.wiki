# 📘 ShardSealCredential.Attendance

`ShardSealCredential.Attendance` is a [W3C Verifiable Credential](https://www.w3.org/TR/vc-data-model/) that proves an individual attended a specific `ShardSealCredential.Event` and successfully completed a **zero-knowledge challenge**. This credential is **self-issued** and cryptographically bound to the original event VC, using a zk-SNARK that proves knowledge of a shared secret.

---

## ✅ Key Uses

- 🎟️ Proves a DID holder attended a specific event  
- 🕵️ Privacy-preserving: no real-world identity or secret exposed  
- 🔗 Links securely to the anchor `ShardSealCredential.Event` credential  
- ✍️ Enables decentralised, self-issued attendance verification  

---

## 🧠 How It Works

### Zero-Knowledge Proof Flow

1. **Organiser** publishes a `ShardSealCredential.Event` VC with a public field `challengeHash = Poseidon(secret)`.
2. **Attendee** receives the `secret` at the event (e.g. QR, whisper, handout).
3. **Attendee** generates a zk-SNARK proof that:
   - They know a secret `x` such that `Poseidon(x) == challengeHash`
   - They input their DID `did` and publicly reveal `Poseidon(challengeHash, did)`
4. The `publicSignals` of the proof include:
   - The original `challengeHash`
   - The commitment = Poseidon(challengeHash, did)
5. A commitment hash of `publicSignals` is computed and submitted to a trusted timestamp oracle.
6. The oracle issues a **W3C Verifiable Credential** that attests to the timestamped commitment.
7. The final Attendance VC includes:
   - The original `zkProof`
   - A `timestampProof` VC issued by the oracle
   - A W3C-compliant signature by the attendee

### Verification Flow

1. Verify the `proof` signature is valid and from `credentialSubject.id`
2. Verify `publicSignals[0]` matches `credentialSubject.event.challengeHash`
3. Verify `publicSignals[1]` equals Poseidon(`challengeHash`, `credentialSubject.id`)
4. Verify the `zkProof` using the verification key
5. Check the embedded `timestampProof` is a valid VC and signed by a known oracle
6. Ensure the `timestamp` is within a valid event attendance window

---

## 🧬 Unique Fields

| Field                                   | Type     | Required | Description                                                       |
|----------------------------------------|----------|----------|-------------------------------------------------------------------|
| `credentialSubject.id`                 | string   | ✅       | The attendee’s DID                                                |
| `credentialSubject.event.id`           | string   | ✅       | URI of the referenced event (usually a UUID or DID)              |
| `credentialSubject.event.name`         | string   | ✅       | Human-readable event name                                        |
| `credentialSubject.event.challengeHash`| string   | ✅       | The Poseidon hash of the event's secret challenge                |
| `zkProof`                              | object   | ✅       | ZK proof that links the attendee’s DID to the challenge hash     |
| `timestampProof`                       | object   | ✅       | A VC issued by a timestamp oracle that attests to the zk proof commitment |
| `proof`                                | object   | ✅       | The standard W3C VC proof field with the holder’s signature      |

---

## 📐 JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/shardseal/attendance.json",
  "title": "ShardSealCredential.Attendance",
  "description": "A verifiable credential that proves attendance via zero-knowledge proof of event secret.",
  "allOf": [
    { "$ref": "https://example.org/schemas/shardseal/base.json" },
    {
      "type": "object",
      "properties": {
        "type": {
          "type": "array",
          "items": { "type": "string" },
          "contains": { "const": "ShardSealCredential.Attendance" },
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
            "id": { "type": "string", "format": "uri" },
            "event": {
              "type": "object",
              "required": ["id", "name", "challengeHash"],
              "properties": {
                "id": { "type": "string", "format": "uri" },
                "name": { "type": "string" },
                "challengeHash": { "type": "string" }
              }
            }
          },
          "additionalProperties": true
        },
        "zkProof": {
          "type": "object",
          "required": ["type", "circuitId", "publicSignals", "proof"],
          "properties": {
            "type": { "type": "string", "enum": ["PreimageProof"] },
            "circuitId": { "type": "string" },
            "publicSignals": {
              "type": "array",
              "items": { "type": "string" }
            },
            "proof": {
              "type": "object",
              "properties": {
                "pi_a": { "type": "array", "items": { "type": "string" } },
                "pi_b": {
                  "type": "array",
                  "items": { "type": "array", "items": { "type": "string" } }
                },
                "pi_c": { "type": "array", "items": { "type": "string" } }
              },
              "required": ["pi_a", "pi_b", "pi_c"],
              "additionalProperties": true
            }
          },
          "additionalProperties": true
        },
        "timestampProof": {
          "type": "object",
          "description": "A Verifiable Credential issued by a trusted oracle that timestamps a proof commitment",
          "required": ["@context", "type", "issuer", "issuanceDate", "credentialSubject", "proof"],
          "properties": {
            "@context": { "type": "array", "items": { "type": "string" } },
            "type": { "type": "array", "items": { "type": "string" } },
            "issuer": { "type": "string" },
            "issuanceDate": { "type": "string", "format": "date-time" },
            "credentialSubject": {
              "type": "object",
              "required": ["anchor", "id"],
              "properties": {
                "anchor": {
                  "type": "string",
                  "description": "The cryptographic anchor to timestamp, typically a hash of data relevant to the credential's context."
                },
                "id": {
                  "type": "string",
                  "description": "The DID of the subject who submitted the anchor."
                }
              }
            },
            "proof": {
              "type": "object",
              "required": ["type", "created", "proofPurpose", "verificationMethod", "jws"],
              "properties": {
                "type": { "type": "string" },
                "created": { "type": "string", "format": "date-time" },
                "proofPurpose": { "type": "string" },
                "verificationMethod": { "type": "string" },
                "jws": { "type": "string" }
              },
              "additionalProperties": true
            }
          },
          "additionalProperties": true
        },
        "proof": {
          "type": "object",
          "required": ["type", "created", "proofPurpose", "verificationMethod", "jws"],
          "properties": {
            "type": { "type": "string" },
            "created": { "type": "string", "format": "date-time" },
            "proofPurpose": { "type": "string" },
            "verificationMethod": { "type": "string" },
            "jws": { "type": "string" }
          },
          "additionalProperties": true
        }
      }
    }
  ]
}
```

---

## ✅ Example Credential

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
      "name": "Status Offsite – Croatia 2025",
      "challengeHash": "0xdeadbeefcafebabe..."
    }
  },
  "zkProof": {
    "type": "PreimageProof",
    "circuitId": "poseidon-preimage-v1",
    "publicSignals": [
      "0xdeadbeefcafebabe...",
      "0xposeidonHashOf(challengeHash,did)..."
    ],
    "proof": {
      "pi_a": ["0x1", "0x2"],
      "pi_b": [["0x3", "0x4"], ["0x5", "0x6"]],
      "pi_c": ["0x7", "0x8"]
    }
  },
  "timestampProof": {
    "@context": ["https://www.w3.org/2018/credentials/v1"],
    "type": ["VerifiableCredential", "TimestampCredential"],
    "issuer": "did:web:timestamp.status.im",
    "issuanceDate": "2025-05-10T08:00:00Z",
    "credentialSubject": {
      "commitment": "0x4aa1..."
    },
    "proof": {
      "type": "Ed25519Signature2020",
      "created": "2025-05-10T08:00:01Z",
      "proofPurpose": "assertionMethod",
      "verificationMethod": "did:web:timestamp.status.im#key-1",
      "jws": "eyJhbGciOiJFZERTQSJ9..c2hhcmRzZWFs..A1bC2dE3fG4h"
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
