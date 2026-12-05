---
aliases:
- location vs scale hypothesis
- prose vs ontology variance test
- write-time vs read-time disambiguation
analogous-to:
- minimum-description-length
applies:
- neurosymbolic-ai
cluster_membership:
- intensional-grounding
contrasts-with:
- retrieval-augmented-generation
date_created: '2026-12-05'
date_updated: '2026-12-05'
dependent_nodes:
- node: pkis:hypothesis:retrieval-dominates-inference-high-stakes-queries
  node_type: hypothesis
  rationale: Supplies the expected-loss decision rule; this hypothesis provides the
    dispersion/tail term that rule needs.
- node: pkis:hypothesis:domain-specific-benchmark-gap
  node_type: hypothesis
  rationale: Scoring requires a domain-specific atomic-fact rubric; this experiment
    is a concrete instance of that evaluation need.
- node: pkis:concept:formal-ontology
  node_type: concept
  rationale: The ontological context condition.
- node: pkis:concept:expected-loss
  node_type: concept
  rationale: Tail-risk framing and hardening decision rule.
- node: pkis:framework:neurosymbolic-ai
  node_type: framework
  rationale: Hybrid symbolic + learned representation is the program this tests.
domain:
- knowledge-representation
- symbolic-subsymbolic
- bayesian-stats
evidence_nodes: []
extends:
- retrieval-dominates-inference-high-stakes-queries
id: pkis:hypothesis:ontological-context-reduces-answer-dispersion
iks_link: null
knowledge_type: hypothesis
origin: research-program
research_program_cluster: intensional-grounding
research_program_role: direct-test
status: open
tags:
- variance
- tail-risk
- context-engineering
- knowledge-graph
- experimental-design
- expected-loss
title: Ontological Context Reduces Answer Dispersion and Tail Error Relative to Equivalent
  Prose Context
uses:
- formal-ontology
- expected-loss
---

## Formal Statement
When an LLM answers questions from supplied context, conditioning on a symbolic/ontological representation of the knowledge (entities, typed relations, defined terms) reduces the **dispersion** (scale) and **tail error rate** of answer quality relative to conditioning on information-equivalent prose — even where the **mean** (location) of answer quality is similar.

Mechanism: symbolic context resolves ambiguity once, at write time (a curator fixes what a term/edge means and records it in the schema); prose context forces ambiguity resolution at every read (each sample, paraphrase, or model version may resolve it differently, unrecorded). A symbol also commits to identity (two references do or do not point to the same node); prose does not.

Predictions:
- P1: Variance component attributable to *context paraphrase* is near zero under ontological context and materially non-zero under prose.
- P2: The gap widens with query hop count (multi-hop composition compounds read-time interpretation).
- P3: The gap is largest for concepts whose prose definitions are underspecified (e.g. "owns" vs controls vs beneficial ownership); smallest for one-hop factual lookups.
- P4: Tail measures (rate of materially wrong answers; mean score of worst decile per question) separate the conditions more sharply than mean accuracy.

Decision rule this licenses: harden a concept into the graph when (Δ tail-error rate) × (inquiry volume) × (cost per bad answer) > curation cost.

## Motivation
Reframes the case for knowledge graphs alongside learned models. The prior argument focused on location — ontological context yields a more complete/accurate *expected* answer than model weights alone. That argument erodes as models improve. The more durable argument is about scale and risk: symbolic form reduces the variability of answers across samples, paraphrases, and model versions, and that reduction is what matters when the cost of a confidently wrong answer is asymmetric.

Also answers the practical objection "why a graph — why not curated prose context / skills?" Prose suits procedural knowledge; the graph is for declarative facts with identity. The experiment tests whether that distinction shows up as measurable variance reduction.

Organizational application: client inquiry behavior as a hardening signal. Frequency identifies what is popular; dispersion of prose-context answers identifies where read-time interpretation fails. Rank hardening candidates by frequency × dispersion (formally, expected loss). Risk appetite (cost per bad answer) is a leadership parameter; the experiment supplies the curve.

