---
name: read-only-sql-investigation
description: Use when exploring, auditing, or analyzing databases safely through read-only SQL and metadata inspection without mutation.
---

# Read-Only SQL Investigation

## Policy Boundary

Follow the repository's `AGENTS.md` Database Tooling & Safety rules first. This skill covers safe investigation and migration triage; it does not grant database access, sensitive-data access, or permission to change data.

- Investigation defaults to read-only. Never execute SQL or commands that create, edit, or delete database data/schema, including migrations, seeds, grants, procedures, or rollback.
- If a database change is needed, follow the repository rules: prepare a migration file when the project uses migrations; otherwise prepare a `.sql` file. Present the exact target and impact, then ask whether Mas wants AI execution or will run it manually. Do not execute before explicit approval for that exact action.
- Sensitive customer, account/card, credential, PII, or confidential financial values are default-deny. Do not query or expose actual values. Use metadata, schema, aggregates, or synthetic data. Approval does not replace required authorization or legal basis.

## Migration Gate

- A `403` or permission error alone does not prove a migration is needed. Trace the request to the active API (URL/port/process), then to the runtime DB host and schema; do not infer the target from `.env`, client config, or seeders alone.
- Use minimal, read-only checks to verify migration status, permission dependencies, grants and role assignments, ownership, and relevant route/middleware or scope rules. Mask sensitive values.
- Create or edit a migration file only when evidence confirms a persistent gap in the correct DB and a migration is the smallest fix. Never apply or roll back a migration automatically.
- Before AI execution, present the exact file, DB target, operation, expected impact, and verification plan; require explicit approval for that exact action. Inspect a migration's `Down` behavior before proposing rollback. Prefer forward corrections that preserve data; destructive or production rollback follows the production release path and needs explicit approval.

## Investigation Flow

1. Identify DBMS and documented environment/target from repository docs and configuration. Do not guess hosts, ports, database names, or credentials. If target is unclear, stop and ask.
2. Inspect schema and metadata first. Use DBMS-appropriate read-only introspection; avoid assumptions about schema names.
3. Form the narrowest read-only query that answers the request. Prefer `COUNT`, `GROUP BY`, and aggregates. Name only necessary, known non-sensitive columns; never use `SELECT *` on tables that may contain sensitive data.
4. Use filters and bounded result sets where useful. `LIMIT` does not make sensitive data safe to read. For expensive queries, inspect the plan using a documented, non-mutating method; `EXPLAIN ANALYZE` may execute the query, so use only when safe for the target and data.
5. Before execution, scan the query and any helper/tool behavior for writes, implicit migrations, or side effects. If uncertain, do not execute.
6. Report concise findings and the query shape without exposing sensitive values. Mask any sensitive value that appears unexpectedly; do not copy it into chat, logs, files, screenshots, or artifacts.

## Request Handling

- `Investigate table X` → inspect schema/metadata first; do not sample rows by default.
- `Find records where Y` → verify requested fields are non-sensitive and authorized; project only necessary fields, otherwise use aggregate/synthetic results or stop and ask.
- `Run this query` → validate target, read-only behavior, sensitive-data exposure, and side effects. Execute only if all checks pass; otherwise explain the blocker and offer a safe alternative.
- `Just fix it` or ambiguous request → investigate only. Prepare a change file if needed; follow repository approval rules before any execution.
