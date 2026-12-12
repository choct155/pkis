---
aliases: []
authors: Haoyu Han, Li Ma, Yu Wang, Harry Shomer, Yongjia Lei, Zhisheng Qi, Kai Guo,
  Zhigang Hua, Bo Long, Hui Liu, Charu C. Aggarwal, Jiliang Tang
concepts: []
contrasts-with:
- graph-rag
date_added: '2026-12-12'
doi: ''
domain: []
drive_id: ''
drive_path: ''
id: pkis:source:han-rag-2025
source_url: https://arxiv.org/abs/2502.11371
status: unread
tags: []
title: 'RAG vs. GraphRAG: A Systematic Evaluation and Key Insights'
type: paper
year: 2025
---

## Summary
Retrieval-Augmented Generation (RAG) improves large language models (LLMs) by retrieving relevant information from external sources and has been widely adopted for text-based tasks. For structured data, such as knowledge graphs, Graph Retrieval-Augmented Generation (GraphRAG) retrieves and aggregates information along graph structures. More recently, GraphRAG has been extended to general text settings by organizing unstructured text into graph representations, showing promise for reasoning and g

## Key Knowledge Objects
[To be identified during ingest]

## Key Extractions
[To be identified during ingest]

## Connection Candidates
- pkis:source:li-simple-2024
- pkis:source:edge-from-2024
- pkis:technique:retrieval-augmented-generation
- pkis:source:zhang-graphrag-survey
- pkis:source:rau-revisiting-2026

## Notes
Han et al. Controlled comparison on text benchmarks: complementary, no consistent winner. RAG better on single-hop/detail QA; GraphRAG better on multi-hop. LLM-as-judge for summarization shows strong position effects. Key counter-evidence; note it tests LLM-built graphs over text, not curated KGs.

## Connections
- [[graph-rag]] — contrasts-with: Controlled evaluation finds RAG and LLM-built GraphRAG complementary: RAG wins single-hop/detail, GraphRAG multi-hop. Counter-evidence scoped to text-extracted graphs, not curated KGs.