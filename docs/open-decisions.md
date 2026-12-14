# Open decisions

Choices only the maintainer can make. Each lists the options and which slices wait on it. Nothing here is settled by the slice map or the specs; where a spec needs an answer it marks the gap.

| # | Decision | Options | Blocks |
|---|---|---|---|
| D1 | **Which service holds the read-only database login?** | (a) The API only, as in [ADR-0001](decisions/0001-api-first-with-thin-mcp.md): the MCP server has no database driver and calls the API. (b) The MCP server gets its own read-only login on the database, as some hosting plans for this machine assume. | 009, and how the host creates logins (004) |
| D2 | **Do outside people and their apps call the server?** | (a) Yes, by approved request, as this README says: other lawyers and developers from their own AI apps and programs. (b) Only the maintainer and their own tools for now. The answer decides whether OAuth sign-in is needed at all. | 009, 011, 012 |
| D3 | **Which public addresses?** | (a) Subdomains of an existing domain the maintainer already owns (free). (b) A new domain for NyayaSetu (yearly cost). Either way three hostnames: website, `api.` and `mcp.`. | 004 hostnames, 009, 010 |
| D4 | **How do remote MCP clients sign in?** | See [ADR-0002](decisions/0002-remote-mcp-sign-in.md). (a) Cloudflare Access with managed OAuth, as the architecture assumes; its Zero Trust sign-up was found to ask for payment details even on the free plan. (b) Our own small OAuth server inside the API, with an emailed one-time code. (c) No OAuth for now: personal API keys only, in the local MCP entry point (slice 008) and as a header for remote clients that allow one. | 009, 012 |
| D5 | **Accept the foundations.** | Accept [ADR-0001](decisions/0001-api-first-with-thin-mcp.md), [ADR-0003](decisions/0003-local-mcp-entry-point-first.md) and the [draft constitution](../.specify/memory/constitution.md), or ask for changes. The local app's matching design record (API first, MCP as a thin client, two repositories) was accepted on 2026-12-14; acceptance here is still to be recorded. | Plans and tasks for every slice |

Settled already, recorded here so they aren't reopened by accident: Apache-2.0 for the code and CC-BY-4.0 kept for the data; public judgments only, no client data; no search text stored; PostgreSQL 17; GitHub Spec Kit, with project documents written before any code; the NyayaSetu local app is finished and released first, and this server is built after it. None of D1 to D4 blocks the local app, which reaches this server with a personal API key whatever is chosen.
