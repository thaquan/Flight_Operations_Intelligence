# M8.5 - Final technical acceptance

**Technical acceptance:** 28 November 2026.
**Scope:** Local-first historical BTS analytics, January 2024 through
December 2025. Version publication remains subject to the final remote
Git and CI checks.

## Acceptance matrix

| Phase | Evidence | Result |
| --- | --- | --- |
| 1 | Official monthly source manifest and profiles | Accepted |
| 2 | 24 verified Bronze partitions and repeatable ingestion | Accepted |
| 3 | Silver, dbt fact/dimensions and five marts | Accepted |
| 4 | Data quality gates and synthetic CI fixture | Accepted |
| 5 | Canonical Power BI report, SQL/DAX reconciliation and Desktop interaction checks | Accepted |
| 6 | NOAA weather enrichment | Deferred / optional |
| 7 | Dagster orchestration, backfill, recovery and full Gold acceptance | Accepted |
| 8 | Measured performance, architecture and clean-checkout reproduction | Accepted for documented scope |

## Final verification

The independent M8.4 GitHub clone was fast-forwarded to 78ff0f9
on 28 November 2026. The fresh environments were reused for
regression and the tracked report was structurally validated.

| Verification | Observed result |
| --- | --- |
| ETL Python regression | 125 passed, 9 Dagster-only skips |
| Dagster regression | 20 passed; 134 distinct tests across environments |
| Ruff | PASS |
| PBIR structural validation | 0 errors, 0 warnings (no-schema mode) |
| Source checksums | 24/24 verified |
| Bronze verification | 24/24 partitions, 14,080,680 rows |
| Silver reconciliation and audit | 24 months, 14,080,680 rows |
| Gold network reconciliation | 24 months, 14,080,680 flights |
| Data quality gates | 6 PASS, 2 documented REVIEW, 0 FAIL |
| Dagster HTTP and daemon health | HTTP 200, six required daemons healthy |
| Dagster coverage | 24/24 partitions, 0 unexpected failures |
| Weekly audit | STOPPED |

See [final health evidence](final_health.json) for the dated
read-only health reports. These are point-in-time observations.
The full-scale Gold acceptance remains the successful isolated
M7.5 run a4338d96-0de0-43f5-b1d5-f03f08405879: 11 dbt models,
65 data tests, 0 warnings/errors/skips. The main warehouse was not
rebuilt and a fresh Power BI import was not performed.

All six M8.4 GitHub workflows passed. The final release candidate
must be verified against its own CI results before tagging.
Azure Git synchronization is distinct from Azure Pipelines execution;
Azure Pipelines has not been verified.

## Evidence and preservation

- [Architecture and lineage](architecture.md)
- [Engineering decisions](engineering_decisions.md)
- [Performance evidence](benchmark_summary.md)
- [Clean-checkout reproduction](clean_reproduction.md)
- [Phase 5 acceptance](../phase5/m55_acceptance.md)
- [Phase 7 acceptance](../phase7/acceptance.md)
- [Full reproduction guide](../reproduction.md)

The accepted canonical PBIP has five report pages, 11 tables,
11 relationships and 49 measures. The three pre-existing unrelated
Power BI working-tree files and the main Bronze manifest retained
their previously verified SHA-256 values. Unrelated working-tree
changes are not part of the release.

## Limitations

The pipeline is a local batch system, not live tracking or a hosted
production service. A clean checkout on the same physical machine
reproduced one real month and the full synthetic CI DAG; the full
24-month acceptance was a separate isolated run. A new physical
host and fresh Power BI import remain untested.

Gold remains a full rebuild. The BRIN and incremental Gold trials
are isolated experiments, and the Silver default batch remains 50,000.
The weekly schedule is disabled by default. Atomic all-model Gold
publication, external alerts, NOAA and a separate risk report are
outside the accepted scope. Performance observations are workload-
specific, not service-level guarantees.

The two documented BTS source REVIEW findings remain visible.
Raw data, credentials, local database volumes, logs and report caches
are excluded from the source release. The existing BTS data release
remains separate.

## Release gate

Publish the final technical documentation and README as separate
commits, verify both Git remote heads and the final GitHub Actions
workflows, and only then create the v1.0.0 tag and GitHub Release.
