# 0001. The API is the only database client; MCP and the website are thin clients of it

- **Status:** Proposed
- **Date:** 2026-12-14

## Context
The service is reached by AI clients over MCP, by programs over REST and by a website. Each caller needs sign-in, per-person limits and an audit log. The MCP authorization rules forbid an MCP server from passing a user's token through to another service.

## Decision
- A FastAPI service is the only code with a database login, read-only on judgment data.
- The remote MCP server (Streamable HTTP, stateless) and the website have no database driver; they call the API with their own service keys and name the signed-in person.
- Programs use personal API keys; MCP clients sign in with OAuth handled by an access proxy in front of the MCP hostname.
- The service stores public judgment data only, and no search text.

## Alternatives considered
- **MCP server reads the database directly:** two places would enforce limits and logging, and programs would have to speak MCP.
- **PostgREST as the API:** exposes table shapes as the contract; per-tool errors and audit are harder.
- **Our own OAuth server:** more code and risk than an access proxy for a small user base; kept as a fallback.

## Consequences
- One place for access rules, limits and audit; all clients get the same answers.
- One extra network hop for MCP calls (small; measured in tests).
- Searches leave the user's computer, so the privacy rule in the README matters.
