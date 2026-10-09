# OntoClean in the MLIPs Ontology

The MLIPs Ontology carries an explicit meta-categorisation layer: **every one of its 36 classes is annotated with exactly one OntoClean-style meta-category**. This page explains what that layer is, which choices were made, how to check it, and what is still open.

## Background

OntoClean (Guarino and Welty) evaluates a taxonomy not by what its classes mean but by the behaviour of their instances, using four meta-properties:

- **Rigidity (R)** — must an instance belong to the class for as long as it exists? `+R` rigid, `~R` anti-rigid (no instance belongs to it essentially), `-R` non-rigid.
- **Identity (I)** — does the class supply a criterion for telling two of its instances apart? `+I` supplies one, `-I` does not.
- **Unity (U)** — is each instance a whole, under a single principle of unity? `+U` yes, `-U` no.
- **Dependence (D)** — must an instance of the class co-exist with some other entity? `+D` dependent, `-D` independent.

The payoff is a set of constraints on subsumption that catch modelling errors mechanically, independent of domain knowledge. Four of them are checked here:

1. An anti-rigid class cannot subsume a rigid one (`~R` cannot subsume `+R`).
2. A class with no identity criterion of its own cannot subsume one that has one (`-I` cannot subsume `+I`).
3. A class without unity cannot subsume one with unity (`-U` cannot subsume `+U`).
4. A dependent class cannot subsume an independent one (`+D` cannot subsume `-D`).

## How this ontology applies it

Rather than annotate each class with four separate meta-properties, the ontology defines a small vocabulary of **named meta-categories**, each bundling one complete R/I/U/D profile, and attaches one of them per class. The machinery is three terms in the `module/metasort` module:

- `mlips:MetaSort` — the class of meta-categories.
- `mlips:metaSort` — an `owl:AnnotationProperty` with domain `owl:Class` and range `mlips:MetaSort`, attaching a meta-category to a class.
- four named individuals of `mlips:MetaSort`, below.

Using an annotation property keeps the layer outside the OWL DL domain axioms: it documents and licenses review without adding entailments, and a reasoner over the domain schema is unaffected by it.

| Meta-category | Profile | Reading |
|---|---|---|
| `mlips:Sortal` | `+R +I +U -D` | carries its own identity criteria, rigid, has unity, not externally dependent |
| `mlips:SubordinateSortal` | `+R +I +U +D` | rigid and identity-bearing, but its instances depend existentially on a parent entity |
| `mlips:Role` | `~R -I -U +D` | roles played by sortal individuals, identity inherited from the carrier, existentially dependent on it |
| `mlips:ReifiedRelation` | `~R -I -U +D` | reifies an n-ary relation between sortals; instances have no identity outside their relata |

