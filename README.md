# NyayaSetu Server

An open-source legal database service for Indian law. It serves public court judgments through a REST API and through MCP tools, so lawyers and developers can search and verify judgments from Claude, Antigravity, Cursor or any other MCP-capable AI client, or from their own programs.

> **Status: planning.** This repository holds the design and the API and tool contracts. No code is published yet. The design is in [docs/architecture.md](docs/architecture.md); planned work is in [docs/roadmap.md](docs/roadmap.md).

## What it offers

- **Judgment database**: Supreme Court of India and Rajasthan High Court judgment records (about 1.15 million), from the open datasets of Indian Supreme Court and High Court judgments published on AWS Open Data, licensed CC-BY-4.0. The first release covers case details (title, parties, judges, dates, case numbers, citations, CNR, disposal); full text comes later.
- **REST API**: look up a judgment by neutral citation, SCR citation or CNR; search by words, party names and filters; verify the citations in a piece of text; export result lists. [OpenAPI contract](docs/contracts/api.openapi.yaml).
- **MCP tools**: `search_judgments`, `get_judgment`, `lookup_judgment`, `verify_judgment_citations`, `corpus_status`. All read-only. [Tool contract](docs/contracts/mcp-tools.json).
- **Website**: shows what the database covers, offers small utilities for legal work (citation checker, judgment lookup, search) and a guide system for setup and use. [Website plan](docs/website.md).

## Privacy

The service holds public judgments only. It never stores client or case data, and it never stores the text of your searches (see [auth and errors](docs/contracts/auth-and-errors.md)). Even so, searches travel over the internet: **do not put a client's name or private facts into a search.** Search for the legal issue, the provision or the parties of a reported judgment instead.

## How to connect (once the public instance is live)

| You use | Connect to | Sign-in |
|---|---|---|
| An AI app or IDE with remote MCP | `https://mcp.<domain>/mcp` | email one-time code |
| Your own program | `https://api.<domain>/v1/...` | personal API key |

Access is by request while the service is in pilot. Step-by-step guides will live on the website and in [docs/guides](docs/guides/).

## Run your own copy

The service is designed to self-host: PostgreSQL 17 plus three small containers (API, MCP server, website) and a loader that downloads the open data. Any HTTPS reverse proxy or tunnel can sit in front. Instructions arrive with the code.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md). Please report security problems privately as described in [SECURITY.md](SECURITY.md).

## Licence

The code is licensed under the [Apache License 2.0](LICENSE). The judgment data is not covered by it: it stays under its own CC-BY-4.0 licence, and every record the service returns carries its source and licence.
