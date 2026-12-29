# Connection guide history

## 2026-12-29 · 0.1.0

The first connection guide brings the server settings, task search skill and example requests into one package. This lets clients query the live Satport catalog as it changes. The [setup guide](../../README.md) and [skill](../../skills/satport/SKILL.md) describe the four read-only tools returned by `tools/list`. The [example requests](../../examples/) cover English and Korean searches, quotes and a synthetic CSV check. Prices come from live quotes.

## 2026-12-29 · 0.1.1

The [skill](../../skills/satport/SKILL.md) now explains how to select a short, public search phrase in the client and check whether a result fits. The [guide](../../README.md) links to [examples in nine languages](../../examples/tasks.md). The connection URL and permissions are unchanged.

## 2026-12-29 · A2A examples

The [connection guide](../../README.md) now covers the public Agent Card and two A2A 1.0 messages. The [search](../../examples/a2a-search.json) and [quote](../../examples/a2a-quote.json) show the same PDF table task as the MCP examples. The plugin remains at 0.1.1. These examples add no server permissions.

## 2026-12-29 · Three more clients

The [guide](../../README.md) adds OpenCode v2 setup and optional configuration examples for [Hermes Agent](../../examples/hermes.yaml) and [goose](../../examples/goose.yaml). The Hermes example selects only search and quote. The guide distinguishes the website skill from the skill in this repository. The existing manifests, skill, server URL and plugin version are unchanged.

## 2026-12-29 · Document conversion

The [guide](../../README.md) now links to the dedicated MarkItDown connection and the browser editor. Satport Connect still installs a single server for discovery, price checks and data checks. Document conversion requires a separate user choice.

## 2026-12-29 · 0.1.2

Earlier examples read tools, offers and products. The current catalog also returns independent listings in `community`. A local test with 101 synthetic listings found a match only on the second page through HTTP, MCP and A2A. The [skill](../../skills/satport/SKILL.md) and [setup guide](../../README.md) now cover empty pages and separate independent links from priced offers. The [examples](../../examples/tasks.md) show how to describe an unverified link. The server, permissions and payment boundary stay the same.

## 2026-12-29 · Cursor setup and tool reference

The [guide](../../README.md) now shows the [Cursor and Grok Build Agents Window configuration](../../examples/cursor.json) inline so readers can check the server URL before copying it. A new table describes the four MCP tools. The search example shows how to retry an empty result with a short task phrase while keeping personal details out of the query. The installation files and the skill are unchanged.

## 2026-12-29 · 0.2.0

The skill previously stopped at a listing even for connected independent APIs. The remote comparison tool now checks current prices with empty requests. The skill can hand a specific approved job to a separate local buyer. No new local program, signing permission or paid tool is installed by this plugin. Updated the README, skill, plugin descriptions, comparison example and Hermes allowlist. Verified the discovery contract and simulated direct payment, same-proof recovery and private attribution with the Satport client and seller kits. See the [buyer guide](https://satport.app/buyer/v1/README.md). The existing remote URLs and other example clients stay unchanged.
