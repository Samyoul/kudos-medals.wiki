# 📘 TimestampCredential Specification

`TimestampCredential` is a [W3C Verifiable Credential](https://www.w3.org/TR/vc-data-model/) issued by a trusted timestamp oracle. It cryptographically attests to the existence of a general-purpose **anchor** at a specific moment in time. Unlike ShardSeal credentials, this is a generic utility credential intended for broader verifiability across ecosystems.

---

## ✅ Key Uses

- ⏱️ Proves the existence of an anchor at a known time
- 🔏 Used to bind zero-knowledge proofs without revealing private inputs
- 🔐 Facilitates replay-attack prevention and sequencing of operations

---

## 🧠 How It Works

1. A user (e.g. holder of an attendance VC) computes a cryptographic anchor over data, such as `Poseidon(publicSignals)` or `sha256(publicSignals.join(','))`.
2. The user submits this anchor to a timestamp oracle service, along with their DID.
3. The oracle signs the anchor, the user's DID, the issuance time, and its own identifier using its cryptographic key.
4. The oracle issues a W3C Verifiable Credential, which includes:
   - The original anchor
   - The holder's DID
   - The oracle's DID
   - The issuance timestamp
   - A digital signature over the credential contents

---

## 📀 Example Anchor Types

| Use Case                     | Anchor Description                                                | Hashing Method                                |
|------------------------------|-------------------------------------------------------------------|-----------------------------------------------|
| **ZK Proof Commitment**      | Hash of `publicSignals` from a Groth16 proof                      | `Poseidon(publicSignals)` or `sha256(joined)` |
| **Document Integrity**       | SHA-256 hash of the contents of a legal document or JSON record   | `sha256(documentBytes)`                       |
| **Message Commitment**       | Hash of a signed message body                                     | `keccak256(messageBytes)`                     |
| **Deployment Anchor**        | Hash of smart contract deployment bytecode and address            | `keccak256(bytecode || address)`              |
| **Workflow State**           | Merkle root of a Merkle tree (e.g. for logs, file storage proofs) | `merkleRoot([...leaves])`                     |
| **DID Challenge Proof**      | Hash of a DID + nonce for interaction proof                       | `sha256(DID || nonce)`                        |
| **Image/Media Anchor**       | IPFS CID or SHA-256 of a media file                               | `sha256(imageBuffer)` or IPFS multihash       |
| **Commitment to Secret**     | Poseidon or SHA-256 of a secret phrase                            | `Poseidon([secretBigInt])`, `sha256(secret)`  |
| **Multi-party Agreement**    | Canonical JSON agreement hash                                     | `sha256(canonicalJsonString)`                 |

---

## ⚠️ Security Considerations

| Threat                    | Description                                                     | Mitigation                                                               |
|---------------------------|-----------------------------------------------------------------|--------------------------------------------------------------------------|
| **Anchor Collisions**     | Two different inputs produce the same anchor.                   | Use strong, collision-resistant hash functions (Poseidon, SHA-256).      |
| **Replay Attacks**        | Timestamp VC reused by another actor.                           | Always include `credentialSubject.id` to bind VC to a specific subject.  |
| **Oracle Key Compromise** | Oracle private key leaked or misused.                           | Rotate keys, support key revocation, and audit all credential issuances. |
| **Malicious Oracle**      | Oracle intentionally backdates or issues invalid credentials.   | Use well-known or decentralised oracles, support multiple attestations.  |
| **Clock Manipulation**    | Local system clock is altered to produce misleading timestamps. | Use secure, external time sources or attest to time source in VC.        |
| **Weak Anchor Derivation**| Poorly documented or insecure anchor computation.               | Standardise anchor methods and include documentation in VC metadata.     |
| **Oracle Downtime**       | Oracle temporarily unavailable.                                 | Implement redundancy or allow multiple trusted oracles.                  |

---

## 📐 JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/utility/timestamp.json",
  "title": "TimestampCredential",
  "description": "A Verifiable Credential issued by a trusted oracle that attests to the existence of a data anchor at a specific point in time.",
  "type": "object",
  "properties": {
    "@context": {
      "type": "array",
      "items": { "type": "string" },
      "default": ["https://www.w3.org/2018/credentials/v1"]
    },
    "type": {
      "type": "array",
      "items": { "type": "string" },
      "contains": { "const": "TimestampCredential" },
      "default": ["VerifiableCredential", "TimestampCredential"]
    },
    "id": {
      "type": "string",
      "format": "uri"
    },
    "issuer": {
      "type": "string",
      "format": "uri"
    },
    "issuanceDate": {
      "type": "string",
      "format": "date-time"
    },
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
  },
  "required": ["@context", "type", "issuer", "issuanceDate", "credentialSubject", "proof"],
  "additionalProperties": true
}
```

---

## ✅ Example Credential

```json
{
  "@context": ["https://www.w3.org/2018/credentials/v1"],
  "type": ["VerifiableCredential", "TimestampCredential"],
  "id": "urn:uuid:e5d16d4f-4cbe-4ec3-a123-bd6f412d8f32",
  "issuer": "did:web:timestamp.status.im",
  "issuanceDate": "2025-05-10T08:00:00Z",
  "credentialSubject": {
    "anchor": "0x4aa1d9c4...",
    "id": "did:pkh:eip155:1:0x9a8449692ED66F0f4a8Ef7EDa9d85a7ca008f835"
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2025-05-10T08:00:01Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:web:timestamp.status.im#key-1",
    "jws": "eyJhbGciOiJFZERTQSJ9..c2hhcmRzZWFs..A1bC2dE3fG4h"
  }
}
```

---

## 🔒 Verification Notes

- The oracle must be a known, trusted DID or PKI identity.
- The `anchor` should be precomputed using a deterministic method suited to the use case.
- The `credentialSubject.id` ensures binding to a specific VC holder and prevents replay by other actors.
- The verifier should check that the issuance timestamp is within an acceptable range for the purpose being verified (e.g. event time).
- Implement redundancy in oracle infrastructure to ensure high availability and resilience.
