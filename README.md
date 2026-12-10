# chartflow

Flowchart links from text: turn Mermaid syntax or an outline into view and edit links, templates. chartflow is a local forwarding client for the hosted MCP service at flowsimp.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`create_flowchart`** — Turn Mermaid flowchart or graph syntax, or an indented outline, into FlowSimp links. Required: `text`.
- **`list_templates`** — List every built-in FlowSimp template.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/chartflow mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "chartflow": {
      "command": "npx",
      "args": ["-y", "@reneturcios/chartflow", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/chartflow
docker run --rm ghcr.io/cloudcorprecords/chartflow create_flowchart '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
chartflow create_flowchart '{"text":"test text"}'
chartflow list_templates '{}'
chartflow --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `CHARTFLOW_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://flowsimp.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so chartflow sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `chartflow error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 2 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
