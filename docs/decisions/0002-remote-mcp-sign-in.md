# 0002. How remote MCP clients sign in

- **Status:** Open (needs the maintainer's decision, D4 in [open-decisions.md](../open-decisions.md))
- **Date:** 2026-12-14

## Context
A remote MCP server that other people's AI apps use must sign them in. The MCP authorization rules expect OAuth 2.1 with discovery (RFC 8414, RFC 9728) and forbid the MCP server from passing a person's token on to another service ([ADR-0001](0001-api-first-with-thin-mcp.md) handles that with the MCP server's own service key and an acting-person header).

[architecture.md](../architecture.md) and [auth-and-errors.md](../contracts/auth-and-errors.md) assume Cloudflare Access with managed OAuth in front of `mcp.<domain>`. Two findings since then:
- Managed OAuth is labelled beta, needs clients that send RFC 8707 resource indicators, and documents dynamic client registration but not Client ID Metadata Documents, which newer MCP clients prefer.
- A review of the hosting side found that Cloudflare's Zero Trust sign-up asks for payment details even on the free plan. A no-card rule for the deployment would rule it out.

Whether outside people use the server at all (D2) also decides how much sign-in is needed.

## Options

### A. Cloudflare Access with managed OAuth (current design)
- Access shows the sign-in page (emailed one-time code or Google) and enforces an email allow-list; the MCP server verifies the `Cf-Access-Jwt-Assertion` header on every request.
- **For:** no sign-in code of our own; free for up to 50 people; the website's account pages can sit behind the same Access.
- **Against:** needs the Zero Trust sign-up with payment details; beta; ties self-hosters to Cloudflare; client support must be checked one by one.

### B. Our own OAuth authorization server in the API
- The API issues short-lived tokens for the MCP hostname after an emailed one-time code; the MCP server validates them. The MCP Python SDK has the server-side pieces.
- **For:** no third-party account; works for self-hosters with any reverse proxy; we control client registration.
- **Against:** sign-in code is security-sensitive and ours to maintain; needs outgoing email.

### C. Personal API keys only, for now
- People use the local `stdio` entry point ([ADR-0003](0003-local-mcp-entry-point-first.md)) with their own key, or a remote client that lets them set an `Authorization` header. The remote server accepts a personal key only by checking it with the API and then calling with its own service key, so the person's key is not passed on.
- **For:** nothing new to run; enough for the maintainer and a small pilot.
- **Against:** apps that support only OAuth for remote servers cannot connect; keys are long-lived secrets on people's machines.

## Decision
Not made. Slices 001 to 008 do not depend on it. Slice 009 (remote MCP) and slice 012 (account pages) wait for it.

## Consequences
Whichever option is chosen, [auth-and-errors.md](../contracts/auth-and-errors.md), [architecture.md](../architecture.md) and the README's "How to connect" table are updated in the same change.
