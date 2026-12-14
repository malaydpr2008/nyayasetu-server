# Slice map

The [roadmap](roadmap.md) in small, shippable slices, in build order. Each slice is one Spec Kit feature under `specs/NNN-name/` and ends with something that runs and is tested. Contracts are in [contracts/](contracts/); the rules every slice is checked against are in the [constitution](../.specify/memory/constitution.md).

Status words: **Spec** (spec written), **Planned** (only listed here), **Blocked** (waits on an [open decision](open-decisions.md)).

## When the build starts

The NyayaSetu local app comes first: its first release to lawyers ships before any server code is written, and nothing in that release depends on this server. This repository stays in planning until then; no slice here is planned in detail (`/speckit-plan`) or built before that. The app's judgment research slice is the first client and needs slices 003, 005, 006 and 008 here.

## Phase 1: database and API

| # | Slice | What ships | Depends on | Status |
|---|---|---|---|---|
| 001 | [Corpus load](../specs/001-corpus-load/spec.md) | Repository skeleton and CI; migrations for the `corpus` schema; a loader that fetches the Supreme Court and Rajasthan High Court metadata, loads it in one swap, and reconciles counts per court and year. Anyone can rebuild the database from the open data. | nothing | Spec |
| 002 | [API foundation](../specs/002-api-foundation/spec.md) | The `api` schema; personal API keys with scopes; an admin command line for people and keys; structured errors; per-person limits; the audit log without contents; `GET /v1/health` and `GET /v1/status`. | 001 | Spec |
| 003 | [Judgment lookup](../specs/003-judgment-lookup/spec.md) | Identifier normaliser; `GET /v1/judgments/lookup`, `POST /v1/judgments/lookup-batch`, `GET /v1/judgments/{judgment_key}`, `GET /v1/corpus/coverage`; the 200-identifier golden set in CI. | 002 | Spec |
| 004 | Self-hosting bundle | `deploy/compose.yaml` (API and a scheduled loader), environment template with placeholders, self-hosting guide, backup and restore notes, a restore check that replays the golden set. First private deployment, used only by the maintainer's own key. | 003 | Planned; the hostnames wait on D3 |
| 005 | Citation verification | Citation extractor for neutral, SCR, CNR and case-number forms, kept beside the normaliser so the client package can ship it; `POST /v1/citations/verify` built on batch lookup; each citation verified, not found or unrecognised. | 003 | Planned |
| 006 | Search | `POST /v1/judgments/search`: identifier, name (`pg_trgm`) and word (full-text) retrievers merged by reciprocal rank fusion; filters and exact facet counts; up to five phrasings per call; cursors; the 50-query evaluation set in CI. Needs a decision record for search in PostgreSQL without embeddings. | 003 | Planned |
| 007 | Export | `POST /v1/judgments/export`: CSV with the source and licence line first; `corpus:export` scope; exports-per-day limit. | 006 | Planned |

## Phase 2: MCP tools

| # | Slice | What ships | Depends on | Status |
|---|---|---|---|---|
| 008 | MCP tools, local entry point | `nyayasetu_corpus_client` (typed API client, the five tool definitions from [mcp-tools.json](contracts/mcp-tools.json), and the identifier normaliser and citation extractor, usable offline) and a local `stdio` MCP server that a person runs with their own API key. Works in any MCP app today, with no sign-in service. `UPSTREAM_UNAVAILABLE` when the API cannot be reached. | 003, 005, 006 | Planned; proposed in [ADR-0003](decisions/0003-local-mcp-entry-point-first.md) |
| 009 | Remote MCP server | The same tools over Streamable HTTP at `mcp.<domain>`, stateless; sign-in as decided in [ADR-0002](decisions/0002-remote-mcp-sign-in.md); the MCP server's own service key with `act_as` towards the API; live checks with real MCP clients. | 008, 004 | Blocked on D4 (sign-in) and D1 (database login) |

## Phase 3: website

| # | Slice | What ships | Depends on | Status |
|---|---|---|---|---|
| 010 | Website core | Server-rendered site with no database driver: home, coverage, status, and the guide renderer for `docs/guides/` (sidebar, search, "edit this page"). First guides: what it is, connect with an API key, privacy. | 004 | Planned |
| 011 | Website utilities | Citation checker, judgment lookup, search and export pages over the existing routes, with the privacy rule next to each input; anonymous use at a low per-address limit through the site's service key. | 005, 006, 007, 010 | Planned |
| 012 | Access requests and accounts | `POST /v1/access-requests`, `GET/POST/DELETE /v1/me/keys`, `GET /v1/me/usage`; request-access and my-account pages; the maintainer approves requests from the command line. | 010, and the site sign-in from D4 | Blocked on D4 |

## Phase 4: beyond metadata

| # | Slice | What ships | Depends on | Status |
|---|---|---|---|---|
| 013 | Local app bridge | The client package published as a versioned release the NyayaSetu local app can pin; `X-NS-Channel: bridge` in the audit log; the API's contract version in status so the app can report a mismatch; outage tests with the API stopped. The app's side (its server connector: lawyer's key, local-index-first citation checks, refusing queries that name the lawyer's own clients) is specified in the app. | 008 | Planned |
| 014 | Full text | Download of the judgment PDFs, text extraction with OCR for scanned judgments, full text in the word index, passages and page numbers in results, `get_judgment_text`. Needs a decision record for the extraction worker. | 006 | Planned (needs storage for the PDFs, measured first) |
| 015 | Citation graph and similar judgments | "Cited by" and "cites" lists, similar judgments, the `get_citation_graph` and `find_similar_judgments` tools, and matching website pages. | 014 | Planned |
| 016 | Statutes (optional) | Statute lookup and old-to-new criminal law section mapping, for clients without the local app. | 003 | Planned |

## Why this order

- **The database is useful before the API is.** Slice 001 proves the data loads and reconciles, and lets anyone self-host the raw corpus.
- **Access before data routes.** Slice 002 has only health and status, so every later route is born behind keys, limits and the audit log.
- **Lookup before search.** Lookup is exact and small, gives the golden set its first home, and is what citation checking needs.
- **A private deployment early (004).** Real latency and load times on the target machine shape search (006), not the other way round.
- **MCP without a sign-in service first (008).** The tools become usable from AI apps as soon as lookup, verify and search exist, whatever is decided about remote sign-in. Slice 009 then adds the hosted endpoint.
- **The website follows the API** because every page is a call to an existing route.

## Rules for every slice

- Tests first: contract, access (no key, revoked, wrong scope, suspended, over limit) and failure tests before code.
- A slice that touches a contract file notes whether the change is breaking. The NyayaSetu local app depends on these contracts and on the client package, so a breaking change is announced in the pull request and gets a new tool or route version, not a silent change.
- Nothing deployment-specific is committed: no hostnames, addresses or keys (constitution VIII).
