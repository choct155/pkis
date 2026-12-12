---
aliases: []
authors: Michael Rumiantsau, Ivan Fokeev
concepts: []
date_added: '2026-12-12'
doi: ''
domain: []
drive_id: ''
drive_path: ''
evidence-for:
- retrieval-dominates-inference-high-stakes-queries
id: pkis:source:rumiantsau-semantic-2026
source_url: https://arxiv.org/abs/2604.25149
status: unread
tags: []
title: 'Semantic Layers for Reliable LLM-Powered Data Analytics: A Paired Benchmark
  of Accuracy and Hallucination Across Three Frontier Models'
type: paper
year: 2026
---

## Summary
LLMs deployed for natural-language querying of analytical databases suffer from two intertwined failures - incorrect answers and confident hallucinations - both rooted in the same cause: the model is forced to infer business semantics that the schema does not encode. We test whether supplying those semantics as context closes the gap. We benchmark three frontier LLMs (Claude Opus 4.7, Claude Sonnet 4.6, GPT-5.4) on 100 natural-language questions over the Cleaned Contoso Retail Dataset in ClickHo

## Key Knowledge Objects
[To be identified during ingest]

## Key Extractions
[To be identified during ingest]

## Connection Candidates
- pkis:source:sequeda-kg-benchmark-llm-2023
- pkis:source:sequeda-a-2023
- pkis:source:sequeda-kg-trust-llm-2025
- pkis:source:dentella-ai-language-comprehension-2024
- pkis:source:radhakrishnan-datagemma-2024

## Notes
Rumiantsau, Fokeev. Independent paired design: schema-only vs schema + 4 KB hand-authored semantic document. +17 to +23 pp across three frontier models; all cross-cluster comparisons p<0.01; models indistinguishable within condition. Lit review cites Bayer pharmacovigilance: GPT-4 8.3% schema-only vs 78.3% with business-context doc. Cleanest non-vendor evidence for curated semantics.

## Connections
- [[retrieval-dominates-inference-high-stakes-queries]] — evidence-for: Independent paired benchmark: hand-authored semantic context adds 17-23 pp across three frontier models, p<0.01.