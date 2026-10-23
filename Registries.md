# Registries: shared identity for methods, models and data sets

The knowledge graph is built one paper at a time: every paper has its own file, `artifacts/kg/papers/<id>.ttl`, and almost every node in it carries the paper's id as a suffix (`entity:ds-ISO17-unke2019`, `entity:run-ace-Cu-lysogorskiy2021ace`), so two files can never merge two different things by accident. Some things, however, must be the same node in every paper that mentions them, or the graph cannot answer "which papers use MACE?" or "which methods were trained on MD17?". The **registries** fix these shared identities. Each one is a hand-maintained CSV file, and a script generates RDF from it into `artifacts/kg/shared/`.

This page explains what the registries contain, which files they produce, and how those files link to the paper files. The detailed rules for encoders are in the repository: `artifacts/kg/METHODS.md` (methods and models), `artifacts/kg/DATASETS.md` (data sets and origin papers) and `artifacts/kg/IDENTITY.md` (identity in general).

## Overview

| Registry (hand-maintained) | What one row is | Generated file | Script and make targets |
|---|---|---|---|
| `artifacts/kg/methods-registry.csv`, rows with `kind=method` | a method family (MACE, ACE, NequIP, …) | `shared/methods.ttl`: the derivations between methods | `artifacts/scripts/methods_registry.py`; `make methods-registry`, `make methods-check` |
| `artifacts/kg/methods-registry.csv`, rows with `kind=model` | a pretrained model with a fixed checkpoint (MACE-MP-0b3-medium, CHGNet, M3GNet-MPF-2021.2.8, …) | none: the paper files use these IRIs directly | checked by `make methods-check` |
| `artifacts/kg/datasets-registry.csv` | an original, published data set (ISO17, MD17, MPtrj, …) | `shared/datasets.ttl`: one node per data set; also `datasets-splits.csv`, a table | `artifacts/scripts/datasets_registry.py`; `make datasets-registry`, `make datasets-check` |
| `artifacts/kg/origin-papers.csv` | a paper that introduced a registered data set but is not in the corpus | `shared/origin-papers.ttl`: one article node per paper (a "stub") | same script and targets as the data-set registry |

Never edit the files under `shared/` by hand: edit the CSV and run the make target. The `-check` targets fail when a generated file is stale.

## Methods and models

**One IRI per method family, reused by every paper.** A method is a functional form plus its descriptor, as the literature names it. Its IRI is `entity:<Name>` without a paper suffix (`entity:MACE`, `entity:ACE`), and every paper file that uses it repeats the same registry-fixed triples: type `mlips:MLIPMethod`, the registry label, and the descriptor and functional form where the registry fixes them. Variants that the literature does not treat as a method of their own (model sizes, cutoffs, body orders, descriptor choices inside one package) are settings on the paper's run, not new methods. The column `aliases` lists the names papers use; encoders search it before minting anything, and a name that matches no alias gets a new registry row first.

The column `origin` names the paper that introduced the method, when that paper is in the corpus.

