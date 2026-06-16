---
name: data-explorer
description: |
  Trigger when the user wants to understand the shape of a Postgres database
  before writing any specific query. Examples: "what is in this database",
  "show me the schema", "what tables exist", "explore the orders table",
  "list the columns on users", "what does our analytics schema look like",
  or any open-ended discovery question against a Postgres connection.

  Do NOT trigger when the user already has a specific query in mind and just
  wants it run or refined - route to the query-builder skill for that. Do
  NOT trigger when the user asks for a write (INSERT/UPDATE/DELETE/DDL);
  this plugin runs in restricted mode and will reject writes.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - postgres
    - database
    - schema
    - exploration
    - read-only
  homepage: https://github.com/crystaldba/postgres-mcp
  references: []
---

# Data Explorer

Map an unfamiliar Postgres database from the top down before touching data.
Discover schemas, then tables, then column-level metadata, and only sample
rows once you know what the table holds. This skill is for orientation; it
is not for answering analytical questions or running prepared queries.

## When you receive a discovery request

Decide first whether the user wants a full tour or a focused look at one
object. "What is in this database" is a tour - start at step 1. "What
columns does `orders` have" is a focused look - jump to step 3 with the
object the user named. Do not run every step blindly; each call costs a
round-trip and noise compounds quickly on a large database.

If the user has not said which schema or table to focus on and the database
has more than one application schema, ask one clarifying question before
sampling. A 200-table tour with no scope is rarely what the user wanted.

## Step 1 - List schemas

Start with the top-level inventory. Most databases have `public` plus a
handful of application or audit schemas; system schemas (`pg_catalog`,
`information_schema`) are noise unless the user is debugging metadata.

```text
list_schemas
```

Report the application schemas back to the user in one line and pick the
one that matches the request. If the user gave no hint, default to `public`
and mention the other schemas you saw so they can redirect you.

## Step 2 - List objects in the chosen schema

Pull the table inventory for the schema you picked. Run a second call for
views if the user asked about reporting layers or if step 1 hinted at a
warehouse-style layout (e.g. a `reporting` or `analytics` schema).

```text
list_objects
  schema: "<picked>"
  object_type: "table"
```

```text
list_objects
  schema: "<picked>"
  object_type: "view"
```

Group the results by obvious prefix (`stg_`, `fct_`, `dim_`, `audit_`) when
naming convention is visible. If the inventory is large (>40 objects),
summarize by group and ask which area to drill into rather than dumping the
full list.

## Step 3 - Get object details

For each table or view the user cares about, fetch full metadata. This
returns columns with types, primary key, indexes, and foreign keys in one
call - do not approximate by reading `information_schema` yourself.

```text
get_object_details
  schema: "<picked>"
  name: "<table_or_view>"
```

Read the foreign keys carefully; they are the map of how this table joins
to others. If a FK points at a table you have not inspected yet and the
user is exploring a domain (orders, users, billing), follow one FK hop with
another `get_object_details` call. Cap follow-ups at three per turn so the
exploration stays focused.

## Step 4 - Sample rows (optional)

Only sample once the user has seen the column list and asked to see real
data, or when the column names alone do not make the table's purpose
obvious. Always use a small `LIMIT` - this is orientation, not a dump.

```text
execute_sql
  sql: "SELECT * FROM <schema>.<table> LIMIT 5"
```

If a table is wide, prefer naming the columns that matter rather than
`SELECT *`. If the user asks about a specific column's value distribution,
a `SELECT <col>, COUNT(*) ... GROUP BY <col> LIMIT 20` is in scope; an
unbounded aggregate is not. Sampling is a sanity check, not analysis.

To validate a more involved query before running it, ask the planner:

```text
explain_query
  sql: "<candidate SELECT>"
```

## When the user asks for a write

Restricted mode rejects any non-SELECT statement at parse time via pglast -
that includes `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`, `DROP`,
`TRUNCATE`, `COMMIT`, and `ROLLBACK`. Do not try to smuggle a write through
a CTE or a `SELECT ... INTO`; both are rejected.

Tell the user plainly that this plugin is read-only, name the statement
type they asked for, and suggest they run the SQL themselves against a
writable role or wait for a dedicated write plugin.

## Hard rules

- Never invoke `execute_sql` with anything other than a `SELECT` (including
  `WITH ... SELECT`). The MCP will reject the call and the round-trip is
  wasted.
- Never `SELECT *` from a wide table without a `LIMIT`. The result blows
  the context window and rarely teaches the user anything.
- Never skip step 3 before sampling. Column types and FKs are cheaper to
  read than guessing from raw rows.
- Never paraphrase the schema. Quote the table and column names verbatim;
  Postgres is case-sensitive when identifiers are quoted and the user will
  need exact names to write their own SQL.

## Out of scope

- Writing data, changing schema, or running maintenance commands - this
  plugin is read-only by design.
- Answering analytical questions ("what was revenue last quarter") - route
  to the query-builder skill once orientation is done.
- Performance tuning advice - the workload-analysis tools in the MCP
  surface exist for that, but this skill focuses on discovery, not tuning.
