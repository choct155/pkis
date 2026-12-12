---
aliases: []
authors: Jason Ganz, Benoit Perigaud (dbt Labs)
concepts: []
date_added: '2026-12-12'
doi: ''
domain: []
drive_id: ''
drive_path: ''
evidence-for:
- retrieval-dominates-inference-high-stakes-queries
extends:
- sequeda-kg-benchmark-llm-2023
id: pkis:source:ganz-semantic-2026
source_url: https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026
status: unread
tags: []
title: 'Semantic Layer vs. Text-to-SQL: 2026 Benchmark Update'
type: article
year: 2026
---

## Summary
[To be filled during ingest]

## Key Knowledge Objects
[To be identified during ingest]

## Key Extractions
[To be identified during ingest]

## Connection Candidates
- pkis:source:sequeda-kg-benchmark-llm-2023
- pkis:source:yih-the-2016
- pkis:source:rau-revisiting-2026
- pkis:source:snowflake-building
- pkis:technique:r2rml

## Notes
Vendor benchmark rerun with current models. On modeled data: Claude Sonnet 4.6 90.0% text-to-SQL vs 98.2% semantic layer; GPT-5.3-Codex 84.1% vs 100%. Gap has narrowed since 2023. Semantic-layer failures are refusals; text-to-SQL failures are confident wrong numbers. Coverage edge: 0% on multi-hop questions until 3 models added. Modeling quality lifts both approaches. Small question sets.

## Connections
- [[sequeda-kg-benchmark-llm-2023]] — extends: dbt reran the 2023 semantic-layer comparison (which built on data.world's benchmark) with current models.
- [[retrieval-dominates-inference-high-stakes-queries]] — evidence-for: Semantic layer 98-100% vs text-to-SQL 84-90% on modeled data with 2026 models; gap narrowing, but failure mode differs (refusal vs confident wrong number). Coverage boundary is hard.