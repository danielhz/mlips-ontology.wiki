# Meta-categorisation in the MLIPs Ontology

The MLIPs Ontology carries an explicit meta-categorisation layer: each of its classes is annotated with exactly one *meta-category*. This page explains what that layer is, why it is there, which choices were made, how to check it, and what is still open. The four meta-properties it rests on come from OntoClean; the vocabulary for the classes that form the base of the ontology — *kinds* and *subkinds* — comes from UFO and OntoUML.

## Why to use meta-categories?

The ontology describes a hyperparameter twice over, and the two descriptions are easy to conflate. The first description, `mlips:Hyperparameter`, is the parameter a method declares: it has a name, a datatype, a permitted range and, where one is given, a default. For example, the cutoff radius is an `mlips:Hyperparameter` that the method [MTP (Moment Tensor Potential)](https://w3id.org/mlips/entity/MTP) declares, and it is one whether or not anybody ever fits a potential with it. The second description, `mlips:HyperparameterSetting`, is the choice made in one fitting run: that this run used that cutoff radius, at this value. In English a setting is a hyperparameter, so the pull towards writing `mlips:HyperparameterSetting rdfs:subClassOf mlips:Hyperparameter` is strong. Nothing in OWL objects, a reasoner stays satisfied, and the taxonomy looks better organised for it.

It would nevertheless be wrong, and nothing in the data would signal the error. Take the cutoff radius, [`mlips:cutoffRadius`](https://w3id.org/mlips#cutoffRadius). As a declaration it has the name `cutoff_radius`, takes a double, and carries `mlips:minValue` 0 and `mlips:maxValue` 12 — the range, in ångström, that MTP and the other methods declaring it will accept. One run fitted an ensemble of MTPs to bcc molybdenum and chose 5.2 Å; that choice is [a node of its own](https://w3id.org/mlips/entity/setting-mtp-Mo-cutoffRadius-novikov2020) whose entire content is which hyperparameter it sets, which value it gives, and which run made it.

Now merge the two classes, so that the declaration and every per-run choice of it are instances of one class. `mlips:minValue` and `mlips:maxValue` say something about the declaration and nothing about the choice — 5.2 Å does not have a permitted range, it is one value inside a range — so most instances of the merged class would carry neither. And a query asking which hyperparameters MTP accepts would answer with the cutoff radius once, and then once more for every run that ever set it.

The distinction is not idiosyncratic either. The ontology aligns each of the two classes to its counterpart in W3C ML-Schema — `mls:HyperParameter` and `mls:HyperParameterSetting` — which keeps them apart for the same reason.

Without a meta-categorisation layer, saying so is a domain argument. You explain what a hyperparameter is, what a run is, and why the two should not be merged — and then you make the case again the next time someone proposes a similar shortcut, for a benchmark result under a benchmark study, or a settings bundle under the calculation it configures. Every case is relitigated on its merits, and a reviewer who knows RDF but not interatomic potentials has no way into the discussion.

The meta-categories replace that argument with a check. They are annotations on classes rather than on instances, and the two classes here get different ones. The class `mlips:Hyperparameter` is a *sortal*: any two of its instances can be told apart by what they are, a method and a parameter name. The class `mlips:HyperparameterSetting` is a *reified relation*: each of its instances stands for a run, a hyperparameter and a value taken together, and with those edges removed there is nothing left to tell one such instance from another. Because identity criteria are inherited downwards, a class that supplies one cannot sit above a class that supplies none, which rules the proposed subsumption out on its own — no appeal to what a hyperparameter is, and the same check settles the other cases the same way.

What the layer does not do is enforce this. `mlips:metaSort` is an annotation property, so a violating subsumption remains legal OWL and a reasoner will still accept it. The check is a query someone has to run; see [Checking it yourself](#checking-it-yourself).

## Background

OntoClean ([Guarino and Welty 2002](https://doi.org/10.1145/503124.503150)) evaluates a taxonomy not by what its classes mean but by the behaviour of their instances, using four meta-properties:

- **Rigidity (R)** — must an instance belong to the class for as long as it exists? `+R` rigid, `~R` anti-rigid (no instance belongs to it essentially), `-R` non-rigid.
- **Identity (I)** — does the class supply a criterion for telling two of its instances apart? `+I` supplies one, `-I` does not.
- **Unity (U)** — is each instance a whole, under a single principle of unity? `+U` yes, `-U` no.
- **Dependence (D)** — must an instance of the class co-exist with some other entity? `+D` dependent, `-D` independent.

The payoff is a set of constraints on subsumption that catch modelling errors mechanically, independent of domain knowledge. Four of them are checked here:

1. An anti-rigid class cannot subsume a rigid one (`~R` above `+R`): the instances of the subclass would have to belong essentially to a class nothing belongs to essentially.
2. A class that supplies an identity criterion cannot subsume one that supplies none (`+I` above `-I`): identity criteria are inherited downwards, since whatever individuates the instances of a class also individuates the instances of its subclasses.
3. A class whose instances are never wholes cannot subsume one whose instances always are (`~U` above `+U`).
4. A dependent class cannot subsume an independent one (`+D` above `-D`): dependence is inherited downwards in the same way.

## How this ontology applies it

Rather than annotate each class with four separate meta-properties, the ontology defines a small vocabulary of **named meta-categories**, each bundling one complete R/I/U/D profile, and attaches one of them per class. The machinery is three terms in the `module/metasort` module:

- `mlips:MetaSort` — the class of meta-categories.
- `mlips:metaSort` — an `owl:AnnotationProperty` with domain `owl:Class` and range `mlips:MetaSort`, attaching a meta-category to a class.
- four named individuals of `mlips:MetaSort`, below.

Using an annotation property keeps the layer outside the OWL DL domain axioms: it documents and licenses review without adding entailments, and a reasoner over the domain schema is unaffected by it.

| Meta-category             | Profile       | Reading                                                                                                |
|---------------------------|---------------|--------------------------------------------------------------------------------------------------------|
| `mlips:Sortal`            | `+R +I +U -D` | carries its own identity criteria, rigid, has unity, not externally dependent                          |
| `mlips:SubordinateSortal` | `+R +I +U +D` | rigid and identity-bearing, but its instances depend existentially on a parent entity                  |
| `mlips:Role`              | `~R -I -U +D` | roles played by sortal individuals, identity inherited from the carrier, existentially dependent on it |
| `mlips:ReifiedRelation`   | `~R -I -U +D` | reifies an n-ary relation between sortals; instances have no identity outside their relata             |

`mlips:Role` and `mlips:ReifiedRelation` share a profile; they are kept distinct because they document different modelling intents, and only the second is in use (see [Open points](#open-points)).

## Meta-categories of the classes

Every class carries one of the four annotations. Three of the meta-categories are in use; `mlips:Role` is not (see [Open points](#open-points)). To see the current distribution rather than read it here, run the first query under [Checking it yourself](#checking-it-yourself).

Only the top class of each branch is listed below. A subclass inherits its parent's identity criterion, so any subclass of a sortal carries one too: it can be a sortal or a subordinate sortal, but never a role or a reified relation. In this ontology each such subclass is in fact annotated the same way as its parent.

**Sortal.** `mlips:AtomicConfiguration`, `mlips:AtomicEnvironmentDescriptor`, `mlips:BenchmarkStudy`, `mlips:CoveredProperty`, `mlips:DatasetProvenance`, `mlips:DftBasisSet`, `mlips:FunctionalForm`, `mlips:Hyperparameter`, `mlips:Library`, `mlips:LossFunction`, `mlips:MLIPMethod`, `mlips:MaterialSystem`, `mlips:MetaSort`, `mlips:MetricProperty`, `mlips:MetricType`, `mlips:PseudopotentialType`, `mlips:SamplingStrategy`, `mlips:SimulationType`, `mlips:TrainedModel`, `mlips:TrainingDataset`, `mlips:WfMethod`, `mlips:XCFunctional`.

**Subordinate Sortal.** `mlips:Implementation`, `mlips:MLIPRun`, `mlips:ReferenceCalculation`. Each is a rigid, identity-bearing entity that cannot exist on its own: an `mlips:Implementation` exists only as an implementation of some method in some library, an `mlips:MLIPRun` only as the fitting of some method on some dataset, an `mlips:ReferenceCalculation` only as the calculation that produced some dataset's labels.

**Reified Relation.** `mlips:AccuracyMetric`, `mlips:BenchmarkResult`, `mlips:HyperparameterSetting`, `mlips:ReferenceSettings`. These exist because the underlying relations are n-ary and RDF is not: an `mlips:BenchmarkResult` is really a (model, material, metric) tuple, an `mlips:HyperparameterSetting` a (run, hyperparameter, value) tuple, and `mlips:ReferenceSettings` bundles the parameters of one calculation. Identifying such a node independently of its relata would be meaningless, hence `-I`.

Note that `mlips:MetaSort` itself is annotated as a sortal, so the layer classifies its own vocabulary.

## Kinds

The top sortals are a stratum other frameworks name outright. In UFO and OntoUML they are *kinds* — rigid, independent sortals, each supplying its own identity principle — and their rigid specialisations are *subkinds* ([Guizzardi et al. 2015](https://doi.org/10.3233/AO-150157)). OntoClean's own notation makes the matching distinction between a class that *supplies* an identity criterion (`+O`) and one that merely carries an inherited one (`+I`); the sortals listed above would be the `+O` ones, and the rigid classes together are what Welty and Guarino call the backbone taxonomy ([2001](https://doi.org/10.1016/S0169-023X(01)00030-1)). A kind-level stratum is meant to be pairwise disjoint, and this ontology does not yet say so: it carries a single `owl:disjointWith` axiom, between `mlips:MLIPMethod` and `mls:Algorithm`, and no `owl:AllDisjointClasses`. The base is disjoint by intent rather than by axiom.


## Reading a reified relation

The reified relations are the smallest group of classes and the largest part of the data: the most populous classes in the graph are all reified relations — `mlips:HyperparameterSetting`, `mlips:AccuracyMetric` and `mlips:BenchmarkResult` — and that gap widens with every paper encoded. The combination is worth stating plainly, because a `-I` class really is harder to read than a sortal. There is nothing to inspect *inside* a `mlips:BenchmarkResult`; its IRI is an artefact of encoding rather than a name for anything in the world, and a document view that presents it like a sortal invites the reader to look for an essence that is not there.

A reified relation is read through its edges instead. For `mlips:BenchmarkResult` the tuple is recovered as: `mlips:evaluatesModel` (which `mlips:TrainedModel`), `mlips:targetMaterial` (on which `mlips:MaterialSystem`), `mlips:hasAccuracyMetric` (with which `mlips:AccuracyMetric` values), and `mlips:isResultOf` (within which `mlips:BenchmarkStudy`). The two shortcut properties `mlips:usesAlgorithm` and `mlips:usesTrainingData` exist for results that are reported without a resolvable run. Take those edges away and nothing remains, which is precisely what `-I` and `-U` record.

This was noted in an annotation left on the term itself on 2026-10-09: that `mlips:BenchmarkResult` is difficult to understand because its sort is a reified relation, and that reified relations may be worth presenting differently. The modelling is not what is in question — the underlying relation genuinely is n-ary, and RDF is binary — so this is a presentation question about the document view, and it is open.

## Subsumption discipline

Every `rdfs:subClassOf` relation the ontology asserts between its own classes stays inside a single meta-category, so none of the four constraints above can be violated:

| Subclass | Superclass | Meta-categories |
|---|---|---|
| `mlips:ArchitecturalHyperparameter` | `mlips:Hyperparameter` | Sortal <: Sortal |
| `mlips:PhysicalHyperparameter` | `mlips:Hyperparameter` | Sortal <: Sortal |
| `mlips:TrainingHyperparameter` | `mlips:Hyperparameter` | Sortal <: Sortal |
| `mlips:DFTCalculation` | `mlips:ReferenceCalculation` | Subordinate Sortal <: Subordinate Sortal |
| `mlips:WaveFunctionCalculation` | `mlips:ReferenceCalculation` | Subordinate Sortal <: Subordinate Sortal |
| `mlips:DFTSettings` | `mlips:ReferenceSettings` | Reified Relation <: Reified Relation |
| `mlips:WaveFunctionSettings` | `mlips:ReferenceSettings` | Reified Relation <: Reified Relation |

That the hierarchy is shallow is itself a consequence of taking the constraints seriously. The links that are missing are the informative ones: each place where a reified relation could have been hung under a sortal is a place where rule 2 applies, and the shortcut was not taken.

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

- **`mlips:Role` is declared but unused.** No class is annotated with it. Roles do appear in the domain informally — a dataset acts as a training set in one study and a test set in another, a method plays the reference-method role in a comparison — but none of this is currently modelled as a role class. The open decision is whether to introduce such classes or to drop `mlips:Role` from the vocabulary; it is tracked with the other uninstantiated-class decisions for v0.2.0. Until then, `mlips:MetaSort`'s own comment, which says its four individuals "exhaustively partition the schema", overstates the case: the annotation is total (every class has exactly one) but the `mlips:Role` block is empty.
- **The reduced scheme loses expressivity.** Bundling R/I/U/D into four named profiles cannot express profiles outside those four, and the distinction OntoClean draws between anti-rigid (`~R`) and merely non-rigid (`-R`) is not available. No class has needed a fifth profile so far.
- **Identity criteria are annotated, not stated.** `+I` records that a class supplies a criterion; it does not say what the criterion is. The candidate identifiers per class, and the duplicate instances that result from not yet enforcing them, are documented separately in `artifacts/kg/IDENTITY.md`, with the method-identity convention in `artifacts/kg/METHODS.md`.
- **Dependence is not axiomatised.** `+D` is documentation; no OWL cardinality axiom forces a dependent instance to be linked to its carrier. SHACL shapes, not the meta-categorisation, are where such a constraint would go.
- **Classes defined elsewhere are out of scope.** The reused external classes (`qudt:Unit`, `mls:Algorithm`, `mls:Run`, `schema:Organization`, `schema:Person`, `schema:ScholarlyArticle`) and the companion `cq:CompetencyQuestion` vocabulary carry no `mlips:metaSort`, because annotating a class defined elsewhere would assert a meta-category on someone else's term. The consequence is worth being explicit about: the alignments this ontology asserts upwards — to ML-Schema, PROV, QUDT, MDO, schema.org and [CMSO](https://purls.helmholtz-metadaten.de/cmso/) — are outside the check, since the superclass in each of those pairs has no meta-category to compare against. Only subsumptions between classes defined here are verified.
- **Four classes have no instances.** `mlips:AtomicConfiguration`, `mlips:ArchitecturalHyperparameter`, `mlips:PhysicalHyperparameter`, and `mlips:TrainingHyperparameter` are annotated as sortals but are empty in the live graph: hyperparameters are instantiated against the parent `mlips:Hyperparameter` rather than its three subclasses, and `mlips:AtomicConfiguration` is present for alignment with [CMSO](https://purls.helmholtz-metadaten.de/cmso/)'s `cmso:AtomicStructure` but is exercised by no competency question. Whether to keep, justify, or drop each of them is an open v0.2.0 decision. An empty sortal is not an OntoClean violation — the meta-category constrains what instances *would* behave like — but it is a sign that the class is carrying no weight.

## References

- Nicola Guarino and Christopher Welty. *Evaluating ontological decisions with OntoClean.* Communications of the ACM 45(2):61–65, 2002. [doi:10.1145/503124.503150](https://doi.org/10.1145/503124.503150)
- Christopher Welty and Nicola Guarino. *Supporting ontological analysis of taxonomic relationships.* Data & Knowledge Engineering 39(1):51–74, 2001. [doi:10.1016/S0169-023X(01)00030-1](https://doi.org/10.1016/S0169-023X\(01\)00030-1)
- Giancarlo Guizzardi, Gerd Wagner, João Paulo A. Almeida and Renata S. S. Guizzardi. *Towards ontological foundations for conceptual modeling: The Unified Foundational Ontology (UFO) story.* Applied Ontology 10(3-4):259–271, 2015. [doi:10.3233/AO-150157](https://doi.org/10.3233/AO-150157)
- Nicola Guarino and Christopher A. Welty. *An Overview of OntoClean.* In Handbook on Ontologies, pages 151–171, Springer, 2004. [doi:10.1007/978-3-540-24750-0_8](https://doi.org/10.1007/978-3-540-24750-0_8) — second edition, 2009: [doi:10.1007/978-3-540-92673-3_9](https://doi.org/10.1007/978-3-540-92673-3_9)
