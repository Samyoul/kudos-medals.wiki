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
   - They input their DID `did` and publicly reveal `Poseidon(challengeHash, did, ShardSealCredential.Attendance.id)`
4. The `publicSignals` of the proof include:
   - The original `challengeHash`
   - The commitment = Poseidon(challengeHash, did, `ShardSealCredential.Attendance.id`)
5. The attendee submits the commitment hash as the anchor, along with the `ShardSealCredential.Attendance.id`, to a trusted timestamp oracle.
6. The oracle issues a **W3C Verifiable Credential** (`timestampProof`) that includes:
   - `credentialSubject.anchor` = `Poseidon(challengeHash, did, ShardSealCredential.Attendance.id)`
   - `credentialSubject.id` = `ShardSealCredential.Attendance.id`
   - A signature by a **known oracle key**
7. The final Attendance VC includes:
   - The original `zkProof`
   - The `timestampProof` VC issued by the oracle
   - A W3C-compliant signature by the attendee

### Verification Flow

1. Verify the outer Verifiable Credential `proof` is a valid signature from `credentialSubject.id`.
2. Verify `zkProof.publicSignals[0]` matches `credentialSubject.event.challengeHash` to confirm linkage to the defined event.
3. Verify `zkProof.publicSignals[1]`, the commitment, equals Poseidon(`credentialSubject.event.challengeHash`, `credentialSubject.id`, `ShardSealCredential.Attendance.id`).
4. Verify the `zkProof` using the public verification key for the `poseidon-preimage-v1` circuit.
5. Verify that `timestampProof` is a valid W3C Verifiable Credential conforming to the VC data model.
6. Verify that `timestampProof.proof.verificationMethod` matches a known trusted oracle key (e.g. maintained in verifier config).
7. Verify that `timestampProof.credentialSubject.id` matches the Attendance VC's `credentialSubject.id`.
8. Verify that `timestampProof.credentialSubject.anchor` equals `zkProof.publicSignals[1]`, which is the Poseidon commitment Poseidon(challengeHash, credentialSubject.id, attendanceId).
9. Verify that `timestampProof.issuanceDate` falls within the `startDate` and `endDate` window of the referenced Event VC.

---

## 🧬 Unique Fields

(Note: The term `proof` in this specification refers to the standard W3C `proof` object that contains a digital signature.)

| Field                                   | Type     | Required | Description                                                           |
|-----------------------------------------|----------|----------|-----------------------------------------------------------------------|
| `credentialSubject.id`                  | string   | ✅        | The attendee’s DID                                                    |
| `credentialSubject.event.id`            | string   | ✅        | URI of the referenced event (usually a UUID or DID)                   |
| `credentialSubject.event.name`          | string   | ✅        | Human-readable event name                                             |
| `credentialSubject.event.challengeHash` | string   | ✅        | The Poseidon hash of the event's secret challenge                     |
| `zkProof`                               | object   | ✅        | ZK proof that links the attendee’s DID to the challenge hash          |
| `timestampProof`                        | object   | ✅        | A VC issued by a timestamp oracle that attests to the zk proof anchor |
| `proof`                                 | object   | ✅        | The standard W3C VC proof field with the holder’s signature           |

---

## 🧪 Circuit Details

This circuit proves knowledge of an event secret and cryptographically binds the proof to both the holder's DID and the specific Attendance VC `id`. This prevents the reuse of proofs across multiple VCs for the same event.

It accepts the following inputs:

- **Public Inputs**:
  - `challengeHash`: the published event hash `Poseidon(secret)`
- **Private Inputs**:
  - `secret`: the event secret revealed in-person
  - `did`: the prover's decentralised identifier (DID)
  - `attendanceId`: a UUIDv4 extracted from the VC's `id` field and converted to a field element

The circuit enforces:
1. `Poseidon(secret) == challengeHash` — proving knowledge of the event secret
2. `commitment = Poseidon(challengeHash, did, attendanceId)` — binding the proof to both the DID and the unique Attendance VC instance

The `attendanceId` is a UUIDv4 extracted from the VC's `id` field (e.g. `urn:uuid:...`) and converted to a field element (e.g. bigint) before being input into the circuit.

The resulting `commitment` is output as a public signal and serves as the anchor for timestamping and verification.

