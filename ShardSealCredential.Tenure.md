# 📘 ShardSealCredential.Tenure

`ShardSealCredential.Tenure` is a [W3C Verifiable Credential](https://www.w3.org/TR/vc-data-model/) that recognises a contributor’s milestone-based tenure within an organisation. Unlike traditional identity-bound credentials, this credential documents participation time and presence without requiring revocation, each year of service is represented by a distinct credential issued when earned.

This version uses Merkle-proof-based batch issuance, allowing issuers to sign a single root while enabling each contributor to receive an independently verifiable, self-contained credential.

---

## ✅ Key Uses

- ⏳ Verifies contributor presence and longevity over time
- 🪪 Builds public or private contributor profiles based on cumulative service
- 📜 Forms part of a decentralised employment and recognition record
- 🧾 Can be displayed in wallets, DID documents, or badge collections

---

## 🧠 How It Works

1. Team representative, HR or nominated person prepares a CSV of contributors and their milestone (e.g., Year 4).

```csv
id,startDate,endDate,years
"did:web:alice.status.im","2020-03-01",,"4"
"did:web:bob.status.im","2019-06-01","2024-03-01","5"
```

2. Software prepares the `credentialSubject` claim (id, startDate, years) for each line
3. Each claim’s `credentialSubject` object (typically fields: `id`, `startDate`, `years`) is serialised in a canonical form and hashed (e.g. using `keccak256`) to form a Merkle tree leaf.
4. A Merkle tree is generated from those hashes.
5. The authorised key signs the Merkle root
6. After proof generation, the software assembles and signs each complete `ShardSealCredential.Tenure` document, embedding the corresponding `credentialSubject` (the claim), Merkle proof, and root signature.
7. Each contributor receives a VC with their claim + Merkle proof.
8. Verifiers validate:
   - The claim hash is part of the Merkle root
   - The root is signed by the authorised key
   - The claim fields are correctly rendered and match the hash

---

## 🧬 Unique Fields

| Field                          | Type       | Required | Description |
|-------------------------------|------------|----------|-------------|
| `credentialSubject.id`        | `string`   | ✅       | The DID of the recognised contributor |
| `credentialSubject.startDate` | `date-time`| ✅       | The date tenure began |
| `credentialSubject.endDate`   | `date-time`| ❌       | Optional end date (e.g., for alumni cases) |
| `credentialSubject.years`     | `number`   | ✅       | Number of full years completed (at time of issuance) |
| `proof.merkleProof`           | `array`    | ✅       | Merkle inclusion path for this claim |
| `proof.merkleRoot`            | `string`   | ✅       | The root hash of the credential batch |
| `proof.rootSignature`         | `object`   | ✅       | The POps signature over the Merkle root |

---

## 🧾 JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/shardseal/tenure-merkle.json",
  "title": "ShardSealCredential.Tenure",
  "allOf": [
    { "$ref": "https://example.org/schemas/shardseal/base.json" },
    {
      "type": "object",
      "properties": {
        "type": {
          "type": "array",
          "items": { "type": "string" },
          "contains": { "const": "ShardSealCredential.Tenure" },
          "default": [
            "VerifiableCredential",
            "ShardSealCredential",
            "ShardSealCredential.Tenure"
          ]
        },
        "credentialSubject": {
          "type": "object",
          "required": ["id", "startDate", "years"],
          "properties": {
            "id": { "type": "string", "format": "uri" },
            "startDate": { "type": "string", "format": "date-time" },
            "endDate": { "type": "string", "format": "date-time" },
            "years": { "type": "number" }
          },
          "additionalProperties": true
        },
        "proof": {
          "type": "object",
          "required": ["type", "merkleRoot", "merkleProof", "rootSignature"],
          "properties": {
            "type": { "const": "MerkleProof2024" },
            "hashAlgorithm": { "type": "string" },
            "merkleRoot": { "type": "string" },
            "merkleProof": {
              "type": "array",
              "items": {
                "type": "object",
                "required": ["position", "hash"],
                "properties": {
                  "position": { "type": "string", "enum": ["left", "right"] },
                  "hash": { "type": "string" }
                }
              }
            },
            "rootSignature": {
              "type": "object",
              "required": ["type", "created", "proofPurpose", "verificationMethod", "jws"],
              "properties": {
                "type": { "type": "string" },
                "created": { "type": "string", "format": "date-time" },
                "proofPurpose": { "type": "string" },
                "verificationMethod": { "type": "string", "format": "uri" },
                "jws": { "type": "string" }
              }
            }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

---

## ✅ Example: Tenure – Year 4

```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://example.org/contexts/shardseal/tenure-v1"
  ],
  "id": "urn:uuid:fdcb19d2-3482-45fe-8ad1-92a430c137b9",
  "type": [
    "VerifiableCredential",
    "ShardSealCredential",
    "ShardSealCredential.Tenure"
  ],
  "issuer": "did:web:peopleops.status.im",
  "issuanceDate": "2025-04-06T12:00:00Z",
  "credentialSubject": {
    "id": "did:web:alice.status.im",
    "startDate": "2020-03-01",
    "years": 4
  },
  "proof": {
    "type": "MerkleProof2024",
    "hashAlgorithm": "keccak256",
    "merkleRoot": "0xf572d396fae9206628714fb2ce00f72e94f2258f...",
    "merkleProof": [
      { "position": "right", "hash": "0xb1a1b1..." },
      { "position": "left",  "hash": "0xc9d3ab..." },
      { "position": "right", "hash": "0xdeadbeef..." }
    ],
    "rootSignature": {
      "type": "Ed25519Signature2020",
      "created": "2025-04-06T11:59:59Z",
      "proofPurpose": "assertionMethod",
      "verificationMethod": "did:web:peopleops.status.im#key-1",
      "jws": "eyJhbGciOiJFZERTQSJ9..rootSignaturePayload"
    }
  }
}
```

---

## 🔍 Notes

- Distribution mechanisms (e.g., Waku, IPFS, email) are defined in a separate specification. This document only addresses generation and verification of tenure credentials.

- The `credentialSubject` does **not** include a `hash` field , the hash is derived from canonical encoding of selected fields and verified via Merkle proof.

- Each `ShardSealCredential.Tenure` is issued per milestone, **no revocation or expiry is needed**

- Verifiers only need access to the signed Merkle root to validate inclusion

- Credentials may be displayed in-wallet, embedded in DID profiles, or synced from a registry