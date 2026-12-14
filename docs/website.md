# Website plan

A small, fast website on the same server. Server-rendered pages (FastAPI and Jinja templates, no JavaScript build), reading everything through the API. Three jobs:

## 1. Show what the database offers

- **Home**: what NyayaSetu Server is, what it covers, how to connect in two minutes, the privacy rule.
- **Coverage**: judgments per court and year, latest snapshot date, what is and is not searchable yet. Live from `GET /v1/corpus/coverage`.
- **Status**: up or down, snapshot dates, recent incidents.

## 2. Utilities for legal work

Each is a page over an existing API route, usable without an account at a low rate limit, and with an account at the normal limit:

| Utility | What it does | API route |
|---|---|---|
| Citation checker | Paste text; each judgment citation is marked verified, not found or ambiguous, with the matched record | `POST /v1/citations/verify` |
| Judgment lookup | Neutral citation, SCR citation or CNR to the full record, with a ready-to-copy citation line | `GET /v1/judgments/lookup` |
| Judgment search | Words, party names, court, year, judge and disposal filters | `POST /v1/judgments/search` |
| Export | Download a result list as CSV with the source and licence line | `POST /v1/judgments/export` |

Later, when the data is there: full-text search with passages, citation graph ("cited by"), similar judgments, and statute tools such as old-to-new criminal law section mapping.

Utilities never ask for or keep client details, and each shows the privacy rule next to its input box.

## 3. A proper guide system

Guides are Markdown files in [docs/guides](guides/), so anyone can improve them through a pull request; the website renders them with a sidebar, search and "edit this page" links.

| Section | Guides |
|---|---|
| Getting started | What it is; request access; your first search |
| Connect an AI client | Claude; Antigravity; Cursor and other MCP clients; the NyayaSetu local app |
| Using the tools | One page per MCP tool and utility, with examples and error codes |
| API | Keys; reference generated from the OpenAPI contract; rate limits; error codes |
| Data | Sources and licences; coverage; how citations are matched; known gaps |
| Privacy and safety | What is stored and what is not; what not to type into a search |
| Self-hosting | Requirements; loading data; backups; upgrades |
| Contributing | Development setup; tests; how to propose changes |

## Account pages

Signed in: request access, see and revoke your API keys, today's usage. Needs these API routes (planned): `POST /v1/access-requests`, `GET/POST/DELETE /v1/me/keys`, `GET /v1/me/usage`.
