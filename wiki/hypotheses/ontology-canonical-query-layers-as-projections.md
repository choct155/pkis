---
aliases:
- ontological foundation with projections
- ontology-to-query-layer projection
cluster_membership:
- retrieval-inference-tradeoff
date_created: '2026-12-12'
date_updated: '2026-12-12'
dependent_nodes:
- node: pkis:source:sequeda-kg-benchmark-llm-2023
  node_type: source
  rationale: OWL + R2RML virtualization is a partial instance of ontology-projected
    query layers
- node: pkis:bridge-note:bn-20260613-the-retrieval-efficiency-argument-has
  node_type: bridge-note
  rationale: Ontological representation cost benefits; projections are a further amortisation
    channel
- node: pkis:research-cluster:retrieval-inference-tradeoff
  node_type: research-cluster
  rationale: Cluster this hypothesis belongs to
domain:
- knowledge-representation
- symbolic-subsymbolic
evidence_nodes: []
id: pkis:hypothesis:ontology-canonical-query-layers-as-projections
iks_link: null
knowledge_type: hypothesis
origin: research-program
research_program_cluster: retrieval-inference-tradeoff
research_program_role: direct-test
status: open
tags:
- ontology
- semantic-layer
- query-layer
- projection
- functor
- obda
- house-view
- mapping
title: Ontology as Canonical Model with Query Layers as Structure-Preserving Projections
---

## Formal Statement
Let O be a canonical ontology (the house view) and Q_1..Q_k query layers, each optimised for an access pattern (time series, reference data, spatial, agent/tool interface, analytics). Claim 1 (separation): no single query layer optimises for semantic fidelity; each optimises for retrieval of its content shape, so O should be maintained independently and each Q_i treated as a projection P_i: O -> Q_i. Claim 2 (binding): when P_i is encoded as a first-class, machine-checkable mapping that preserves composition (a relationship r: A -> B maps to a function f_r: dom -> codom, and P_i(r2 . r1) = P_i(r2) . P_i(r1)), cross-surface consistency and change propagation are achieved at lower cost than when mappings are carried in prose, skills or per-surface code. Graph encoding is the natural container for such mappings (R2RML mappings are themselves RDF graphs). The advantage is conditional on k: with one query surface the separate ontology is overhead.

## Motivation
Counter to the objection "why not embed the house view directly in the semantic/query layer?" Query layers trade semantic fidelity for access efficiency in content-specific ways. A generic ontological description projected onto multiple workflow-specific query layers keeps the house view single-sourced. Structure-preserving mappings make the binding checkable rather than conventional.

## Current Evidence
Precedent rather than direct test. Three-schema architecture (ANSI/SPARC 1975) separates conceptual from logical/physical schemas. Ontology-based data access (OBDA; Ontop) implements ontology + declarative mappings with query rewriting. data.world benchmark used OWL + R2RML virtualization over SQL (16.7% -> 54.2% accuracy), a partial instance of this architecture. Spivak's functorial data migration formalises schemas as categories and mappings as functors. No direct evidence yet on multi-projection consistency or change-propagation cost.

## Open Questions
Many financial relationships are not clean functions: many-to-many, partial, and bitemporal (valid time and house-view assertion time). How should projections preserve as-of semantics so composition-preserving mappings do not silently return wrong historical answers? What is k in practice (count of consumer surfaces), and how often do surfaces currently disagree on the same underlying question? Tests: (1) projection coverage per surface; (2) change-propagation cost for a house-view change, graph-bound vs prose/code-bound mappings; (3) cross-surface consistency rate on equivalent questions.

## Connections
- [[retrieval-inference-tradeoff]] — belongs-to: constituent hypothesis of the retrieval-inference-tradeoff cluster