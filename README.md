# stakeguide

Staking network data, Everstake company and product docs, and a staking reward estimator. stakeguide is a local forwarding client for the hosted MCP service at mcp.everstake.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_chains`** — Provides an up to date list of supported blockchain networks by Everstake and info about these chains: fees, aprs, supported currencies, active/inactive statuses, etc.
- **`get_company_profile`** — Complete company information for Everstake: overview, metrics, certifications, products, clients, and contact details.
- **`get_contact_information`** — Comprehensive contact information and routing guide for Everstake inquiries, including social media, company resources, and purpose-specific contact channels.
- **`get_developer_docs`** — Comprehensive developer resources and integration documentation for Everstake's staking and yield infrastructure.
- **`get_integrations`** — Comprehensive integration information for Everstake: custody platform integrations, wallet partnerships, and developer SDKs.
- **`get_products`** — Detailed information about Everstake's product offerings: features, use cases, pricing, and technical specifications.
- **`get_security_profile`** — Comprehensive security and compliance information for Everstake: certifications, audits, infrastructure security, and compliance standards.
- **`get_solutions`** — Industry-specific solutions and integration approaches for different client segments: custodians, exchanges, asset managers, banks, and fintech.
- **`get_uptime_metrics`** — Provides uptime metrics for Everstake services.
- **`staking_calculator`** — Interactive staking reward estimator. Required: `network`, `currency`, `amount`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/stakeguide mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "stakeguide": {
      "command": "npx",
      "args": ["-y", "@reneturcios/stakeguide", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/stakeguide
docker run --rm ghcr.io/cloudcorprecords/stakeguide get_chains '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
stakeguide get_chains '{}'
stakeguide get_company_profile '{}'
stakeguide --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `STAKEGUIDE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.everstake.com`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so stakeguide sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `stakeguide error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 10 tools.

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
