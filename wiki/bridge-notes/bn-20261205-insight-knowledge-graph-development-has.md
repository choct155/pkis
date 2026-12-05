---
date_created: '2026-12-05'
id: pkis:bridge-note:bn-20261205-insight-knowledge-graph-development-has
integration_target: ''
knowledge_type: bridge-note
linked_nodes:
- embedding-ontology-alignment
- learned-symbol-grounding
- model-evolution
- minimum-description-length
- formal-ontology
- ontological-context-reduces-answer-dispersion
origin: conversation
proposed_edge_type: extends
rationale: "## Insight\nKnowledge graph development has been framed as a **forward
  pass**: elicit what experts (or LLMs) know, encode it as symbols, done. Expert systems
  failed not because they had structure but because that structure carried no uncertainty
  and no update mechanism. Reframe: **the ontology is a prior over concept partitions;
  learned representations and usage data supply the likelihood; boundary revisions
  are posterior updates.** KG development becomes a learning process.\n\nThis unifies
  three existing clusters as stages of one loop:\n- embedding-ontology-alignment ->
  evidence channel (where learned geometry disagrees with ontological boundaries)\n-
  learned-symbol-grounding -> proposal mechanism (candidate symbols discovered from
  data)\n- model-evolution (concept drift, shadow fragmentation, LLM-assisted authoring)
  -> revision and governance\n\nCandidate top-level frame for the whole research program.\n\n##
  Operating model (training-loop analogy)\n| Training loop | KG operating model |\n|---|---|\n|
  Forward pass | Authoring: expert/LLM elicitation -> symbols |\n| Loss signal | Boundary-misfit
  evidence: within-class bimodality (split), between-class indistinguishability (merge),
  property-restriction exception rates, read-time answer variance (see ontological-context-reduces-answer-dispersion),
  embedding/ontology disagreement |\n| Gradient | Proposed split / merge / redefine
  |\n| Acceptance test | MDL / Bayes-factor model comparison: accept if L(schema)
  + L(data given schema) decreases (refined MDL applied to concepts) |\n| Learning
  rate | Per-concept prior precision + revision margin |\n| Checkpointing | Versioned,
  batched releases; identifiers are contracts with downstream consumers |\n\n## Formalisms
  (practical -> principled)\n1. Per-boundary model comparison (MDL / Bayes factors)
  -- most operational.\n2. Markov logic networks: ontology rules as weighted formulas;
  stipulated definitions = infinite weight, empirical regularities = learned finite
  weight.\n3. Bayesian nonparametrics (CRP / infinite relational model, Kemp & Tenenbaum)
  with current ontology as base partition; concentration parameter governs split/merge
  propensity.\n\n## Distinctions the operating model must respect\n- **Stipulated
  vs empirical concepts.** Legal/regulatory definitions (e.g. beneficial ownership)
  are correct by stipulation: usage drift is not evidence of a wrong boundary. Empirical
  concepts (e.g. industry classification) should track data. Prior precision is a
  per-concept governance decision.\n- **Three sources of mismatch, three responses:**\n
  \ - Authoring error (boundary wrong from the start) -> correct the schema, backfill.\n
  \ - Semantic drift (meaning of the term changed in use) -> version the concept;
  possibly fork old/new senses.\n  - World change (entities themselves changed, e.g.
  restructurings) -> update instances, not the schema.\n  The loss signals above do
  not by themselves say which source is active; diagnosing it is part of the loop.\n-
  **Adaptivity vs stability.** Continuous revision breaks consumers; batch and threshold.
  The MDL margin supplies a principled hysteresis.\n\n## Open questions\n- What is
  the minimum viable loss signal to instrument first? (Read-time variance is cheapest
  given the dispersion experiment.)\n- How to classify concepts as stipulated vs empirical
  at scale?\n- Can the mismatch source (error / drift / world change) be inferred
  from the signature of the evidence?"
source_context: AIMA ch.1 (brittleness of expert systems; learning from data), following
  the MDL / ontological-context-dispersion discussion on 2026-12-05
status: unreviewed
title: 'Ontology as Prior: Knowledge Graph Development as a Learning Loop, Not a Forward
  Pass'
---

## Connection
## Insight
Knowledge graph development has been framed as a **forward pass**: elicit what experts (or LLMs) know, encode it as symbols, done. Expert systems failed not because they had structure but because that structure carried no uncertainty and no update mechanism. Reframe: **the ontology is a prior over concept partitions; learned representations and usage data supply the likelihood; boundary revisions are posterior updates.** KG development becomes a learning process.

This unifies three existing clusters as stages of one loop:
- embedding-ontology-alignment -> evidence channel (where learned geometry disagrees with ontological boundaries)
- learned-symbol-grounding -> proposal mechanism (candidate symbols discovered from data)
- model-evolution (concept drift, shadow fragmentation, LLM-assisted authoring) -> revision and governance

Candidate top-level frame for the whole research program.

## Operating model (training-loop analogy)
| Training loop | KG operating model |
|---|---|
| Forward pass | Authoring: expert/LLM elicitation -> symbols |
| Loss signal | Boundary-misfit evidence: within-class bimodality (split), between-class indistinguishability (merge), property-restriction exception rates, read-time answer variance (see ontological-context-reduces-answer-dispersion), embedding/ontology disagreement |
| Gradient | Proposed split / merge / redefine |
| Acceptance test | MDL / Bayes-factor model comparison: accept if L(schema) + L(data given schema) decreases (refined MDL applied to concepts) |
| Learning rate | Per-concept prior precision + revision margin |
| Checkpointing | Versioned, batched releases; identifiers are contracts with downstream consumers |

## Formalisms (practical -> principled)
1. Per-boundary model comparison (MDL / Bayes factors) -- most operational.
2. Markov logic networks: ontology rules as weighted formulas; stipulated definitions = infinite weight, empirical regularities = learned finite weight.
3. Bayesian nonparametrics (CRP / infinite relational model, Kemp & Tenenbaum) with current ontology as base partition; concentration parameter governs split/merge propensity.

## Distinctions the operating model must respect
- **Stipulated vs empirical concepts.** Legal/regulatory definitions (e.g. beneficial ownership) are correct by stipulation: usage drift is not evidence of a wrong boundary. Empirical concepts (e.g. industry classification) should track data. Prior precision is a per-concept governance decision.
- **Three sources of mismatch, three responses:**
  - Authoring error (boundary wrong from the start) -> correct the schema, backfill.
  - Semantic drift (meaning of the term changed in use) -> version the concept; possibly fork old/new senses.
  - World change (entities themselves changed, e.g. restructurings) -> update instances, not the schema.
  The loss signals above do not by themselves say which source is active; diagnosing it is part of the loop.
- **Adaptivity vs stability.** Continuous revision breaks consumers; batch and threshold. The MDL margin supplies a principled hysteresis.

## Open questions
- What is the minimum viable loss signal to instrument first? (Read-time variance is cheapest given the dispersion experiment.)
- How to classify concepts as stipulated vs empirical at scale?
- Can the mismatch source (error / drift / world change) be inferred from the signature of the evidence?

## Nodes Involved
- [[embedding-ontology-alignment]]
- [[learned-symbol-grounding]]
- [[model-evolution]]
- [[minimum-description-length]]
- [[formal-ontology]]
- [[ontological-context-reduces-answer-dispersion]]

## Integration Notes
Pending review.