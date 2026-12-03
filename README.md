# gUFO-PNG Third Edition

A gUFO specification ontology of the Portable Network Graphics (PNG) Specification (Third Edition), W3C Recommendation 24 June 2025. Namespace `https://hiltonroscoe.com/ns/gufo/png#`. Turtle prefix `png`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

Portable Network Graphics (PNG) Specification (Third Edition), W3C Recommendation 24 June 2025, <https://www.w3.org/TR/2025/REC-png-3-20250624/>. The pinned copy is `references/REC-png-3-20250624.html`. No corrigendum is in force. The reference rows are `docs/clause-map.md`, and the same rows are the comments that precede the class axioms.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the use-rules audit, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkouts `../gufo-markup` and `../gufo-rfc3629-utf8` supply the markup and UTF-8 imports. BCP 47 is cited and aligned, not imported.

Definitions in the Turtle are original wording. `png:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/REC-png-3-20250624.html
ontology/foundational.ttl
ontology/chunks.ttl
ontology/text.ttl
ontology/animation.ttl
ontology/conformance.ttl
ontology/alignment.ttl
ontology/foundational-abox.ttl
ontology/references.ttl
ontology/clauses.ttl
ontology/coverage.ttl
ontology/extracted-manifest.txt
ontology/provisions.tsv
cq/foundational-cq.ttl
docs/clause-map.md
```

This repository is ontology only. It has no Event-B machines.
