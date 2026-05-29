# pii-student-vault-contract-profile

> **Student PII Vault Contract Profile v0.1 draft.** EdTech-specific profile of the AI Procurement Decision Card v0.2 + v0.3 vault contract — names FERPA's personally identifiable information categories (34 CFR §99.3) AND COPPA's personal-information categories (16 CFR §312.2, refreshed 2025) as concrete `data_vault_targets` field exemplars, pairs each with default `retention_envelope` rules a school district's procurement reviewer can sign without re-deriving them per vendor, and threads through the **consent_basis_declaration** field so each authorization is explicitly tied to one of the four EdTech consent doctrines (FERPA school-official exception, FERPA parent consent, COPPA school-as-agent, COPPA direct parental consent).

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. The profile at [`profile.json`](./profile.json), the canonical example at [`examples/springfield-district-tutorai.json`](./examples/springfield-district-tutorai.json).

## Why this exists

A school district reviewing an EdTech AI vendor today does the analysis four different times:

1. **FERPA review** — does the vendor qualify as a school official per 34 CFR §99.31(a)(1)(i)(B)? Which PII categories from §99.3 does the vendor see? Are directory-information disclosures opt-out compliant?
2. **COPPA review** — does the tool see under-13 students? Does school-as-agent consent (16 CFR §312.5(c)(2)) cover it, or is direct parental consent required? Has the 2025 refresh's narrower internal-operations carve-out been honored?
3. **State student-data-privacy review** — Illinois SOPPA, California AB 1584, Texas HB 18, Virginia ChAIPA, etc. Each names slightly different PII categories.
4. **Records-retention review** — what's the LEA's records-retention policy floor? Does the vendor's retention envelope reach it?

Today these four reviews land in four different documents — usually a 30-page DPA, a state-specific addendum, an internal records-retention memo, and a privacy policy attestation — and the **buyer's signature** at the end of the procurement cycle is a single signature against a single PDF that nobody can replay against the four separate review trails.

This profile gives the four reviews one common shape. The buyer's Decision Card declares which **consent basis** authorizes each `data_vault_targets[]` entry. Each entry maps to one of FERPA's seven §99.3 PII categories OR one of COPPA's ten §312.2 PI categories. The `retention_envelope[]` ties each field to a TTL + a redact-on-expiry mode + a signed deletion-proof endpoint. The vendor's runtime stays unchanged — it just reads the contract.

## What the profile asserts

A Decision Card that **conforms to this profile** declares:

- A `consent_basis_declaration[]` block naming which of the four EdTech consent doctrines authorizes each grade-range cohort.
- A `data_vault_targets[]` entry per FERPA / COPPA PII category the vendor's product collects, each tagged with its `profile_category_code`, its `consent_basis`, and the vendor's `vendor_field_treatment` (`tokenized` / `hashed` / `cleartext`).
- A `retention_envelope[]` rule per data_vault_targets entry with a TTL that meets or exceeds the LEA records-retention floor + a `redact_on_expiry` action drawn from the profile's per-category defaults.
- A `deletion_proof_uri` + `deletion_signer_key_uri` so deletion receipts append cleanly to the buyer's audit-stream.

The profile does **not**:

