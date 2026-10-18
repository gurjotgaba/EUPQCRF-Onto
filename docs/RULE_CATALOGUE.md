# Rule catalogue — EUPQCRF-Onto v1.4

The executable artefact contains 32 SWRL rules. The rule groups below describe their intended role.

## Development-traceability Boolean rules (S1–S5)
- **S1:** incomplete Inventory -> Risk Assessment incomplete.
- **S2:** non-PQC Vendor condition -> Risk Assessment incomplete.
- **S3:** incomplete Risk Assessment -> low Migration readiness.
- **S4:** complete Inventory -> Risk Assessment complete.
- **S5:** complete Risk Assessment -> Migration readiness not low.

These rules are retained for development traceability and are not the primary numerical demonstration.

## Numerical dependency rules (S6–S10, S32)
- **S6:** Inventory score <40 -> adjusted Risk = 45.
- **S7:** Vendor PQC score <40 -> adjusted Risk = 45.
- **S8:** adjusted Risk <50 -> adjusted Migration = 50.
- **S9:** Inventory, Vendor, and Crypto-Agility scores >69 -> adjusted Risk = 70.
- **S10:** adjusted Risk >69 -> adjusted Migration = 75.
- **S32:** Crypto-Agility score <40 -> adjusted Risk = 45.

The numerical layer is threshold-triggered and representative; it is not a continuous or empirically calibrated scoring engine.

## Explainability rules (S11–S14, S21–S22)
- **S11:** weak Inventory -> `WeakInventoryIssue`.
- **S12:** weak Inventory -> `CompleteCryptoInventory`.
- **S13:** weak Vendor readiness -> `WeakVendorReadinessIssue`.
- **S14:** weak Vendor readiness -> `AssessVendorPQCReadiness`.
- **S21:** weak Crypto-Agility -> `WeakCryptoAgilityIssue`.
- **S22:** weak Crypto-Agility issue -> `ImproveCryptoAgility`.

## Migration-readiness stage rules (S15–S18)
- **S15:** adjusted Migration <60 -> Initial.
- **S16:** 60–69 -> Developing.
- **S17:** 70–84 -> Transition-Ready.
- **S18:** >=85 -> Advanced.

## Sector-priority rules (S19–S20, S23–S31)
- **S19–S20:** Healthcare priority logic.
- **S23:** Healthcare Inventory + Crypto-Agility combination with strong Vendor readiness.
- **S24–S27:** Finance multi-weakness priority logic.
- **S28–S31:** Aviation multi-weakness priority logic.

Sector rules affect priority recommendations only; they do not modify adjusted Risk, adjusted Migration, or the migration-readiness stage.
