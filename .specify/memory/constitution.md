# NyayaSetu Server Constitution

> **Draft 0.1.0, proposed with the first slice map.** It takes the rules that already hold the design together in [docs/architecture.md](../../docs/architecture.md) and [ADR-0001](../../docs/decisions/0001-api-first-with-thin-mcp.md) and makes them the gate every plan is checked against. It becomes 1.0.0 when the maintainer accepts it.

## Core Principles

### I. Public Data Only (NON-NEGOTIABLE)
The service stores public court records and nothing else about anyone's legal work.
- No client, matter or case data is stored, and no request carries a case or client identifier.
- Search text, identifiers searched for and results are never written to any log, table or file. The audit log keeps who, which route or tool, when, how long, the outcome and a keyed digest of the input.
- Searches and citation checks use request bodies, never query strings, so their contents do not sit in URLs.
- Every user-facing surface (README, guides, website inputs, MCP tool descriptions) carries the rule: do not put a client's name or private facts into a search.

Rationale: lawyers owe their clients confidentiality. The server is useful only if nobody has to wonder what it keeps.

### II. The API Is the Only Door to the Database (NON-NEGOTIABLE)
- Only the API package has a database login for serving requests, and that login is read-only on judgment data.
- The MCP server and the website have no database driver installed. They call the API with their own service keys and name the signed-in person.
- The loader is the only code that writes judgment data, and it never serves requests.
- Sign-in, scopes, per-person limits and the audit log live in the API, once.

Rationale: one place to get access right, and every client gets the same answers.

### III. Verified Means an Exact Match
- A citation or identifier is reported as verified only when it matches a stored identifier exactly after normalisation, and the matched record is returned with it.
- No nearest guess is ever presented as a match. Not found is an answer, not an error.
- Every record returned carries its source dataset and licence.

Rationale: a wrong citation in a court filing harms the lawyer who trusted the tool.

### IV. Fail Loudly
- Errors are structured with the stable codes in [docs/contracts/auth-and-errors.md](../../docs/contracts/auth-and-errors.md), never text inside a content field.
- An outage, an unloaded dataset or an unreachable upstream is an error, never an empty or partial list presented as complete.
- A list cut at the size cap says so (`truncated: true` and a `next_cursor`).

Rationale: in legal work, a confident wrong answer is worse than no answer.

### V. Contracts First
- The OpenAPI file and the MCP tool file in `docs/contracts/` are the source of truth. Code is tested against them, and a change to them states whether it is breaking.
- A breaking tool change adds a `_v2` tool and keeps the old one for one release.

### VI. Lawful Open Data
- Judgment data comes only from the published open datasets, downloaded from their official location, and keeps its CC-BY-4.0 licence and attribution.
- Attribution appears in status responses, on the coverage page and as the first line of every export.
- No scraping of court websites without a separate, accepted decision record.

### VII. Test-First
- For each route and tool, contract, access and failure tests are written before the code and seen to fail.
- Shared test sets (the identifier golden set and the search evaluation set) are kept in the repository and run in CI.

### VIII. Safe to Publish
This repository is public.
- No hostnames, addresses, keys, passwords, personal names or private notes of any deployment are committed. Deployment-specific values live in environment files that are ignored by git.
- Self-hosting must work from this repository alone, with placeholders such as `<domain>`.

## Technology and Data Constraints
- PostgreSQL 17 with `pg_trgm`, `unaccent` and `citext`. No vector extension until a decision record adds embeddings.
- Python 3.12 services, run as containers. The database may run on the host or in a container; the code must not care.
- Judgments are addressed publicly by a stable `judgment_key`, never by internal row numbers.

## Development Workflow
- Work moves in the slices of [docs/slice-map.md](../../docs/slice-map.md). Each slice is a Spec Kit feature under `specs/NNN-name/`: spec, then plan, then tasks, then code.
- A plan passes the Constitution Check before research and again after design.
- Changes to architecture, storage, contracts or sign-in come with a decision record in `docs/decisions/`.

## Governance
- This constitution outranks other practice in the repository. Amendments are made by pull request with a version bump: MAJOR for removing or redefining a principle, MINOR for adding one, PATCH for wording.
- Reviews check compliance; any exception is written into the plan's Complexity Tracking table with the simpler alternative and why it was rejected.

**Version**: 0.1.0 (draft) | **Ratified**: pending | **Last Amended**: 2026-12-14
