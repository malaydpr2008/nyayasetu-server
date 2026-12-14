# MCP tool conventions

- **Contract file**: [mcp-tools.json](mcp-tools.json) lists each tool with `name`, `version`, `read_only`, `open_world`, `costs_money`, `description`, `input` and `output` JSON Schemas (Draft 2020-12). Shared pieces live under `$defs`. Code generates its schemas from models, and a test checks they match this file.
- **Names**: lower-case verb plus object (`search_judgments`). A breaking change adds `<name>_v2` and keeps the old tool for one release. Adding an optional input or an output field is not breaking.
- **Annotations**: `read_only` → `readOnlyHint: true`; `open_world` → `openWorldHint: true`. Every tool here is read-only and free.
- **Errors**: MCP error results (`isError: true`) whose structured content is `{"error": {"code": "...", "message": "...", "retryable": false, "details": {}}}`. Codes: `NOT_FOUND`, `INVALID_INPUT`, `NOT_AUTHORIZED`, `RATE_LIMITED`, `DATA_UNAVAILABLE`, `UPSTREAM_UNAVAILABLE`. Meanings and HTTP equivalents are in [auth-and-errors.md](auth-and-errors.md).
- **Values**: dates `YYYY-MM-DD`; text UTF-8, Hindi returned as written; lists over the size cap return `truncated: true` and a `next_cursor`.
- **Output**: structured content matching the output schema, plus a short text summary for the model. Every record carries its `source` and `licence`.
