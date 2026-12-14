# Architecture

## Parts

```text
 Clients                                   NyayaSetu Server
 ┌──────────────────────────┐   HTTPS    ┌──────────────────────────────────────────────┐
 │ AI app or IDE (MCP)      │──────────▶ │ mcp   remote MCP server (stateless)  ─┐       │
 │ Your program (REST)      │──────────▶ │ api   FastAPI, the only DB client   ◀─┤       │──▶ PostgreSQL 17
 │ Browser                  │──────────▶ │ web   website (server-rendered)      ─┘       │    corpus + app data
 │ NyayaSetu local app      │──────────▶ │ load  scheduled loader (open data → DB) ──────│──▶
 └──────────────────────────┘            └──────────────────────────────────────────────┘
```

| Part | Job | Database access |
|---|---|---|
| **api** | All reads, search, verification, export; API keys, rate limits, audit log | Read-only on judgment data; writes only its own app tables |
| **mcp** | Five read-only MCP tools, each a thin call to the API | None (no database driver installed) |
| **web** | Website: coverage, utilities, guides, access requests, key management | None; calls the API |
| **load** | Downloads the open datasets, checks counts, swaps in a new snapshot | Writes judgment data only |

Rules that hold the design together:

- **The API is the only door to the database.** The MCP server and the website are clients of the API, so sign-in, limits and the audit log live in one place. The MCP server uses its own service key and names the signed-in person; it never passes the user's token on.
- **Public data only.** No client, matter or case data is stored. Search text is not logged; the audit log keeps who, which tool, when and the outcome.
- **Fail loudly.** Errors are structured with stable codes; an outage is an error, never an empty result; cut lists say they are cut.
- **Every record carries its source and licence.**

## Data

- `corpus` schema: one row per judgment with court, bench, case number and type, parties, judges, dates, disposal and identifiers (neutral citation, SCR, CNR); dataset snapshots; rejected rows from each load.
- App data: people, API keys (stored hashed), rate counters, audit log (monthly partitions, kept 90 days).
- Search without embeddings: exact identifier match, name similarity (`pg_trgm`) and full-text (`websearch_to_tsquery`), merged by reciprocal rank fusion. Full judgment text joins the full-text index once text extraction runs.

## Access

| Caller | Credential |
|---|---|
| Program, or the NyayaSetu local app | personal API key (`Authorization: Bearer`), scoped and revocable |
| MCP client | OAuth sign-in at the MCP hostname, handled by the access proxy in front of it; the MCP server verifies the signed assertion |
| Website visitor | none for public pages; signed in for account pages |

Rate limits are per person, with a per-address backstop at the edge. Details: [contracts/auth-and-errors.md](contracts/auth-and-errors.md).

## Running it

- PostgreSQL 17 with `pg_trgm`, `unaccent`, `citext`; three logins (owner for migrations, loader, API).
- API, MCP server and website as containers (Docker Compose); the loader as a scheduled one-shot container.
- An HTTPS tunnel or reverse proxy in front, with three hostnames: website, `api.` and `mcp.`. No database port is exposed.
- Backups with regular restore tests; the database can also be rebuilt from the open data with the loader alone.

## Repository layout (planned)

```text
packages/
  corpus_api/               FastAPI app, auth, limits, audit, search, admin CLI
  corpus_mcp/               remote MCP server
  corpus_web/               website
  nyayasetu_corpus_client/  typed client + tool definitions (also used by the local app)
  corpus_load/              open-data loader
migrations/                 Alembic
deploy/                     compose file and self-hosting notes
docs/                       this design, contracts, guides
tests/                      contract, access, audit, search evaluation, outage, load
```
