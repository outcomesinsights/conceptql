---
id: conceptql-qc3
title: 'Single-use MATERIALIZED CTEs are slow on DuckDB 1.5.x: mark only multi-read CTEs?'
status: captured
type: question
created_at: 2026-12-12T21:12:47.346403+00:00
updated_at: 2026-12-12T21:12:47.346403+00:00
tags:
  - duckdb
  - performance
---

## Question

Should conceptql stop marking every operator CTE `AS MATERIALIZED` on DuckDB, and mark only the CTEs that a statement reads more than once? On DuckDB 1.5.x a single-use materialized CTE appears to cost far more than the same query without the hint.

## Background

- Commit 8048dd30 (2026-10-26, bead conceptql-0hb) made `Rdbms::Duckdb#supports_materialized?` return true, so `Operator#evaluate` (lib/conceptql/operators/operator.rb, `opts[:materialized] = true`), `CoReported`, and `Scope` concept lists all emit `AS MATERIALIZED` on DuckDB. The bead notes say: "No benchmark run, per Ryan." The change is in every release since v0.4.0, so production's DuckDB exports on library 1.5.x use it.
- `OneQueryCounts` (lib/conceptql/one_query_counts.rb) depends on MATERIALIZED so that each CTE runs once. That use reads CTEs more than once and is not the case in question.

## Evidence (2026-12-12, titan, duckdb_bench)

Synthetic test, 40 million rows, `CREATE TABLE ... AS` in a file database (log `duckdb_bench/claude_stuff/cte-ctas-probe-20261212-125627.log`):

```
form                                      1.5.6 official   2.0.1 local
WITH c AS MATERIALIZED (...) SELECT * ...      29.8 s           1.5 s
plain SELECT                                    1.6 s           1.6 s
WITH c AS NOT MATERIALIZED (...)                1.7 s           1.7 s
```

On 1.5.6 the materialized form used about 2 cores (user 59.8 s over 29.8 s real); the plain form used all 40.

Real exports (duckdb_bench suite 20261212-112253, production exports 0f03ca67 and 9a3dba79 on the hew SEER-Medicare DuckDB dataset, conceptql 0.9.0, t_shank main 077e6403d): 2.0.1 was 21% and 39% faster than 1.5.6 in the SQL phase. The statements with the largest gains are single-use materialized CTEs copied into a table, for example a pure copy of a jigsaw_temp table (22.0 s on 1.5.6, 5.5 s on 2.0.1) and a person table built from `patients` (7.8 s, 0.8 s). Per-statement data: `duckdb_bench/claude_stuff/tshank-per-table-*.log`.

## Not known yet

- How much of the 1.5.6 export time the hint costs on real exports. Measure: the duckdb_bench tshank workload on 1.5.6 with a conceptql that marks only multi-read CTEs (or none), outputs compared with compare_archives.
- Whether any DuckDB statement reads a CTE more than once and depends on MATERIALIZED for speed or for a single evaluation (OneQueryCounts does).
- 2.x has three export statements that are 15 to 36 times slower than on 1.5.6; that investigation is separate (duckdb_bench).

## Directions

(a) Mark only CTEs read more than once. (b) Revert to `supports_materialized? = false` for DuckDB except OneQueryCounts. (c) Keep it; accept the cost until 2.x. Not ruled.