- Define a new schema. Decision Cards conforming to this profile are valid against [`decision-card.schema.json`](https://github.com/mizcausevic-dev/ai-procurement-decision-spec/blob/main/decision-card.schema.json) at v0.3.
- Claim FERPA, COPPA, or state-student-data-privacy compliance. Compliance is a posture established by the LEA's overall program + the state Attorney General's interpretation. This profile is *readiness scaffolding* — naming the field categories, retention defaults, and consent doctrine so the procurement signature lands in the right shape.
- Endorse a tokenization vendor. The Decision Card's vault choice stays the LEA's.

## The two PII taxonomies, side by side

### FERPA — 7 personally identifiable information categories (34 CFR §99.3)

| # | Category | Default treatment | Default TTL |
| ---: | --- | --- | --- |
| 1 | Names of the student | `tokenize` | `P7Y` |
| 2 | Names of parents or other family members | `tokenize` | `P7Y` |
| 3 | Address of the student or student's family | `tokenize` | `P7Y` |
| 4 | Personal identifier (SSN, student ID, biometric) | `tokenize` | `P7Y` |
| 5 | Indirect identifier (DOB, place of birth, mother's maiden name) | `hash` | `P7Y` |
| 6 | Other linkable information | `tokenize` | `P7Y` |
| 7 | Information requested by someone reasonably believed to know the student | `purge` | `P30D` |

### COPPA — 10 personal-information categories (16 CFR §312.2, 2025 refresh)

| # | Category | Default treatment | Default TTL |
| ---: | --- | --- | --- |
| 1 | First and last name | `tokenize` | `P7Y` |
| 2 | Home or physical address | `tokenize` | `P7Y` |
| 3 | Online contact (email, IM, VOIP) | `purge` | `P30D` |
| 4 | Screen or username (when functions as contact) | `tokenize` | `P7Y` |
| 5 | Telephone number | `purge` | `P30D` |
| 6 | Social Security number | `tokenize` | `P7Y` |
| 7 | Persistent identifier (cookies, IP, device ID, biometric, gov ID, inferences — **2025 refresh** narrows internal-operations carve-out) | `hash` | `P30D` |
| 8 | Photograph, video, or audio file with child's image or voice | `tokenize` | `P7Y` |
| 9 | Geolocation sufficient to identify street + city | `tokenize` | `P30D` |
| 10 | Vendor-collected info combined with identifier | `tokenize` | `P7Y` |

The full per-category rationale lives in [`profile.json`](./profile.json).

## Four consent doctrines

| Code | Doctrine | Citation | When it applies |
| --- | --- | --- | --- |
| `ferpa-school-official` | FERPA school-official exception | 34 CFR §99.31(a)(1)(i)(B) | Vendor under direct LEA control + limited to legitimate educational interest. No records-of-disclosure required per §99.32(d)(2). |
| `ferpa-parent-consent` | FERPA written parent consent | 34 CFR §99.30 | Any disclosure outside the school-official exception scope. |
| `coppa-school-as-agent` | COPPA school-as-agent consent | 16 CFR §312.5(c)(2) | Under-13 students; LEA-managed deployment for FTC-defined educational purposes only. NOT valid for vendor commercial use. |
| `coppa-direct-parental-consent` | COPPA verifiable parental consent | 16 CFR §312.5(b) | Under-13 students where school-as-agent doesn't cover the use. |

A district deploying AI tooling across grades 6-12 typically declares **two** consent bases — `coppa-school-as-agent` for K-7 cohort (under-13) and `ferpa-school-official` for grade 8+. The [`springfield-district-tutorai.json`](./examples/springfield-district-tutorai.json) example shows this.

## Example

[`examples/springfield-district-tutorai.json`](./examples/springfield-district-tutorai.json) — a canonical Decision Card for Springfield Public Schools' 2026 deployment of VendorY TutorAI v3.4 across grades 6-12 mathematics. Shows:

- Dual `consent_basis_declaration[]` (school-as-agent for K-7, school-official for 8-12).
- Seven `data_vault_targets[]` entries spanning student name + state ID + DOB + address + IP + city-level geolocation, each tagged with its profile category code + vendor treatment.
- Three `retention_envelope[]` rules (the long-retention name + the two 30-day-TTL persistent-identifier + geolocation fields per the 2025 COPPA refresh).
- An `approved-with-conditions` decision with three conditions: SOPPA addendum countersigned before deployment, vault implementation verified by Springfield IT, vendor attestation of no-commercial-use for under-13.

## Composes with

| Repo | Role |
| --- | --- |
| [`ai-procurement-decision-spec`](https://github.com/mizcausevic-dev/ai-procurement-decision-spec) | The base spec this profile extends (v0.3 with vault contract + retention envelope) |
| [`phi-vault-contract-profile`](https://github.com/mizcausevic-dev/phi-vault-contract-profile) | Sibling HealthTech profile — same Decision Card spec, HIPAA's 18 identifiers instead of FERPA/COPPA categories |
| [`ferpa-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/ferpa-readiness-evidence-bundle) | Sibling EdTech profile — names FERPA's disclosure-exception evidence requirements |
| [`student-data-access-audit-stream`](https://github.com/mizcausevic-dev/student-data-access-audit-stream) | Sibling EdTech repo — the audit-stream ledger that records each AI tool's student-record access against this Decision Card |
| [`ai-student-record-incident-card-profile`](https://github.com/mizcausevic-dev/ai-student-record-incident-card-profile) | When a vault breach or unauthorized disclosure occurs, the Incident Card profile is the right artifact |
| [`student-ai-disclosure-spec`](https://github.com/mizcausevic-dev/student-ai-disclosure-spec) | The base EdTech disclosure spec covers vendor-side disclosure; this profile covers buyer-side authorization |
| [`classroom-ai-aup-spec`](https://github.com/mizcausevic-dev/classroom-ai-aup-spec) | District AUP under which the deployment is governed |

## Compliance posture

EdTech-readiness scaffolding for AI procurement vault-contract evidence. The profile and its examples support a district's program toward FERPA readiness (34 CFR Part 99), COPPA readiness (16 CFR Part 312, including the 2025 refresh), state student-data-privacy law alignment (Illinois SOPPA, California AB 1584, Texas HB 18, Virginia ChAIPA, NY ED Law 2-d, and 40+ others), and US ED Privacy Technical Assistance Center (PTAC) guidance — does not by itself establish compliance with any of them. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "FERPA-compliant" or "COPPA-certified" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE). Spec/profile repos in the Suite are MIT-licensed so adopters can implement freely; reference implementations are AGPL-3.0.
