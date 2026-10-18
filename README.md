# EUPQCRF-Onto v1.4

EUPQCRF-Onto is an ontology-driven, dependency- and context-aware proof of concept for post-quantum cryptography readiness assessment. It extends the EUPQCRF foundation model by representing selected inter-dimensional dependencies, explainable readiness issues/actions, migration-readiness stages, and sector-aware remediation priorities.

## Release scope
The broader conceptual model contains eight readiness dimensions and 27 retained directed dependencies. This release operationalises a representative five-dimension subset centred on Cryptographic Inventory, Vendor and Supply Chain, Crypto-Agility, Risk Assessment, and Migration Planning.

Sector-aware prioritisation is demonstrated for Healthcare, Finance, and Aviation. Sector context changes remediation priority, not adjusted readiness scores or migration-readiness stages.

## Repository structure
- `ontology/` — v1.4 master ontology in RDF/XML and Turtle.
- `scenarios/` — representative validated organisational scenarios.
- `validation/stages/` — four full-context stage-classification fixtures.
- `validation/stage_boundaries/` — nine stage-boundary tests.
- `validation/dependency_thresholds/` — selected weak/strong dependency-threshold tests.
- `validation/owl_consistency/` — SWRL-free OWL copy for HermiT consistency checking.
- `results/` — observed validation and timing results.
- `docs/` — rule catalogue, conceptual alignment, validation method, environment, limitations, and conceptual-network reference.

## Opening the ontology
Protégé 5.6.9 was used during validation. Open either:
- `ontology/EUPQCRF_Onto_v1.4_master.rdf`, or
- `ontology/EUPQCRF_Onto_v1.4_master.ttl`.

## Running SWRL rules
Using SWRLTab:
1. Open a clean scenario file.
2. Select `OWL+SWRL -> Drools`.
3. Select `Run Drools`.
4. Select `Drools -> OWL`.
5. Inspect the organisation individual for adjusted scores, stage, issues, recommended actions, and priority recommendation.

A clean scenario file should be reopened for each independent run because materialised SWRL assertions persist.

## Representative three-sector comparison
For the all-three-weak Inventory + Vendor + Crypto-Agility profile:
- Healthcare -> `PrioritiseCryptoInventory`
- Finance -> `PrioritiseCryptoAgility`
- Aviation -> `PrioritiseVendorAssessment`

The underlying dependency-adjusted weak-state result remains the same; sector context affects only the remediation priority.

## OWL consistency
HermiT 1.4.3.456 does not support the SWRL comparison built-ins used by the rule base. Use the SWRL-free file in `validation/owl_consistency/` for OWL consistency checking. SWRL rules are operationally executed using SWRLTab/Drools.

## Validation status
See `results/validation_summary.md` and `results/observed_vs_expected.csv`.

## Limitations
The dependency-adjustment rules are representative threshold-based rules, not a continuous calibrated scoring model. Intermediate upstream values can fall outside both the weak and strong bands. See `docs/LIMITATIONS.md`.

## Citation
GitHub-compatible citation metadata is provided in `CITATION.cff`. Update the preferred citation when the associated article receives its final bibliographic details or DOI.

## Licence
Released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). See `LICENSE`.
