# MLIPs Ontology

The MLIPs Ontology is an OWL 2 ontology and companion knowledge graph for describing **machine learning interatomic potentials** (MLIPs): the method families and the hyperparameters they accept, the training datasets they are fitted to together with the first-principles provenance of the reference labels, the published benchmarks that report their accuracy, and the simulation types each potential supports. The namespace is `https://w3id.org/mlips#`; instance IRIs are minted under `https://w3id.org/mlips/entity/`. The current release is **0.1.2**, licensed **CC BY 4.0**.

This wiki is contributor-facing documentation: the design decisions behind the resource and the conventions you need in order to change it. The authoritative term-by-term reference is the generated ontology document served from the namespace IRI, not this wiki.

## Pages

- [[Meta-categorisation]] — the meta-categorisation layer: why every class carries a sortal / subordinate-sortal / role / reified-relation annotation, and the subsumption discipline that follows from it.
- [[Registries]] — shared identity for methods, pretrained models and data sets: the registry CSV files, the generated files under `artifacts/kg/shared/` (`methods.ttl`, `datasets.ttl`, `origin-papers.ttl`) and how they link to the per-paper files.
- [[Class-mlips:Hyperparameter]] — per-class notes.

## Schema at a glance

36 classes of its own and 88 properties (56 object, 31 datatype, 1 annotation), organised into five modules. Six further classes are reused from external vocabularies rather than defined here: `qudt:Unit`, `mls:Algorithm`, `mls:Run`, `schema:Organization`, `schema:Person`, and `schema:ScholarlyArticle`. A seventh, `cq:CompetencyQuestion`, belongs to the project's own companion competency-question vocabulary (`https://w3id.org/mlips/cq#`), kept separate from the domain ontology because competency questions are metadata *about* the ontology rather than MLIP domain concepts.

| Module | IRI suffix | Covers |
|---|---|---|
| Algorithm | `module/algorithm` | the potential itself: functional form, atomic-environment descriptor, hyperparameters, loss function, implementing software |
| Training Data | `module/training` | the reference data: datasets, configurations, covered properties, sampling strategy, DFT and wave-function provenance |
| Benchmark | `module/benchmark` | how accuracy is reported: studies, trained models, target materials, per-property accuracy metrics |
| Cross-Module Properties | `module/cross` | the links that tie a run to its method and the model it produces, so a benchmark result traces back to its training data |
| Meta-categorisation | `module/metasort` | the OntoClean-style annotation layer — see [[Meta-categorisation]] |

## Where things live

The schema's **source of truth is XHTML+RDFa**; OWL and Turtle are generated from it and must never be hand-edited. The per-paper knowledge graph is the opposite: it is RDF-native.

| Artefact | Path | Status |
|---|---|---|
| Schema source | `artifacts/ontology/mlips.source.xhtml` | **edit here** |
| Published ontology document | `artifacts/ontology/mlips.xhtml` | generated |
| OWL / Turtle serialisations | `artifacts/ontology/mlips.owl`, `mlips.ttl` | generated |
| Per-paper knowledge graph | `artifacts/kg/papers/<id>.ttl` | RDF-native, one file per paper |
| Controlled vocabulary | `artifacts/kg/mlips-vocab.ttl` | RDF-native |
| Competency questions | `artifacts/kg/cq.ttl` | source of truth; the `.rq` files are generated from it |
| SPARQL realisations | `artifacts/kg/cq-queries/cq01..cq10.rq` | generated, byte-parity gated |
| SHACL shapes | `artifacts/shapes/mlips-shapes.ttl` | hand-maintained |

After changing the schema or the knowledge graph, re-run the round-trip check (`artifacts/kg/check-roundtrip.sh`) and the competency-question harness (`artifacts/kg/cq-queries/run-all.sh`). Makefile targets and the XHTML→OWL/TTL pipeline are documented in `README.md`.

## The live service

The resource is served as a SPARQL endpoint with a browsable document view:

- SPARQL: `https://kg.informatik.uni-stuttgart.de/mlips/_ds/mlips/_sparql`
- Dataset browser: `https://kg.informatik.uni-stuttgart.de/mlips/_ds/mlips/`

Content is split across nine named graphs so that provenance boundaries are also graph boundaries — in particular, triples asserted from papers (`graph/kg`) are kept apart from triples derived by the server (`graph/computed`) and from metadata extracted out of dataset artefacts (`graph/datasets`).

| Named graph | Triples | Content |
|---|---|---|
| `https://w3id.org/mlips/graph/kg` | 57,387 | per-paper knowledge graph |
| `…/graph/computed` | 32,016 | server-derived inferences |
| `…/graph/labels` | 6,430 | generated `rdfs:label` values |
| `…/graph/wikidata` | 1,785 | materialised Wikidata type snapshot |
| `…/graph/schema` | 1,098 | the ontology itself |
| `…/graph/datasets` | 509 | metadata extracted from dataset artefacts |
| `…/graph/vocab` | 376 | controlled vocabulary |
| `…/graph/cq` | 95 | competency questions as RDF |
| `…/graph/annotations` | 10 | W3C Web Annotation notes left on ontology terms in the document view |

Counts are from 2026-10-09 and total 99,706 triples.

## Knowledge graph coverage

As of 2026-10-09 the graph covers 198 scholarly articles, 64 MLIP methods, 449 training datasets, and 2,051 accuracy metrics.

**Please read this before using the numbers.** 20 of the 198 papers were encoded by hand and reviewed. The remaining 178 were added in an automated extraction run on 2026-10-09, at a median of about one minute per paper, from the extracted text of each PDF and without consulting supplementary material. Those values have **not yet been audited against the source papers**, so individual figures may be wrong and should be checked against the cited article before being relied on. Entity identity outside method names is also still being consolidated: persons, materials, and datasets are not yet reconciled to shared identifiers, so cross-paper counts over them under-merge duplicates. See `artifacts/kg/IDENTITY.md` and `artifacts/kg/METHODS.md`.

## Competency questions

Ten competency questions (CQ1–CQ10) define what the ontology is meant to answer, and each is paired with a SPARQL realisation. They are modelled as RDF in `artifacts/kg/cq.ttl`, which is the source: the `.rq` files under `artifacts/kg/cq-queries/` are generated from it under a byte-parity gate, so edit the Turtle and regenerate rather than editing the queries.

CQ6, CQ7, and CQ9 deliberately traverse the asserted `mlips:MLIPRun` edges instead of the inferred `mlips:trainedWith` property chain, so that they return rows against a plain SPARQL endpoint with no OWL reasoner attached.

## Citing and reusing

Citation metadata is maintained in `CITATION.cff` (mirrored in `codemeta.json`). The ontology is CC BY 4.0. Each release is tagged, and the version IRI `https://w3id.org/mlips/0.1.2` identifies the current one.

This GitHub repository is the published mirror of the resource; development happens in an internal canonical repository and is mirrored here.
