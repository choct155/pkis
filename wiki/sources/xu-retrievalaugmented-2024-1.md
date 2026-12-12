---
aliases: []
authors: Zhentao Xu, Mark Jerome Cruz, Matthew Guevara, Tie Wang, Manasi Deshpande,
  Xiaofeng Wang, Zheng Li
concepts: []
date_added: '2026-12-12'
doi: ''
domain: []
drive_id: ''
drive_path: ''
evidence-for:
- concept-typed-nodes-dominate-document-nodes-on-coverage
id: pkis:source:xu-retrievalaugmented-2024-1
source_url: https://arxiv.org/abs/2404.17723
status: unread
tags: []
title: Retrieval-Augmented Generation with Knowledge Graphs for Customer Service Question
  Answering
type: paper
year: 2024
---

## Summary
In customer service technical support, swiftly and accurately retrieving relevant past issues is critical for efficiently resolving customer inquiries. The conventional retrieval methods in retrieval-augmented generation (RAG) for large language models (LLMs) treat a large corpus of past issue tracking tickets as plain text, ignoring the crucial intra-issue structure and inter-issue relations, which limits performance. We introduce a novel customer service question-answering method that amalgama

## Key Knowledge Objects
[To be identified during ingest]

## Key Extractions
[To be identified during ingest]

## Connection Candidates
- pkis:source:li-simple-2024
- pkis:source:gao-retrievalaugmented-2025
- pkis:technique:retrieval-augmented-generation
- pkis:source:edge-from-2024
- pkis:source:es-ragas-2024

## Notes
LinkedIn, SIGIR 2024. Production KG built from historical tickets (intra-issue structure + inter-issue relations). MRR +77.6% vs text-embedding baseline; median resolution time -28.6% (7h->5h) after ~6 months deployment. Head-to-head graph vs non-graph retrieval in production.

## Connections
- [[concept-typed-nodes-dominate-document-nodes-on-coverage]] — evidence-for: Production head-to-head: structured ticket graph vs text-embedding retrieval; MRR +77.6%, median resolution time -28.6% over ~6 months at LinkedIn.