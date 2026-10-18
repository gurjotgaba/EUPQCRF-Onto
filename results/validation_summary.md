# Validation summary

## Main functional findings
- The v1.4 corrected rule base executed successfully through SWRLTab/Drools.
- Healthcare IVA produced adjusted Risk 45, adjusted Migration 50, Initial stage, all three readiness issues/actions, and `PrioritiseCryptoInventory`.
- With the same all-three-weak profile, Finance produced `PrioritiseCryptoAgility` and Aviation produced `PrioritiseVendorAssessment`, demonstrating context-aware remediation prioritisation while preserving the same underlying readiness state.
- The all-strong control produced adjusted Risk 70, adjusted Migration 75, Transition-Ready, with no weak issue/action/priority outputs.
- Full-context fixtures validated all four migration-readiness stages.
- Stage-boundary tests passed at 59/60/61, 69/70/71, and 84/85/86.
- The strong upstream threshold behaved as intended at 69/70/71.
- Inventory = 40 demonstrated the documented intermediate-band limitation: neither weak nor strong dependency-adjustment rules fired, so no new adjusted score/stage was generated.

## Timing medians
| Scenario | Export | Drools | Materialisation | Total |
|---|---:|---:|---:|---:|
| Healthcare IVA | 505 ms | 225 ms | 23 ms | 776 ms |
| Finance IVA | 475 ms | 99 ms | 6 ms | 599 ms |
| Aviation IVA | 476 ms | 93 ms | 9 ms | 578 ms |
| All-Strong | 493 ms | 78 ms | 7 ms | 577 ms |

The IVA scenarios each produced 186 inferred axioms in the recorded runs; the all-strong control produced 179. Timing differences are reported descriptively and are not interpreted as sector-performance effects.
