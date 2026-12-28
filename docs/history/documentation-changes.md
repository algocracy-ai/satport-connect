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
