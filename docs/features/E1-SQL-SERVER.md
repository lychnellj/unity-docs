# E1 — SQL Server

Status: implemented and verified locally on 2026-12-14 (results below). Code repository branch `feat/sqlserver-provider`. ADR 0022.

## Requirements

From the delivery plan (E1, full-target addition, 3 SP): a SQL Server provider. CLAUDE.md lists SQL Server as a must-have relational provider: a read-only login with only the database permissions it needs, native foreign-key discovery including composite keys, and the same security bar as PostgreSQL. Approved with it: the SQL Server part of E4 (native foreign keys, about 1 SP).

Approved decisions:
- **Driver:** `Microsoft.Data.SqlClient`.
- **Fixture:** a SQL Server fixture container.
- **Catalog:** a separate `SqlServerTables` catalog table.
- **TLS:** certificate pinning, because the driver cannot take a CA file.
- **Read-only:** a SELECT-only login plus server-built statements in a rolled-back transaction.
- **Foreign keys:** included.

## What was built

| Area | Delivered |
|---|---|
| Spike | `mssql/server:2022` under emulation on Apple silicon. Confirmed that a wrong pinned certificate is refused, that a SELECT-only login sees only granted tables and cannot write, that the database GUID, object ids and create and modify dates are readable, and that foreign keys show whether they are trusted |
| Shared relational session | `IRelationalSession` with PostgreSQL and SQL Server implementations. Discovery, fields, records, search, label checks, relationship mapping, suggestions and native keys now run for either provider through one path. An unknown provider is "not found" instead of falling through to PostgreSQL |
| Catalog and identity | Tables the login may SELECT from, with identity from object_id, create date, and the database GUID with the modify date. Dropped and recreated or altered tables turn stale. Row-level security is left to SQL Server |
| Previews | Ordered by primary key with paging to offset 10,000, or a single page without one. Values are sized on the server. Exact decimals and money, datetimeoffset with its offset, shortest round-trip floats, hexadecimal binary; xml and similar types show as unsupported |
| Strings and collations | Field types name their collation. Only BIN2 or case- and accent-sensitive strings are exact enough to be suggested or mapped against strings elsewhere |
| Foreign keys | Enabled, trusted keys become read-only native relationships, composite keys included. Keys added WITH NOCHECK or disabled are left out |
| Connections | Mandatory encryption with a pinned certificate (`Sources:SqlServerCertificate`), SQL logins only, no pooling, retries or read-only routing, a two-second lock timeout, the shared slot gate and safe error mapping |
| Fixture | One SQL Server container at `172.31.246.7` with `fixture_billing` (recreated each start, registered as **Test Billing**) and the playground `playground` billing database (invoices, invoice lines, payments, kept in a volume, registered in the Playground). The playground links to the shop by suggestions: `order_id`, `customer_id`, `sku` |
| UI | SQL Server in the provider list and labels. Tables, previews and the graph needed no change |
| Docs | ADR 0022, README (SQL Server section, playground table, sample sources), operations guide (setting, required permissions, certificate rotation), provider guide, `unity.env.example` |

## Acceptance tests

| Check | Result |
|---|---|
| `node tests/sqlserver-catalog.mjs` (new, 8 checks): discovery under native permissions, column and provider search, field types with collations and keys, typed values, paging, single pages, quoted identifiers, row-level security, native and composite foreign keys without untrusted ones, the collation rule for suggestions, revocation and recreation, certificate pinning | Passed |
| `tests/provider-contract.mjs`: SQL Server added as a third provider; the shared checks run unchanged | 30 checks passed across postgresql, sqlserver, mongodb |
| `tests/security-isolation.mjs`: SQL Server unsafe targets (extra connection options, other hosts and ports, integrated authentication) refused; the read login cannot insert, update, delete, drop, create or grant | Passed |
| `tests/sample-sources.mjs`: Test Billing browsable as seeded; playground billing registers, tests and discovers; a wrong password and a PostgreSQL registration of the SQL Server endpoint fail their connection tests | Passed |
| Regression: every other API suite after the shared relational refactor | Passed |
