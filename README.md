# neve

A Claude plugin marketplace — the **neve** namespace. Add it once and install
any plugin it serves as `<plugin>@neve`.

Currently serves:

- **aeat** — an AI tax-assistant console for Spanish taxes (Modelo preparation,
  verification, and export). It never files live: you submit to AEAT yourself
  and remain responsible for every declaration.

## Install (Claude Code)

```
/plugin marketplace add nevenincs/neve-marketplace
/plugin install aeat@neve
/plugin enable aeat@neve
```

In the Claude desktop app / Cowork: add this marketplace, then install the
`aeat` plugin from the plugin browser and pick a persona in its configure step
(leave blank for the full surface).

Requires [`uv`](https://docs.astral.sh/uv/): the plugin's MCP server runs
locally as `uvx --from "aeat-cli[agent]==<version>" aeat-mcp` from the published
PyPI package. Your source documents (invoices, statements, evidence bytes)
never leave your machine; the first tool call surfaces the full privacy
disclosure.

## Generated content — do not edit

`plugins/aeat/` and `.claude-plugin/marketplace.json` are GENERATED from the
single authored harness source in
[`nevenincs/aeat`](https://github.com/nevenincs/aeat) by `aeat app agent`
(see that repo's RELEASING.md). Changes belong there; this repo only serves the
artifact.
