# SONOLYTICA 0.2.6

**Listed in the official MCP Registry.**

This is a packaging release. No schema change, no model change, no CLI or MCP
behaviour change.

## MCP Registry

- Added `server.json` for `io.github.neksand/sonolytica` (OCI package
  `ghcr.io/neksand/sonolytica:v0.2.6`, stdio transport, argument `mcp`).
- The Docker image now carries the
  `io.modelcontextprotocol.server.name="io.github.neksand/sonolytica"` label
  used to verify ownership.
- Run the server in a client with
  `docker run -i --rm -v sonolytica-data:/data ghcr.io/neksand/sonolytica:v0.2.6 mcp`
  or configure the native binary (`sonolytica mcp`) as before.

## Unchanged

- Schema 1.6.0, 14 models, 17 query subcommands, 14 MCP tools.
- 187 model-free / 204 all-features tests.
- Windows/macOS/Linux binaries and Docker GHCR (`latest`, `v0.2.6`).
