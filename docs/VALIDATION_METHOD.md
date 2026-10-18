# Validation method

## 1. Structural inspection
The corrected v1.4 master ontology was opened in Protégé and the expected classes, properties, individuals, and SWRL rules S1–S32 were inspected.

## 2. OWL consistency
HermiT 1.4.3.456 does not support the SWRL comparison built-ins used in the rule base. OWL consistency was therefore checked on a SWRL-free copy of the ontology. No inconsistency or unexpected unsatisfiable-class error was observed.

## 3. SWRL execution
SWRL rules were executed using the SWRLTab/Drools workflow:
1. OWL+SWRL -> Drools
2. Run Drools
3. Drools -> OWL

## 4. Functional scenarios
Representative scenarios covered Healthcare, Finance, Aviation, single/multiple weaknesses, and an all-strong control. The central three-sector comparison used the same Inventory + Vendor + Crypto-Agility weak profile and verified different sector-specific priority recommendations.

## 5. Stage validation
Four full-context validation fixtures tested representative adjusted Migration values for Initial, Developing, Transition-Ready, and Advanced. Nine additional tests checked stage boundaries at 59/60/61, 69/70/71, and 84/85/86.

## 6. Dependency thresholds
Selected tests examined the weak threshold around 40 and the strong threshold around 70. An intermediate-band gap was observed at Inventory = 40, where neither weak nor strong dependency-adjustment conditions fired.

## 7. Timing
Healthcare IVA, Finance IVA, Aviation IVA, and the all-strong control were each executed three times. Export, Drools execution, and materialisation times were recorded. Medians are reported descriptively; timing differences are not interpreted as sector-specific performance effects.
