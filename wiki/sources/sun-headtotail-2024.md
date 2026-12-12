---
aliases: []
authors: Kai Sun, Yifan Ethan Xu, Hanwen Zha, Yue Liu, Xin Luna Dong
concepts: []
date_added: '2026-12-12'
doi: ''
domain: []
drive_id: ''
drive_path: ''
evidence-for:
- retrieval-dominates-inference-high-stakes-queries
id: pkis:source:sun-headtotail-2024
source_url: https://arxiv.org/abs/2308.10168
status: unread
tags: []
title: 'Head-to-Tail: How Knowledgeable are Large Language Models (LLMs)? A.K.A. Will
  LLMs Replace Knowledge Graphs?'
type: paper
year: 2024
---

## Summary
Since the recent prosperity of Large Language Models (LLMs), there have been interleaved discussions regarding how to reduce hallucinations from LLM responses, how to increase the factuality of LLMs, and whether Knowledge Graphs (KGs), which store the world knowledge in a symbolic form, will be replaced with LLMs. In this paper, we try to answer these questions from a new angle: How knowledgeable are LLMs?   To answer this question, we constructed Head-to-Tail, a benchmark that consists of 18K q

## Key Knowledge Objects
[To be identified during ingest]

## Key Extractions
[To be identified during ingest]

## Connection Candidates
- pkis:source:li-simple-2024
- pkis:source:feng-cypherbench-2024
- pkis:source:sequeda-a-2023
- pkis:source:lenat-marcus-cyc-trustworthy-2023
- pkis:source:giglou-llms4ol-2024

## Notes
Sun et al. (Meta), NAACL 2024. 18K QA pairs bucketed by entity popularity. GPT-4 accuracy declines head->torso->tail, ~31% average; only 48% even on head entities (open domain). Attributes tail failure to sparse training data. Key for house-view argument: proprietary/low-density entities are worst case for parametric knowledge. Caveat: 2023-era models.

## Connections
- [[retrieval-dominates-inference-high-stakes-queries]] — evidence-for: Parametric factual accuracy falls from head to tail entities (~31% avg for GPT-4); proprietary or low-density entities are the worst case for inference-only answers.