**Derivations between methods** (since issue #4). The columns `derived_from` (registry keys, `|`-separated) and `derived_from_source` record that a method was built on another one, for example MACE on ACE or Allegro on NequIP. The generator writes one triple per edge into `shared/methods.ttl`:

```turtle
# CACE: stated in cheng2024, Introduction.
entity:CACE mlips:derivedFromMethod entity:ACE .
```

`mlips:derivedFromMethod` is a subproperty of `prov:wasDerivedFrom`, and `mlips:MLIPMethod` is a `prov:Plan`. An edge is recorded only when the paper that introduced the derived method states it, or when a domain expert confirms it; the source names the paper and location (and the expert, where one confirmed it). Paper files never assert the property: `make methods-check` rejects that, as well as unknown keys, edges without a source and cycles. The source is today only a Turtle comment in the generated file; a draft issue proposes PROV qualified derivations to put it into the data.

**Pretrained models** (`kind=model`) are `mlips:TrainedModel`s, not methods: MACE-MP-0, the CHGNet release and M3GNet-MPF-2021.2.8 are produced by a run that applies the family method. Each has one canonical model IRI and run IRI in the registry, with the exact checkpoint in its label. A paper that evaluates such a model links to the registry IRI only when it names that exact checkpoint; otherwise it describes a paper-local model "as distributed".

## Data sets

**One shared node per original data set.** `shared/datasets.ttl` has one `mlips:TrainingDataset` per data set as its authors published it, with IRI `entity:ds-<Name>`:

```turtle
entity:ds-ISO17 a mlips:TrainingDataset ;
    rdfs:label "ISO17 (MD conformations of C7O2H10 isomers)" ;
    mlips:numConfigurations "645000"^^xsd:integer ;
    schema:citation <https://w3id.org/mlips/entity/article-schutt2017> ;
    schema:url <http://quantum-machine.org/datasets/> ;
    rdfs:comment "Size as stated in schutt2017. …" .
```

Size, level of theory and location are filled only from an encoded paper or a checked deposit, never from memory, and the comment says where each value comes from. A blank means "not stated by an encoded paper".

**The data a paper actually used stays its own node.** PhysNet trained on a 400k + 4k split of ISO17, not on ISO17; that split is `entity:ds-ISO17-unke2019`, with its own size. The correspondence between such paper-local nodes and the registered data sets is today a generated table, `artifacts/kg/datasets-splits.csv` (paper node, registry key or keys, and a coarse relation: original, split or subset, combination). No triple links them yet: the predicate is an open question (`prov:wasDerivedFrom` is the leading candidate).

**Origin papers.** `schema:citation` on a registered data set points to the article node of the paper that introduced it. If that paper is in the corpus, the target is the article node in its paper file (`entity:article-schutt2017` in `papers/schutt2017.ttl`). If not, the target is a stub in `shared/origin-papers.ttl`: a `schema:ScholarlyArticle` with title, year, DOI and a comment, and no study or results. When an origin paper is later added to the corpus and encoded, its stub row is removed, so each paper has exactly one article node.

## How the shared files link to the paper files

```
papers/<id>.ttl ──applies──▶ entity:MACE ◀── derivedFromMethod ── (shared/methods.ttl)
papers/<id>.ttl ──evaluates─▶ entity:model-… (registry model IRI)
shared/datasets.ttl: entity:ds-ISO17 ──schema:citation──▶ entity:article-schutt2017 (papers/schutt2017.ttl)
shared/datasets.ttl: entity:ds-MD22  ──schema:citation──▶ entity:article-chmiela2023 (shared/origin-papers.ttl)
datasets-splits.csv: entity:ds-ISO17-unke2019 ↔ ISO17   (a table, not triples)
```

Two consequences:

- The method nodes are declared in the paper files (each paper that uses a method declares it with the registry triples), while the derivations, the registered data sets and the stubs live only in `shared/`. The shared files therefore make sense only together with the paper files, and with each other: `methods.ttl` links method nodes declared in the paper files, and `datasets.ttl` cites article nodes in both the paper files and `origin-papers.ttl`.
- The files under `shared/` are not part of the per-paper round-trip check and are not read by the competency-question harness (`cq-queries/run-all.sh`), so they do not change CQ counts. They are read by `make consistency-check` and `make reason-kg`.

## On concon

The three files under `shared/` go into the dataset's `kg` graph, together with the paper files (decided by Daniel on 2026-10-23): they are curated knowledge-graph content like the paper files and link to nodes in them. The uploader (`artifacts/scripts/upload_to_concon.py`) assembles the paper files and the shared files into the one `kg` unit, so concon needs no change. Until the uploader is changed and the next upload has run, the live `kg` graph still holds the paper files only (see the named-graph table on [[Home]]).

## Numbers at the time of writing (onto-mlips `main`, 2026-10-23)

56 registry methods and 19 registry models; 10 derivation edges; 21 registered data sets, of which 169 paper-local data-set nodes in 49 papers map to one; 8 origin-paper stubs. The population run of ranks 201–700 (in review) raises this to 101 methods and 27 derivation edges, and fully encodes six of the eight origin papers, leaving two stubs (MD22 and QM7-X).
