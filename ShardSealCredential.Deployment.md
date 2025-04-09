# 📘 ShardSealCredential.Deployment

`ShardSealCredential.Deployment` is a [W3C Verifiable Credential](https://www.w3.org/TR/vc-data-model/) that marks a contributor's participation in a project deployment, launch milestone, or major release. It is intended for use in projects where meaningful contributions to a deployed system, app, or protocol are recognised.

This credential can be issued by a release coordinator, lead maintainer, or deployment steward and is typically signed directly with their DID. Batch issuance is allowed for via a single signature to cover many contributors.

---

## ✅ Key Uses

- 🚀 Recognises contributors to a specific deployment or release
- 🛠️ Provides timestamped records of involvement across versions
- 🧪 Supports app-layer verification for gated participation
- 🏗️ Useful in cumulative contributor graphs or release dashboards

---

## 🧠 How It Works

1. A project or product lead organises a release milestone and identifies contributors eligible for deployment recognition.
2. A CSV or structured list of deployment contributions is created. Each entry includes the subject DID and deployment metadata.
3. For each contributor, the `credentialSubject` (with `id` and `deployment` block) is serialised and hashed (e.g., using `keccak256`).
4. A Merkle tree is built from the hashes.
5. The authorised deployment issuer signs the Merkle root.
6. After proof generation, the system assembles each `ShardSealCredential.Deployment`, embedding:
   - The original `credentialSubject`
   - The Merkle proof path and root
   - A signature over the Merkle root
7. VCs are issued to contributors (e.g., via wallet import, file download, DIDComm, or Waku).
8. Verifiers check:
   - The credential hash is included in the signed Merkle root
   - The root signature is valid and issued by the correct project authority
   - The `credentialSubject` fields match the hash used to generate the Merkle tree
   - The `deployment.id` and metadata match the context
   - The signature is valid and from the correct project authority

---

## 🧬 Unique Fields

```markdown
| Field                        | Type       | Required | Description |
|-----------------------------|------------|----------|-------------|
| `credentialSubject.id`      | `string`   | ✅       | The DID of the recognised contributor |
| `credentialSubject.deployment` | `object` | ✅       | Deployment metadata block |
| `deployment.id`             | `string`   | ✅       | A URI or tag representing the deployment version or target |
| `deployment.name`           | `string`   | ✅       | Human-readable name of the deployment |
| `deployment.date`           | `date-time`| ✅       | Timestamp of when the deployment occurred |
| `deployment.notes`          | `string`   | ❌       | Optional context or summary of the release |
| `proof`                     | `object`   | ✅       | Required field: must contain either a Merkle proof or an Ed25519 signature |
| `proof.type`                | `string`   | ✅       | Either `MerkleProof2024` or `Ed25519Signature2020` |
| `proof.merkleRoot`          | `string`   | ❌       | Merkle root hash if batch-issued |
| `proof.merkleProof`         | `array`    | ❌       | Merkle sibling path for inclusion verification |
| `proof.rootSignature`       | `object`   | ❌       | Signature object over the Merkle root |
| `proof.jws`                 | `string`   | ❌       | JSON Web Signature if directly signed without a Merkle root |
```

---

## 🧾 JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/shardseal/deployment.json",
  "title": "ShardSealCredential.Deployment",
  "type": "object",
  "allOf": [
    { "$ref": "https://example.org/schemas/shardseal/base.json" },
    {
      "type": "object",
      "properties": {
        "type": {
          "type": "array",
          "items": { "type": "string" },
          "contains": { "const": "ShardSealCredential.Deployment" },
          "default": [
            "VerifiableCredential",
            "ShardSealCredential",
            "ShardSealCredential.Deployment"
          ]
        },
        "credentialSubject": {
          "type": "object",
          "required": ["id", "deployment"],
          "properties": {
            "id": { "type": "string", "format": "uri" },
            "deployment": {
              "type": "object",
              "required": ["id", "name", "date"],
              "properties": {
                "id": { "type": "string", "format": "uri" },
                "name": { "type": "string" },
                "date": { "type": "string", "format": "date-time" },
                "notes": { "type": "string" }
              },
              "additionalProperties": true
            }
          },
          "additionalProperties": true
        },
        "proof": {
          "oneOf": [
            {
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
            },
            {
              "required": ["type", "created", "proofPurpose", "verificationMethod", "jws"],
              "properties": {
                "type": { "const": "Ed25519Signature2020" },
                "created": { "type": "string", "format": "date-time" },
                "proofPurpose": { "type": "string" },
                "verificationMethod": { "type": "string", "format": "uri" },
                "jws": { "type": "string" }
              },
              "additionalProperties": false
            }
          ]
        },
        "evidence": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["id", "type"],
            "properties": {
              "id": { "type": "string", "format": "uri" },
              "type": { "type": "string" },
              "verifier": { "type": "string", "format": "uri" }
            },
            "additionalProperties": true
          }
        },
        "display": {
          "type": "object",
          "required": ["title", "image"],
          "properties": {
            "title": { "type": "string" },
            "subtitle": { "type": "string" },
            "description": { "type": "string" },
            "image": { "type": "string", "format": "uri" }
          },
          "additionalProperties": true
        }
      },
      "additionalProperties": true
    }
  ]
}
```

---

## ✅ Example: Deployment – v3.2.1

```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://example.org/contexts/shardseal/deployment-v1"
  ],
  "id": "urn:uuid:83e2fc4d-39f1-4c8b-9f95-2f6c84cba212",
  "type": [
    "VerifiableCredential",
    "ShardSealCredential",
    "ShardSealCredential.Deployment"
  ],
  "issuer": "did:web:release.status.im",
  "issuanceDate": "2025-06-30T09:00:00Z",
  "credentialSubject": {
    "id": "did:web:alice.status.im",
    "deployment": {
      "id": "https://status.im/releases/v3.2.1",
      "name": "Status Mobile v3.2.1",
      "date": "2025-06-28T14:00:00Z",
      "notes": "Improved offline messaging and initial RLN integration"
    }
  },
  "evidence": [
    {
      "id": "https://github.com/status-im/status-mobile/pull/4200",
      "type": "PullRequest",
      "verifier": "did:web:github.com/status-im"
    }
  ],
  "display": {
    "title": "Deployment: Status Mobile v3.2.1",
    "subtitle": "Released 28 June 2025",
    "description": "Improved offline messaging and initial RLN integration",
    "image": "https://shardseal.org/assets/deployment-v321.png"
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
      "created": "2025-06-30T09:01:00Z",
      "proofPurpose": "assertionMethod",
      "verificationMethod": "did:web:release.status.im#key-1",
      "jws": "eyJhbGciOiJFZERTQSJ9..rootSignaturePayload"
    }
  }
}
```

---

## 🔍 Notes

- Optional `evidence` fields can be included to link to supporting material (e.g., GitHub PRs, CI logs, deployment manifests).
  These are defined at the top level of the VC in accordance with the [[W3C VC Data Model](https://www.w3.org/TR/vc-data-model/#evidence)](https://www.w3.org/TR/vc-data-model/#evidence).
  Example:
  ```json
  "evidence": [
    {
      "id": "https://github.com/status-im/status-mobile/pull/4200",
      "type": "PullRequest",
      "verifier": "did:web:github.com/status-im"
    }
  ]
  ```

- This credential is expected to be batch-issued per deployment event, with a single Merkle root signature covering all contributors.
- The `credentialSubject` claim (DID and deployment metadata) is hashed and included in a Merkle tree.
- Individual VCs include their Merkle proof and reference the root signature.
- Contributions can be determined by project criteria (e.g., PRs, dev participation, infra changes).
- Release leads or project maintainers are expected to hold the signing key.
- Contributions can be determined by project criteria (e.g., PRs, dev participation, infra changes)