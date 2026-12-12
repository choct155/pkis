---
aliases: []
authors: Mufei Li, Siqi Miao, Pan Li
concepts: []
date_added: '2026-12-12'
doi: ''
domain: []
drive_id: ''
drive_path: ''
id: pkis:source:li-simple-2024
source_url: https://arxiv.org/abs/2410.20724
status: unread
tags: []
title: 'Simple Is Effective: The Roles of Graphs and Large Language Models in Knowledge-Graph-Based
  Retrieval-Augmented Generation (SubgraphRAG)'
type: paper
year: 2024
---

## Summary
Large Language Models (LLMs) demonstrate strong reasoning abilities but face limitations such as hallucinations and outdated knowledge. Knowledge Graph (KG)-based Retrieval-Augmented Generation (RAG) addresses these issues by grounding LLM outputs in structured external knowledge from KGs. However, current KG-based RAG frameworks still struggle to optimize the trade-off between retrieval effectiveness and efficiency in identifying a suitable amount of relevant graph information for the LLM to di

## Key Knowledge Objects
[To be identified during ingest]

## Key Extractions
[To be identified during ingest]

## Connection Candidates
- pkis:source:edge-from-2024
- pkis:source:gao-retrievalaugmented-2025
- pkis:source:zhang-graphrag-survey
- pkis:technique:retrieval-augmented-generation
- pkis:source:wu-thinkongraph-2025

## Notes
Lightweight learned triple scorer, parallel retrieval, subgraph size tunable to query and LLM. Cost note: extra input token ~1e-2 latency of output token, ~1e-4 of an extra LLM call -> favour single-pass over-retrieval vs iteration.