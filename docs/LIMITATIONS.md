# Known limitations

- The executable artefact operationalises a representative subset of the broader 27-edge conceptual dependency model.
- Numerical dependency rules use prototype threshold bands and fixed representative outputs; they are not empirically calibrated continuous functions.
- Intermediate upstream values that satisfy neither the weak (<40) nor strong (>69) representative conditions may not generate a new adjusted Risk value. Without an adjusted Risk/Migration value, the dependency cascade may not infer a migration-readiness stage.
- The stage classifier itself covers the complete integer adjusted-Migration range once an adjusted value is available.
- Sector-specific priority rules are prototype design rules informed by sector context and require future expert and empirical validation.
- The demonstration scenarios are controlled research fixtures and are not measurements from real organisations.
- HermiT does not execute the SWRL comparison built-ins used here; OWL consistency and SWRL operational reasoning are therefore validated separately.