`Role` and `ReifiedRelation` share a profile; they are kept distinct because they document different modelling intents, and only the second is in use (see [Open points](#open-points)).

## The assignment

| Meta-category | Classes |
|---|---|
| Sortal | 25 |
| Subordinate Sortal | 5 |
| Reified Relation | 6 |
| Role | 0 |
| **Total** | **36** |

**Sortal (25).** `ArchitecturalHyperparameter`, `AtomicConfiguration`, `AtomicEnvironmentDescriptor`, `BenchmarkStudy`, `CoveredProperty`, `DatasetProvenance`, `DftBasisSet`, `FunctionalForm`, `Hyperparameter`, `Library`, `LossFunction`, `MLIPMethod`, `MaterialSystem`, `MetaSort`, `MetricProperty`, `MetricType`, `PhysicalHyperparameter`, `PseudopotentialType`, `SamplingStrategy`, `SimulationType`, `TrainedModel`, `TrainingDataset`, `TrainingHyperparameter`, `WfMethod`, `XCFunctional`.

**Subordinate Sortal (5).** `DFTCalculation`, `Implementation`, `MLIPRun`, `ReferenceCalculation`, `WaveFunctionCalculation`. Each is a rigid, identity-bearing entity that cannot exist on its own: an `Implementation` exists only as an implementation of some method in some library, an `MLIPRun` only as the fitting of some method on some dataset, a `ReferenceCalculation` only as the calculation that produced some dataset's labels.

**Reified Relation (6).** `AccuracyMetric`, `BenchmarkResult`, `DFTSettings`, `HyperparameterSetting`, `ReferenceSettings`, `WaveFunctionSettings`. These exist because the underlying relations are n-ary and RDF is not: a `BenchmarkResult` is really a (model, material, metric) tuple, a `HyperparameterSetting` a (run, hyperparameter, value) tuple, and `DFTSettings` bundles the parameters of one calculation. Identifying such a node independently of its relata would be meaningless, hence `-I`.

Note that `MetaSort` itself is annotated as a sortal, so the layer classifies its own vocabulary.

## Reading a reified relation

The reified relations are the smallest group of classes and the largest part of the data: the three most populous classes in the live graph are all reified relations — `HyperparameterSetting` (3,432 instances), `AccuracyMetric` (2,051), and `BenchmarkResult` (1,170). That combination deserves to be stated plainly, because a `-I` class really is harder to read than a sortal. There is nothing to inspect *inside* a `BenchmarkResult`; its IRI is an artefact of encoding rather than a name for anything in the world, and a document view that presents it like a sortal invites the reader to look for an essence that is not there.

A reified relation is read through its edges instead. For `BenchmarkResult` the tuple is recovered as: `mlips:evaluatesModel` (which `TrainedModel`), `mlips:targetMaterial` (on which `MaterialSystem`), `mlips:hasAccuracyMetric` (with which `AccuracyMetric` values), and `mlips:isResultOf` (within which `BenchmarkStudy`). The two shortcut properties `mlips:usesAlgorithm` and `mlips:usesTrainingData` exist for results that are reported without a resolvable run. Take those edges away and nothing remains, which is precisely what `-I` and `-U` record.

This was noted in an annotation left on the term itself on 2026-10-09: that `BenchmarkResult` is difficult to understand because its sort is a reified relation, and that reified relations may be worth presenting differently. The modelling is not what is in question — the underlying relation genuinely is n-ary, and RDF is binary — so this is a presentation question about the document view, and it is open.

## Subsumption is clean

The ontology asserts seven `rdfs:subClassOf` relations between its own classes, and **every one stays inside a single meta-category**, so none of the four constraints above can be violated:

| Subclass | Superclass | Meta-categories |
|---|---|---|
| `ArchitecturalHyperparameter` | `Hyperparameter` | Sortal <: Sortal |
| `PhysicalHyperparameter` | `Hyperparameter` | Sortal <: Sortal |
| `TrainingHyperparameter` | `Hyperparameter` | Sortal <: Sortal |
| `DFTCalculation` | `ReferenceCalculation` | Subordinate Sortal <: Subordinate Sortal |
| `WaveFunctionCalculation` | `ReferenceCalculation` | Subordinate Sortal <: Subordinate Sortal |
| `DFTSettings` | `ReferenceSettings` | Reified Relation <: Reified Relation |
| `WaveFunctionSettings` | `ReferenceSettings` | Reified Relation <: Reified Relation |

That the hierarchy is shallow is itself a consequence of taking the constraints seriously: the temptation to hang a reified relation under a sortal (for instance to make `BenchmarkResult` a kind of `BenchmarkStudy`, or `HyperparameterSetting` a kind of `Hyperparameter`) is exactly what rule 2 forbids, and those links are absent.

## Checking it yourself

Against the live endpoint, the distribution of meta-categories:

```sparql
PREFIX mlips: <https://w3id.org/mlips#>

SELECT ?metaSort (COUNT(DISTINCT ?class) AS ?classes) WHERE {
  ?class mlips:metaSort ?metaSort .
}
GROUP BY ?metaSort ORDER BY DESC(?classes)
```

Any class that is missing the annotation — the check that must stay empty as the schema grows:

```sparql
PREFIX mlips: <https://w3id.org/mlips#>
PREFIX owl:   <http://www.w3.org/2002/07/owl#>

SELECT ?class WHERE {
  ?class a owl:Class .
  FILTER(STRSTARTS(STR(?class), "https://w3id.org/mlips#"))
  FILTER NOT EXISTS { ?class mlips:metaSort ?any }
}
```

Subsumption pairs that cross a meta-category boundary — review each hit against the four constraints:

```sparql
PREFIX mlips: <https://w3id.org/mlips#>
PREFIX rdfs:  <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?sub ?subSort ?super ?superSort WHERE {
  ?sub rdfs:subClassOf ?super .
  ?sub   mlips:metaSort ?subSort .
  ?super mlips:metaSort ?superSort .
  FILTER(?subSort != ?superSort)
}
```

## Adding or changing a class

1. Decide the profile before the label. Ask whether an instance could stop being one without ceasing to exist (rigidity), whether you could tell two instances apart without looking at what they relate (identity), and whether it could exist with nothing else around (dependence).
2. If the answer to the identity question is "no", you are describing a reified relation or a role, not a sortal — name it accordingly and do not place it under a sortal.
3. Add exactly one `mlips:metaSort` annotation in `artifacts/ontology/mlips.source.xhtml`, never in the generated OWL or Turtle.
4. Re-run the checks above; the missing-annotation query must return nothing, and the boundary-crossing query must return nothing or a hit you can justify against the four constraints.

## Open points

These are known and deliberate, recorded here so they are not rediscovered as bugs:

- **`Role` is declared but unused.** No class is annotated with it. Roles do appear in the domain informally — a dataset acts as a training set in one study and a test set in another, a method plays the reference-method role in a comparison — but none of this is currently modelled as a role class. The open decision is whether to introduce such classes or to drop `Role` from the vocabulary; it is tracked with the other uninstantiated-class decisions for v0.2.0. Until then, `mlips:MetaSort`'s own comment, which says its four individuals "exhaustively partition the schema", overstates the case: the annotation is total (every class has exactly one) but the `Role` block is empty.
- **The reduced scheme loses expressivity.** Bundling R/I/U/D into four named profiles cannot express profiles outside those four, and the distinction OntoClean draws between anti-rigid (`~R`) and merely non-rigid (`-R`) is not available. No class has needed a fifth profile so far.
- **Identity criteria are annotated, not stated.** `+I` records that a class supplies a criterion; it does not say what the criterion is. The candidate identifiers per class, and the duplicate instances that result from not yet enforcing them, are documented separately in `artifacts/kg/IDENTITY.md`, with the method-identity convention in `artifacts/kg/METHODS.md`.
- **Dependence is not axiomatised.** `+D` is documentation; no OWL cardinality axiom forces a dependent instance to be linked to its carrier. SHACL shapes, not the meta-categorisation, are where such a constraint would go.
- **Classes defined elsewhere are out of scope.** The six reused external classes (`qudt:Unit`, `mls:Algorithm`, `mls:Run`, `schema:Organization`, `schema:Person`, `schema:ScholarlyArticle`) and the companion `cq:CompetencyQuestion` vocabulary carry no `mlips:metaSort`. Annotating a class defined elsewhere would assert a meta-category on someone else's term, so the layer is confined to the 36 classes this ontology defines.
- **Four classes have no instances.** `AtomicConfiguration`, `ArchitecturalHyperparameter`, `PhysicalHyperparameter`, and `TrainingHyperparameter` are annotated as sortals but are empty in the live graph: hyperparameters are instantiated against the parent `Hyperparameter` (243 instances) rather than its three subclasses, and `AtomicConfiguration` is present for alignment with CMSO's `AtomicStructure` but is exercised by no competency question. Whether to keep, justify, or drop each of them is an open v0.2.0 decision. An empty sortal is not an OntoClean violation — the meta-category constrains what instances *would* behave like — but it is a sign that the class is carrying no weight.

## References

- Nicola Guarino and Christopher Welty. *An Overview of OntoClean.* In Handbook on Ontologies, Springer, 2004.
- Nicola Guarino and Christopher Welty. *Evaluating ontological decisions with OntoClean.* Communications of the ACM 45(2), 2002.