```circom
pragma circom 2.0.0;

include "lib/poseidon.circom";

template PoseidonProofOfAttendance() {
    signal input challengeHash;     // public
    signal input secret;            // private
    signal input did;               // public
    signal input attendanceId;      // public
    signal output commitment;       // public

    component h1 = Poseidon(1);
    h1.inputs[0] <== secret;
    h1.out === challengeHash;

    component h2 = Poseidon(3);
    h2.inputs[0] <== challengeHash;
    h2.inputs[1] <== did;
    h2.inputs[2] <== attendanceId;
    commitment <== h2.out;
}

component main = PoseidonProofOfAttendance();
```

---

## 🔒 Security Considerations

This Verifiable Credential model is fully off-chain and designed for decentralised, privacy-preserving verification. However, it introduces certain risks that implementers should understand:

### Attack Surface and Defences

| Threat                  | Defence                                                                               |
|-------------------------|---------------------------------------------------------------------------------------|
| Replay attacks          | Commitment = Poseidon(challengeHash, DID, attendanceId) binds proof to attendee       |
| Oracle spoofing         | Verifier must check `verificationMethod` matches known oracle key                     |
| Anchor precomputation.  | Poseidon(challengeHash, DID, attendanceId) is deterministic but unique per credential |
| Credential substitution | All values are linked by explicit checks across fields and proofs.                    |
| Oracle misissuance      | `timestampProof.credentialSubject.id` must equal Attendance VC's subject.id           |

### Privacy Implications

The commitment `Poseidon(challengeHash, DID, ShardSealCredential.Attendance.id)` is deterministic and publicly verifiable. This means:

Anyone with access to the Event VC's `challengeHash`, the holder's DID, and the Attendance VC's `id` can recompute the expected anchor.

This design enables third-party auditability and binding between the ZK proof and a specific credential, without requiring hidden fields or randomness.

The user’s DID is already public in the VC, and no additional per-attendee randomness is introduced.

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
        "@context": {
          "type": "array",
          "items": { "type": "string" }
        },
        "id": {
          "type": "string",
          "format": "uri"
        },
        "issuer": {
          "type": "string"
        },
        "issuanceDate": {
          "type": "string",
          "format": "date-time"
        },
        "type": {
          "type": "array",
          "items": { "type": "string" },
          "contains": { "const": "ShardSealCredential.Attendance" }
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
              "required": ["pi_a", "pi_b", "pi_c"],
              "properties": {
                "pi_a": { "type": "array", "items": { "type": "string" } },
                "pi_b": {
                  "type": "array",
                  "items": [
                    { "type": "array", "items": { "type": "string" } },
                    { "type": "array", "items": { "type": "string" } }
                  ]
                },
                "pi_c": { "type": "array", "items": { "type": "string" } }
              },
              "additionalProperties": true
            }
          },
          "additionalProperties": true
        },
        "timestampProof": {
          "type": "object",
          "required": ["@context", "type", "issuer", "issuanceDate", "credentialSubject", "proof"],
          "properties": {
            "@context": {
              "type": "array",
              "items": { "type": "string" }
            },
            "type": {
              "type": "array",
              "items": { "type": "string" },
              "contains": { "const": "TimestampCredential" }
            },
            "id": { "type": "string", "format": "uri" },
            "issuer": { "type": "string", "format": "uri" },
            "issuanceDate": { "type": "string", "format": "date-time" },
            "credentialSubject": {
              "type": "object",
              "required": ["anchor", "id"],
              "properties": {
                "anchor": { "type": "string" },
                "id": { "type": "string" }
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
      },
      "required": ["type", "credentialSubject", "zkProof", "timestampProof", "proof"]
    }
  ]
}
```

---

## 📝 Example Credential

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
  "display": {
    "title": "Shard Seal Credential",
    "subtitle": "Experimental use",
    "description": "This credential demonstrates a base-level Shard Seal VC without a specific type.",
    "media": {
      "type": "image/png",
      "url": "ipfs://QmExampleHash123..."
    }
  },
  "zkProof": {
    "type": "PreimageProof",
    "circuitId": "poseidon-preimage-v1",
    "publicSignals": [
      "0xdeadbeefcafebabe...",
      "0xposeidonHashOf(challengeHash,did,attendanceId)..."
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
    "id": "urn:uuid:e5d16d4f-4cbe-4ec3-a123-bd6f412d8f32",
    "issuer": "did:web:timestamp.status.im",
    "issuanceDate": "2025-05-10T08:00:00Z",
    "credentialSubject": {
      "anchor": "0x4aa1d9c4...",
      "id": "did:self:0x123456789abcdef"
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
