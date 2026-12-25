# Baltic Firms MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-vjvasiljev-balticfirms-mcp-7450a5cd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-vjvasiljev-balticfirms-mcp-7450a5cd)


Company data of Lithuania, Latvia and Estonia from the official registers, for AI agents. This repository holds the connection files for the remote [Baltic Firms](https://www.balticfirms.eu) MCP server: a Claude Code plugin, a Gemini CLI extension, an Agent Skill and the MCP Registry manifest. The server itself runs at Baltic Firms; there is nothing to install or host.

- Server: `https://www.balticfirms.eu/mcp` (streamable HTTP)
- Auth: API key in the `X-API-Key` header
- Registry name: `eu.balticfirms/baltic-firms`
- Read-only

As of the data release of 2026-12-11 ([facts.json](https://www.balticfirms.eu/facts.json)): 1,428,255 register entries (553,331 in Lithuania, 491,243 in Latvia, 383,681 in Estonia), of them 828,713 active companies.

## Get a free API key

Sign up at <https://www.balticfirms.eu/en/developers> (one key per e-mail address; the key comes by a mailed link). The free key has a monthly number of calls; [paid plans](https://www.balticfirms.eu/en/developers/plans) have more, and the same key keeps working after an upgrade.

Then put it in your environment:

```sh
export BALTICFIRMS_API_KEY=your-key
```

## Connect

### Claude Code

As a plugin (adds the MCP server and the `baltic-firms` skill):

```sh
/plugin marketplace add vjvasiljev/balticfirms-mcp
/plugin install baltic-firms@balticfirms
```

Or the MCP server alone:

```sh
claude mcp add --transport http baltic-firms https://www.balticfirms.eu/mcp \
  --header "X-API-Key: $BALTICFIRMS_API_KEY"
```

Or copy [`.mcp.json`](.mcp.json) into your project.

### Claude Desktop and claude.ai

Settings → Connectors → Add custom connector, URL `https://www.balticfirms.eu/mcp`. If your client cannot send a header, use a local bridge in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "baltic-firms": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.balticfirms.eu/mcp",
               "--header", "X-API-Key:${BALTICFIRMS_API_KEY}"],
      "env": { "BALTICFIRMS_API_KEY": "your-key" }
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json` or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "baltic-firms": {
      "url": "https://www.balticfirms.eu/mcp",
      "headers": { "X-API-Key": "${env:BALTICFIRMS_API_KEY}" }
    }
  }
}
```

### Gemini CLI

```sh
gemini extensions install https://github.com/vjvasiljev/balticfirms-mcp
```

The extension asks for the key once (stored as `BALTICFIRMS_API_KEY`).

### Any MCP client

Streamable HTTP transport, URL `https://www.balticfirms.eu/mcp`, header `X-API-Key: <your key>`. The manifest in [`server.json`](server.json) is the one published in the [MCP Registry](https://registry.modelcontextprotocol.io).

## Tools

| Tool | What it returns |
|---|---|
| `search_companies` | Companies by name, registration code or VAT number, or by country, NACE activity and size |
| `get_company` | Registry profile: legal form, status, dates, address, activities, capital, VAT, LEI, latest key figures, section counts |
| `get_financials` | Annual reports by fiscal year: revenue, profit, assets, equity, liabilities, labour costs, employees (EUR) |
| `get_officers_and_owners` | Companies that own, control or manage it; persons in roles (Estonia, Latvia) |
| `get_public_money` | Public contracts won as a supplier, grants and state aid received |
| `get_courts_and_risks` | Court rulings with the company as a party (Latvia) |
| `get_jobs` | Job ads from the Lithuanian employment service |
| `get_licences` | Licences and permits from the official registers |
| `get_events` | Official notices of Estonian companies (liquidation, bankruptcy, mergers) |
| `get_changes` | History of register changes |
| `get_company_section` | Names, activities, statuses, periods, ratios, signals, checks, risk events, ratings, trademarks, charter, top buyers, similar companies |
| `get_statistics` | Statistics of a country by industry, place and legal form |
| `get_feed` | Companies registered or closed per day |
| `list_datasets` | The official sources, their licences and snapshot dates |

Every number carries its period; money is in EUR. Answers cite the company page and the sources.

## Links

- Developers and REST API: <https://www.balticfirms.eu/en/developers>
- Plans: <https://www.balticfirms.eu/en/developers/plans>
- Methodology: <https://www.balticfirms.eu/en/methodology>

## License

The connection files in this repository are MIT. The data served by the API keeps the licences of its sources (see `list_datasets`).
