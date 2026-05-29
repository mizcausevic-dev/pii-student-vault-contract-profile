# Changelog

All notable changes to the Student PII Vault Contract Profile.

## [0.1] — 2026-05-29

### Added

- Initial draft profile (`profile.json`).
- FERPA 34 CFR §99.3 — 7 PII categories with per-category default treatment + TTL + rationale.
- COPPA 16 CFR §312.2 — 10 PI categories per the FTC's December 2024 final rule (2025 refresh), including the narrowed internal-operations carve-out for persistent identifiers.
- Four-doctrine `consent_basis_taxonomy` covering FERPA school-official exception, FERPA parent consent, COPPA school-as-agent, COPPA direct parental consent, FERPA directory-information, and judicial-order disclosures.
- Deletion-proof convention pointing at `/.well-known/keys/retention-signer.json` for ed25519-signed deletion receipts.
- Canonical example: Springfield Public Schools' approval-with-conditions for VendorY TutorAI v3.4 across grades 6-12 mathematics, showing dual consent basis (school-as-agent for K-7, school-official for 8-12) and three retention-envelope rules.
- Standing public-language guardrail embedded in `profile.json.language_guardrail`.

### Not yet

- State-by-state mapping — Illinois SOPPA, California AB 1584, Texas HB 18, Virginia ChAIPA, NY ED Law 2-d, IL Biometric Information Privacy Act overlay. Currently the profile names the federal floor; state-tracker repo (`state-ai-disclosure-state-tracker`) carries the per-state field requirements separately.
- IEP / 504-specific extensions (planned Phase 2 — pairs with `ai-student-record-incident-card-profile`'s IDEA/Section 504 branch).
- Spanish + multi-language consent-form translation references (Phase 2).
