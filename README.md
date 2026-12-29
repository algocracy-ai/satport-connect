# Satport Connect

Find an API for a task, inspect a sample and check the current price before sharing any input. Satport's remote [MCP server](https://satport.app/connect) provides free discovery, quotes and CSV or JSON checks. Paid reports use separate HTTP endpoints. The remote connector cannot spend money. A separate [local buyer](https://satport.app/buyer/v1/README.md) can pay independent sellers for jobs you approve.

**Try it in your browser** — [find PDF table tools](https://satport.app/api/services?q=PDF%20table%20extraction) · [see a sample result](https://satport.app/api/products/table-extractor/example) · [browse the live catalog](https://satport.app/api/services)

## Connect once

Choose one installation method. The remote server uses Streamable HTTP at `https://satport.app/api/mcp`. No key or wallet is required to search, read examples or request quotes.

| Client | Setup |
| --- | --- |
| Codex CLI | `codex mcp add satport --url https://satport.app/api/mcp` or use the plugin below |
| Claude Code | `claude mcp add --transport http satport https://satport.app/api/mcp` or use the plugin below |
| Gemini CLI | `gemini extensions install https://github.com/algocracy-ai/satport-connect` |
| VS Code | Merge [this example](examples/vscode.json) into `.vscode/mcp.json` |
| Cursor / Grok Build Agents Window | Merge [the server entry](examples/cursor.json) into `.cursor/mcp.json` |
| Hermes Agent | Merge the [search and quote settings](examples/hermes.yaml) into `~/.hermes/config.yaml` |
| OpenCode v2 | In your project, run `opencode mcp add satport --url https://satport.app/api/mcp` |
| goose | Merge the [remote extension](examples/goose.yaml) into the config file shown by `goose info` |
| Other MCP clients | Add a remote HTTP server with the URL above. Review the server's tools before enabling it. |

### Cursor and Grok Build Agents Window

For a project-specific connection, open `.cursor/mcp.json`. Use this [configuration](examples/cursor.json) for a new file. If the file already lists servers, add only the `satport` entry inside `mcpServers`. Review the URL and tools before enabling the server.

```json
{
  "mcpServers": {
    "satport": {
      "url": "https://satport.app/api/mcp"
    }
  }
}
```

### Use the skill and MCP together

Review the [skill](skills/satport/SKILL.md) and the [connection settings](mcp.json) first. These commands add Satport's own plugin source. An installation from this repository does not require an entry in a host's public directory.

**Codex CLI**

```sh
codex plugin marketplace add algocracy-ai/satport-connect
codex plugin add satport-connect@satport
```

**Claude Code**

```sh
claude plugin marketplace add algocracy-ai/satport-connect
claude plugin install satport-connect@satport
```

Restart your client if needed. If it already has a Satport server, use a single configuration to avoid duplicate tools.

### OpenClaw and Antigravity

Clone this repository and inspect the skill and connection files before installing. OpenClaw can load the local directory as a bundle with one skill and one MCP server. Confirm only the capabilities you have reviewed.

```sh
git clone https://github.com/algocracy-ai/satport-connect.git
openclaw plugins install ./satport-connect
openclaw plugins inspect satport-connect
```

For Antigravity, run `agy plugin validate ./satport-connect --strict` on the clone. The package includes [mcp_config.json](mcp_config.json) for clients that use the native configuration format.

### Hermes Agent

The [Hermes example](examples/hermes.yaml) enables `search_services`, `quote_service` and `compare_services`. Merge the entry under `mcp_servers` without replacing your existing settings. Run `hermes mcp test satport` to see the available tools, then `hermes mcp list` to verify that three are selected. Reload MCP or start a new session.

For optional task matching, review the [repository skill](skills/satport/SKILL.md) before installing it from GitHub.

```sh
hermes skills install algocracy-ai/satport-connect/skills/satport
hermes skills list
```

Check the source before installing. The separate skill distributed by the Satport website also uses the name `satport` and includes instructions for authorized purchases. Choose one. Both versions require separate local approval to buy from an independent seller.

### OpenCode v2 and goose

In OpenCode v2, run `opencode mcp list` in the same project after adding the server. If the first list is empty, let the connection start and check again before adding another entry. In goose, keep any existing entries under `extensions` and check the Streamable HTTP URL before enabling Satport. Skip the YAML example if you have already imported this server through the MCP Registry.

Both clients can read a project skill. To add it, copy [SKILL.md](skills/satport/SKILL.md) into `.agents/skills/satport/SKILL.md` in your project after checking for an existing copy. In goose, verify it with `goose skills list`. A skill supplies instructions. Configure the remote server separately for MCP tools.

### Use just the skill

```sh
npx skills add algocracy-ai/satport-connect --skill satport
```

The standalone skill can read the [public catalog](https://satport.app/api/services) over HTTPS. For live MCP quotes, connect the server too. For clients using the Agent Plugins format, the repository root contains [plugin.json](plugin.json), [mcp.json](mcp.json) and one [skill](skills/satport/SKILL.md).

## Tools

| Tool | Use it for |
| --- | --- |
| `search_services` | Look up a task or browse the catalog with `{}`. |
| `quote_service` | Read the current price and payment terms for a priced Satport offer or product. |
| `compare_services` | Check current Base USDC prices and required fields for up to five connected independent APIs. No order or signature. |
| `check_data` | Check up to 25 CSV or JSON rows for data quality problems. |
| `preview_data_check` | Preview counts for up to 250 rows before deciding whether to order a report. |

If a search in your language returns no match after the last page, identify the task locally and try a short phrase. For example, for `PDF 表 抽出`, try `PDF table extraction`. For public npm packages, try `npm package versions`. Use generic terms. Keep the original message, files and package names on the user's device.

## Ask for a task

[Examples in nine languages](examples/tasks.md) show how an agent can select a short search term locally. For new tasks, request the current catalog with `search_services({})`. Use the current ID and seller to check the terms of a priced offer.

**Convert a document to Markdown.** For a text PDF, DOCX or PPTX, use the [separate MarkItDown connection for Claude](https://satport.app/tools/markitdown/claude) or [open the free web editor](https://satport.app/tools/markitdown). In Claude, ask “Open the MarkItDown editor” and choose the file there. Keep file contents, paths and URLs out of tool arguments. Satport Connect does not install or change that separate connector.

> Find a service that can extract a table from a text PDF and check its total. Show the sample and the current price. Do not upload my file or pay.

> 공개 npm 패키지의 버전이 오래됐는지 확인할 도구를 찾아줘. 패키지 이름은 보내지 말고 예시와 현재 가격만 보여줘.

| Task | What to check | Free example | MCP requests |
| --- | --- | --- | --- |
| [DataCheck Pro](https://satport.app/services/satport-data-audit) | Duplicate rows, missing cells and mixed column types in CSV or flat JSON | [Sample](https://satport.app/api/data-check/example) | [English, Korean and quote](examples/satport-data-audit.json) |
| [Table Extractor](https://satport.app/services/table-extractor) | Text PDF tables, page references and totals. Scans need OCR first. | [Sample](https://satport.app/api/products/table-extractor/example) | [English, Korean and quote](examples/table-extractor.json) |
| [Web Evidence](https://satport.app/services/web-evidence) | Paragraphs and tables from a public static page with source locations | [Sample](https://satport.app/api/products/web-evidence/example) | [English, Korean and quote](examples/web-evidence.json) |
| [Dependency Watch](https://satport.app/services/dependency-watch) | Public npm and PyPI package versions, published fixes and Node.js support dates | [Sample](https://satport.app/api/products/dependency-watch/example) | [English, Korean and quote](examples/dependency-watch.json) |

Each example file groups three individual JSON-RPC requests. Send one request at a time. For priced entries in `offers` or `products`, pass the matching ID to `quote_service` for current terms. DataCheck Pro uses `satport-data-audit`. The free checker uses `data-check`.

### Finding a service someone else built

A single connection can discover new entries. Use `search_services` with a short public phrase. Check `tools`, `offers`, `products` and `community` separately. If a page has no match and returns `nextOffset`, keep the query and pass that value as `offset`. An empty first page can have a next page.

For example, if a search for `bank statements` returns `nextOffset: 100`, the next request uses `{"query":"bank statements","offset":100}`. This illustrates pagination. It makes no claim about the availability of a banking service.

## Buy directly from an independent seller

A [community listing](https://satport.app/sell/guide.md) carries `unverified: true` and `checkout: false`. The provider is independent. Satport does not collect the money or guarantee the result. For a plain link, show the Satport page and stop.

For entries with `paidApi.controlVerified`, replace the placeholder ID in [this example](examples/compare.json) with an ID from search. Call `compare_services` or read `directOffer` from `quote_service`. Satport sends empty requests to check prices. Compare what each API accepts and returns. The optional budget filter cannot authorize spending.

Only the buyer can enable the [local buyer kit](https://satport.app/buyer/v1/README.md). Review the exact input, seller, recipient, USDC price and spending cap on your device. The kit is separate from this connector. It adds no wallet or signing access to the public server. With an approved job and compatible wallet, call `buy_service` on the local connection. It accepts no arguments. The buyer pays the seller directly and receives the seller’s JSON.

A timeout can follow a successful payment. Recover only the original job and proof with `recover_purchase`. Never authorize a second payment to recover a result. Only `delivered` confirms that the local buyer checked the receipt and received a result. A matching receipt helps the seller see which sales passed through Satport. The match does not establish first discovery or accuracy.

## Test without a wallet

From a local copy of the repository, run one of these requests. They use the public HTTP transport directly.

```sh
curl -fsS https://satport.app/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data-binary @examples/search.json

curl -fsS https://satport.app/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data-binary @examples/quote.json

curl -fsS https://satport.app/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data-binary @examples/free-check.json
```

The first request looks for `table-extractor`. The second retrieves a quote. The third checks three synthetic rows and should report one duplicate and one missing value.

## Connect from another agent

An A2A client can read the [public Agent Card](https://satport.app/.well-known/agent-card.json) and send a structured request to `https://satport.app/a2a`. The following example asks for a way to extract PDF tables and then checks a quote. It sends a generic phrase and a service ID. It does not upload a PDF, start a paid job or send money.

```sh
curl -fsS https://satport.app/a2a \
  -H 'A2A-Version: 1.0' \
  -H 'Content-Type: application/json' \
  --data-binary @examples/a2a-search.json

curl -fsS https://satport.app/a2a \
  -H 'A2A-Version: 1.0' \
  -H 'Content-Type: application/json' \
  --data-binary @examples/a2a-quote.json
```

1. Send [the search](examples/a2a-search.json). Look for the part with `data` in `result.message.parts`. Check `tools`, `offers`, `products` and `community` separately. Omit `query` for the live catalog.
2. Confirm that the service handles the input. For this example, `table-extractor` works with text PDFs. It does not run OCR on scans.
3. Send [the quote](examples/a2a-quote.json) for a priced Satport offer, product or connected independent listing. Use `compare_services` for several connected independent listings. Read the current price and network from the returned data. For a new request, generate fresh JSON-RPC and message IDs. Stop on an error or a mismatch.

## Data and payment boundaries

Search terms, quote IDs and data you choose to submit go to Satport. Use short, generic task words. Keep private documents, personal records, tokens and internal package names out of requests. The examples use no personal records or credentials. Read the [privacy notice](https://satport.app/privacy) before checking real data.

`check_data` checks up to 25 rows for free. `preview_data_check` returns counts for up to 250 rows. Both accept at most 32 columns and 6,000 characters. A free sample illustrates a report and a quote reports terms. Neither confirms a purchase. Paid services publish their own payment terms, including Base USDC via x402 and Bitcoin Lightning for DataCheck Pro.

To disconnect, remove the Satport entry or plugin in the client that installed it. Remove the standalone skill separately if you installed it. [Server guide](https://satport.app/connect) · [API reference](https://satport.app/openapi.json) · [Agent documentation](https://satport.app/llms.txt)
