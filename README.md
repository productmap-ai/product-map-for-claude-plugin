# Product Map for Claude Code

Product Map's product-management agents as slash commands in Claude Code. `/pmap:product-strategy-roadmap`,
`/pmap:prd-specification`, `/pmap:user-research-planner` and the others answer with your project's knowledge base as
context, inside your normal coding session.

## Install

```
/plugin marketplace add productmap-ai/product-map-for-claude-plugin
/plugin install pmap@productmap
/mcp
```

`/mcp` shows the `productmap` server; pick it and sign in with your Product Map account in the browser.

For a local checkout: `/plugin marketplace add /path/to/product-map-for-claude-plugin` (the marketplace file is
at the repository root), or `claude --plugin-dir /path/to/product-map-for-claude-plugin/claude-plugin`.

Full documentation: [claude-plugin/README.md](claude-plugin/README.md). What the plugin sends to Product Map, what it
changes on your machine and which permissions it asks for: [Data and permissions](claude-plugin/README.md#data-and-permissions). Website: https://www.productmap.io.
Support: hey@productmap.io or https://discord.gg/DKHX4Wf9rs. Documentation: https://www.productmap.io/resources. Privacy policy: https://www.productmap.io/privacy-policy. Terms:
https://www.productmap.io/terms-of-use. The connector the plugin declares is the Product Map MCP server at
https://app.productmap.io/platform-api/mcp.

This repository is the plugin's source: edit it here. The per-agent skills are generated from the Product Map
backend's agent catalogue by a script in the Product Map monorepo, which writes into this checkout.