Origin: AIMA ch.1 (Craik's perception → internal representation → action) → representation as compression → Grünwald MDL (two-part code with explicit hypothesis vs one-part universal code) → discrete/addressable symbols as the differentiator from learned representations.

## Current Evidence
None collected yet. Prior (Claude's assessment, 2026-12-05):

- Likely to hold for multi-hop questions and for concepts with underspecified prose definitions (P2, P3).
- Likely weak or null for one-hop lookups: frontier models are fairly robust to paraphrase when the asserted facts are identical. If the whole question set is simple lookups, expect a null result that is uninformative about the thesis.
- Main threat to a clean result is design, not mechanism: the information-equivalence check on prose rewrites (see Open Questions) can remove the very ambiguity being tested.
- Even a null on P1 with a positive on P4 (tails) would be decision-relevant.

## Open Questions
## Experimental design (team version)

**Conditions** (same prompt template, same questions):
- A: ontological context — the relevant subgraph serialized (entities, typed edges, term definitions).
- B: prose context — K rewrites of the same knowledge in natural language.
- (Optional) C: no context — weights only, as a location baseline.

**Factors:** ~20 questions (stratified 1-hop / 2-hop / 3+-hop; include questions hinging on terms with contested definitions) × 5 context paraphrases (B only) × 3 question paraphrases × 3 samples × 2 model versions. ≈900 calls per condition per model.

**Scoring:** use the ontology as gold. Decompose each answer into atomic claims; score recall (completeness) and precision (accuracy) separately. Fixed-rubric LLM judge; hand-audit a sample to bound judge variance.

**Analysis:** variance-components / mixed model: score ~ condition × hops + (1|question) + (1|context_paraphrase) + (1|question_paraphrase) + (1|model_version) + residual. Primary estimand: context-paraphrase variance component under B vs A. Secondary: tail measures (P(materially wrong); worst-decile mean per question / CVaR-style). Report location too, but don't lead with it.

**Arm 2 (later, separate hypothesis):** actual graph queries vs serialized-ontology-in-prompt. This experiment tests symbolic *form* in context, not composition guarantees, which need real traversal.

## Lighter personal version
~8 questions (half multi-hop, at least two with contested-definition terms), 3 prose rewrites, 2 question paraphrases, 3 samples, one model. ≈150 calls per condition. Score by hand against the ontology. Goal: intuition on effect size and on which question types show it — enough to decide whether to hand the full design to the team.

## Open questions
1. **Equivalence-check tension.** Rewrites must not drop/add facts (otherwise you measure the rewriter's variance). But forcing strict equivalence may resolve definitional ambiguity at write time — exactly what prose normally fails to do. Mitigation: run two prose arms — B1 checked for asserted-fact equivalence only (definitions left as prose naturally leaves them), B2 independently authored prose (closer to real curated skills). B2 is the ecologically valid comparison.
2. How should "materially wrong" be defined for scoring? Needs a cost-weighted rubric, ideally tied to client impact.
3. Does serialization format of the ontology (triples, JSON-LD, tables, Turtle) itself introduce variance?
4. Does the effect persist across model versions, or shrink as models improve? (Persistence across versions is itself the argument against "the model will get better.")
5. Can dispersion under prose context be estimated cheaply in production (self-consistency sampling on live inquiries) to operationalize the frequency × dispersion hardening signal?

## Connections
- [[retrieval-dominates-inference-high-stakes-queries]] — extends: Supplies the dispersion/tail term for the cost x error-rate dominance claim.
- [[minimum-description-length]] — analogous-to: Graph = two-part code with explicit, inspectable hypothesis; learned/prose = one-part code with implicit hypothesis.
- [[retrieval-augmented-generation]] — contrasts-with: Compares symbolic vs prose forms of retrieved context.
- [[expected-loss]] — uses: Tail-risk metric and hardening decision rule.
- [[formal-ontology]] — uses: Ontological context is the treatment condition.
- [[neurosymbolic-ai]] — applies: Tests the hybrid case: symbolic context reduces read-time interpretation variance of a learned model.
- [[intensional-grounding]] — belongs-to: constituent hypothesis of the intensional-grounding cluster