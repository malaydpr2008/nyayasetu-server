# 0003. Ship a local MCP entry point before the remote MCP server

- **Status:** Proposed
- **Date:** 2026-12-14

## Context
The five MCP tools are thin calls to the API ([ADR-0001](0001-api-first-with-thin-mcp.md)), and the tool definitions already live in a shared client package that the NyayaSetu local app will also use. The remote MCP server additionally needs a public hostname, a sign-in service ([ADR-0002](0002-remote-mcp-sign-in.md), still open) and deployment work. Until those exist, nobody could use the tools from an AI app, even with a working API and a personal key.

## Decision
- The shared client package `nyayasetu_corpus_client` gets a small command, `nyayasetu-corpus-mcp`, that runs the same five tools as a local `stdio` MCP server. It reads the API address and the person's own API key from environment variables and calls the API like any other program.
- This ships in slice 008, before the remote server (slice 009). The remote server reuses the same tool definitions and adds only transport and sign-in.
- Tool names, inputs, outputs and error codes are identical in both, and one contract test runs against both.

## Alternatives considered
- **Wait for the remote server:** the tools stay unusable until sign-in is decided and deployed.
- **A separate local package:** two copies of the tool definitions would drift.

## Consequences
- AI apps that start local MCP servers (most desktop apps and IDEs) can use the tools as soon as the API has lookup, verify and search.
- The person's API key sits in their app's MCP settings. Guides must say how to store and revoke it.
- The tools' `UPSTREAM_UNAVAILABLE` error is needed from day one, because a local server can run while the API is unreachable.
