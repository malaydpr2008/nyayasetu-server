# Roadmap

The build order in small slices is in [slice-map.md](slice-map.md); choices still open are in [open-decisions.md](open-decisions.md).

1. **Database and API**: migrations; loader for both datasets with count checks; health, status, lookup, batch lookup, full record, coverage; search; citation verification; export. Tests first.
2. **Remote MCP server**: shared client package; five tools; sign-in; checks with real MCP clients.
3. **Website**: home, coverage, status, guides; then utilities; then access requests and account pages.
4. **Local app bridge**: the NyayaSetu local app can use these tools with the lawyer's key, and keeps working offline when the server is down.
5. **Full text**: text extraction, passages and page numbers in results, citation graph, similar judgments.
6. **Statutes** (optional): statute lookup and section mapping for clients without the local app.
