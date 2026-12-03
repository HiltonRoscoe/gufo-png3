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
eventb/                        Camille refinements and coverage rows
skills/eventb-spec-reading/
```

## Event-B

Camille text under `eventb/` is the behavioral source. The Rodin job translates it and discharges the proof obligations. A Rodin save is not committed. The ontology modules do not import the Event-B coverage vocabulary.

`eventb/filter-reconstruction/` is decoder reconstruction of one nonempty scanline. It is enabled only for filter method 0 and one of the five filter types, and it stores the reconstructed line. `eventb/filter-apply/` is the encoder applying one of those types. The byte formulas are recorded; this fragment has no integer operators.

`eventb/pass-extraction/` is encoder extraction for method 0 and for each Adam7 pass, including an empty pass. `eventb/interlace-read/` is the decoder reading those same methods. The pass coordinates are recorded.

`eventb/critical-admit/` admits a datastream only when no critical fault is present. An unknown critical chunk has no admission event. Recovery versus a hard stop has no single after-state and is recorded.
