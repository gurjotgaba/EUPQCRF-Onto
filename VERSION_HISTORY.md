# Version history

This file records the scientific and implementation evolution of EUPQCRF-Onto. The history starts with the first retained ontology prototype.

## v1.1 — Boolean dependency prototype
- Introduced the first executable dependency representation.
- Used Boolean state variables for Cryptographic Inventory, Vendor readiness, Risk Assessment, and Migration Planning.
- Implemented five qualitative SWRL rules capturing representative dependency behaviour.
- Established the basic OWL/SWRL proof-of-concept structure later retained for development traceability.

## v1.2 — Numerical readiness prototype
- Replaced the primary Boolean demonstration with threshold-triggered numerical readiness values while retaining the Boolean rules for traceability.
- Preserved baseline Risk Assessment and Migration Planning scores and introduced separate adjusted values.
- Added readiness issues, generic remediation recommendations, and migration-readiness stages.
- Added Healthcare-specific remediation prioritisation.
- Used representative weak and positive score bands rather than a continuous scoring model.

## v1.3 — Context-aware development version
- Added Crypto-Agility as an explicit readiness element for multi-weakness analysis.
- Extended sector context beyond Healthcare to Finance and Aviation.
- Introduced sector-specific remediation-priority rules for combinations of Inventory, Vendor, and Crypto-Agility weaknesses.
- Added broader scenario and stage-validation materials.
- This version served as an intermediate development milestone and was superseded before final validation.

## v1.4 — Validated release
- Integrated Crypto-Agility into the executable dependency reasoning as an upstream condition.
- Operationalised a representative five-dimension subset centred on Cryptographic Inventory, Vendor and Supply Chain, Crypto-Agility, Risk Assessment, and Migration Planning, while retaining the broader 27-edge conceptual model across all eight EUPQCRF dimensions.
- Expanded the rule base to 32 SWRL rules.
- Corrected SWRL variable binding in the Crypto-Agility rules before formal experimentation.
- Validated representative Healthcare, Finance, and Aviation scenarios and an all-strong control.
- Validated Initial, Developing, Transition-Ready, and Advanced stage classifications using full-context stage fixtures.
- Validated stage boundaries and selected dependency thresholds.
- Recorded repeated SWRLTab/Drools execution timings for representative sector scenarios and the all-strong control.
- Documented the intermediate-band limitation of the threshold-based dependency-adjustment layer.
