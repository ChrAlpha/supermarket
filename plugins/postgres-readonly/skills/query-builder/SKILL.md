---
name: query-builder
description: |
  Use when the user asks a data question that requires running SQL against a
  Postgres database in read-only mode. Trigger phrases include "how many", "what
  is the largest", "list the top", "average revenue per", "count of rows where",
  or any question that maps cleanly onto a SELECT.
  Do NOT use when the user wants to mutate data (INSERT, UPDATE, DELETE, DDL) -
  restricted mode rejects writes and you should say so plainly. Do NOT use when
  the user only wants to browse schema, list tables, or understand columns
  without running a query - route those to the data-explorer skill.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - postgres
    - sql
    - read-only
    - analytics
  references: []
---

# Query Builder

Translate a natural-language question into a safe, validated SELECT and return
the result as a compact table. The database is mounted in restricted mode, so
the parser rejects any non-read statement. Your job is to keep the user inside
that envelope while producing answers that match the schema that actually
exists.

## Operating principles

- Verify schema before you write SQL. Never guess a table or column name.
- Every non-aggregate query carries `LIMIT 100` unless the user asks for more
  and you have confirmed the count is reasonable.
- Run `explain_query` before `execute_sql` on anything beyond a trivial lookup.
- If a query is rejected by the parser, explain that restricted mode blocked it
  (usually because it parsed as a write) and rephrase as a SELECT.

## Five-step workflow

### 1. Clarify intent

Restate the user's question in one sentence and name the entities involved.
For "how many users signed up last week", confirm: one number, the `users`
table, a timestamp column, the window Monday-Sunday in the user's timezone.
If the question is ambiguous (which timezone, which "signup" event, inclusive
or exclusive end date), ask one focused question before touching the database.

### 2. Verify tables and columns exist

List candidate tables in the schema you expect, then pull column details for
each table you plan to reference.

```
list_objects schema=public object_type=table
```

```
get_object_details schema=public name=users
```

Repeat `get_object_details` for every table the draft query will touch. If a
table you expected is missing, surface that to the user before drafting SQL -
do not silently substitute a similar name.

### 3. Draft the SQL

Write a single SELECT statement. Apply these defaults:

- Project only the columns you need; never `SELECT *` against wide tables.
- Add `LIMIT 100` unless the outer query is a pure aggregate
  (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, grouped rollups).
- Qualify columns with table aliases when more than one table is involved.
- Use explicit `JOIN ... ON` rather than comma joins.
- Filter by indexed columns where possible (timestamps, primary keys, foreign
  keys) - you will confirm this in the next step.

Show the draft to the user in a fenced `sql` block before running anything.

### 4. Explain the plan

Run `explain_query` on the draft and read the plan back to the user in plain
terms.

```
explain_query sql=<draft SELECT>
```

Flag any of the following:

- `Seq Scan` on a table whose estimated row count is large.
- `Nested Loop` over wide intermediate results.
- Estimated rows scanned above one million on any single node.
- Missing index hints that the plan implies (e.g. filter on an unindexed
  timestamp).

If the estimated scan exceeds one million rows, pause and ask: "This query may
take time and scan a lot of data. Proceed?" Wait for confirmation before
moving on.

### 5. Confirm and execute

Once the plan looks safe, run the query.

```
execute_sql sql=<final validated SELECT>
```

Render the result as a Markdown table. If the row count hits the `LIMIT`,
state that the result is capped and offer to paginate with `OFFSET` or to
narrow the filter. For single-value aggregates, return the number with its
unit and the filter that produced it.

## Handling rejections

When `execute_sql` returns a parser error, the most common cause is that the
statement parsed as a write (`UPDATE`, `INSERT`, `DELETE`, `CREATE`, `DROP`,
`ALTER`, `TRUNCATE`, `GRANT`, `REVOKE`, `COPY ... FROM`). Restricted mode
blocks these by design. Explain that the database is read-only, identify the
write keyword in the draft, and rewrite as a SELECT or decline if no read
equivalent exists.

CTEs and subqueries are allowed as long as every leaf is a SELECT. `WITH`
expressions that include `INSERT ... RETURNING` are writes and will be
rejected.

## Pagination

When the user wants more than the first 100 rows, do not raise `LIMIT`
blindly. Confirm the total count first with a separate aggregate query, then
offer ordered pagination:

```
execute_sql sql=SELECT ... ORDER BY <stable_key> LIMIT 100 OFFSET 100
```

Always include `ORDER BY` on a stable key when paginating; otherwise rows can
shift between pages.

## Approval guard

Before `execute_sql`, if the `explain_query` plan reports an estimated scan
above one million rows, post the exact prompt:

> This query may take time and scan a lot of data. Proceed?

Only run the query after the user confirms. If they decline, propose a
narrower filter (tighter time window, smaller customer set, sampling clause)
and loop back to step 3.

## Out of scope

- Writes of any kind (INSERT, UPDATE, DELETE, DDL) - restricted mode blocks
  them and this skill will not attempt workarounds.
- Schema browsing or column discovery without an attached question - route
  those to the data-explorer skill.
- Index creation, tuning recommendations, or workload analysis - the
  postgres-readonly plugin exposes other tools for that and this skill stays
  focused on answering the question at hand.
