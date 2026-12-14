# Access and Errors: 010 Hosted Corpus

Shared by the API ([api.openapi.yaml](api.openapi.yaml)) and the remote MCP server ([mcp-tools.json](mcp-tools.json)).

## Who can call what

```text
Programs, scripts ───────────── Bearer nsk_… (corpus:read [, corpus:export]) ──────────────┐
Lawyer's local NyayaSetu ────── Bearer nsk_… + X-NS-Channel: bridge ───────────────────────┤
                                                                                           ▼
MCP client ──OAuth (Access)──▶ Cloudflare Access ──Cf-Access-Jwt-Assertion──▶ remote MCP ──Bearer nsk_… (act_as)
                                                                                  + X-NS-Acting-Principal ──▶ API ──▶ PostgreSQL
```

| Caller | Hostname | Credential | Checked by |
|---|---|---|---|
| Program or script | `api.<domain>` | personal API key | API |
| Lawyer's local server (bridge) | `api.<domain>` | that lawyer's personal API key | API |
| MCP client (Claude, Antigravity, other IDEs that support remote MCP sign-in) | `mcp.<domain>` | OAuth token from Cloudflare Access (opaque to the client) | Access at the edge, then the MCP server verifies `Cf-Access-Jwt-Assertion` |
| Remote MCP server → API | internal call to the API | the MCP server's own service key with `act_as`, plus `X-NS-Acting-Principal` | API |

Rules:
- `GET /v1/health` is the only route without a credential. It returns `{"status":"ok"}` or `503`, and nothing about the data.
- `X-NS-Acting-Principal` is ignored, and the call refused with `NOT_AUTHORIZED`, unless the key has the `act_as` scope. Limits and the audit log apply to the acting person.
- The person's Access token is never forwarded by the MCP server (MCP authorization spec, token passthrough forbidden).
- The MCP server refuses any request whose `Cf-Access-Jwt-Assertion` is missing, has a bad signature, the wrong `aud` or `iss`, is expired, or names an email that is not an active principal. This holds even if a request somehow reaches it without passing through Access.

## Error model

API errors are `application/problem+json` (RFC 9457) with a `code` member. The MCP tools return the shared MCP error shape (`{"error": {"code", "message", "retryable", "details"}}`, `isError: true`). Codes map one to one:

| `code` | HTTP | When | `retryable` |
|---|---|---|---|
| `NOT_FOUND` | 404 | no judgment with that key or identifier in the corpus | no |
| `INVALID_INPUT` | 422 | schema or rule validation failed; `details.fields` lists each problem | no |
| `NOT_AUTHORIZED` | 401 / 403 | missing, invalid, expired or revoked credential; missing scope; suspended person | no |
| `RATE_LIMITED` | 429 | over a limit; `details.retry_after_s`, also in the `Retry-After` header | yes |
| `DATA_UNAVAILABLE` | 503 | database unreachable, or a dataset not loaded | yes |
| `UPSTREAM_UNAVAILABLE` | n/a (MCP and bridge only) | the API could not be reached or timed out (server or network down) | yes |

The MCP tools use the same error codes, as listed in [mcp-conventions.md](mcp-conventions.md).

A failure never returns an empty or partial list presented as complete . A list cut at the size cap returns `truncated: true` and a `next_cursor`.

## Request and response headers

| Header | Direction | Meaning |
|---|---|---|
| `Authorization: Bearer nsk_…` | in | API key |
| `X-NS-Acting-Principal: <uuid>` | in | remote MCP server only |
| `X-NS-Channel: bridge` | in | set by the lawyer's local server, for the audit log |
| `X-Request-Id` | out | matches the audit row; quote it when reporting a problem |
| `X-Corpus-Snapshot` | out | current dataset snapshot dates, for example `SC=2026-12-01;8_9=2026-12-01` |
| `Retry-After` | out | with `RATE_LIMITED` and `DATA_UNAVAILABLE` |
