```json
{
  "ShardSealCredential": {
    "description": "Base type for all Shard Seal credentials.",
    "schema": "https://example.org/schemas/shardseal/base.json",
    "context": "https://example.org/contexts/shardseal/v1",
    "extends": ["VerifiableCredential"]
  },
  "ShardSealCredential.Attendance": {
    "description": "Issued to participants who completed a proof-of-attendance challenge for a given event.",
    "schema": "https://example.org/schemas/shardseal/attendance.json",
    "context": "https://example.org/contexts/shardseal/attendance-v1",
    "extends": ["ShardSealCredential"]
  },
  "ShardSealCredential.Deployment": {
    "description": "Issued for contributing to a meaningful code or configuration deployment.",
    "schema": "https://example.org/schemas/shardseal/deployment.json",
    "context": "https://example.org/contexts/shardseal/deployment-v1",
    "extends": ["ShardSealCredential"]
  },
  "ShardSealCredential.Event": {
    "description": "Defines a time-bounded event, optionally with a challenge for proof of attendance.",
    "schema": "https://example.org/schemas/shardseal/event.json",
    "context": "https://example.org/contexts/shardseal/event-v1",
    "extends": ["ShardSealCredential"]
  },
  "ShardSealCredential.Kudos": {
    "description": "Issued as peer or lead appreciation for valuable contributions or support.",
    "schema": "https://example.org/schemas/shardseal/kudos.json",
    "context": "https://example.org/contexts/shardseal/kudos-v1",
    "extends": ["ShardSealCredential"],
    "kudosTags": ["General", "Impact", "Steward", "Catalyst", "Mentor"]
  },
  "ShardSealCredential.Surge": {
    "description": "Issued for participation in extra-programmatic initiatives, such as onboarding or internal programs.",
    "schema": "https://example.org/schemas/shardseal/surge.json",
    "context": "https://example.org/contexts/shardseal/surge-v1",
    "extends": ["ShardSealCredential"]
  },
  "ShardSealCredential.Tenure": {
    "description": "Issued for sustained contribution over a defined period (e.g. 6 months, 1 year).",
    "schema": "https://example.org/schemas/shardseal/tenure.json",
    "context": "https://example.org/contexts/shardseal/tenure-v1",
    "extends": ["ShardSealCredential"]
  }
}

```