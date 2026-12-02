# Product Map for Claude Code

Product Map's product-management agents as slash commands in Claude Code. `/productmap:product-strategy-roadmap`,
`/productmap:prd-specification`, `/productmap:user-research-planner` and the others answer with your project's knowledge base as
context, inside your normal coding session.

## Install

```
/plugin marketplace add productmap-ai/product-map-for-claude-plugin
/plugin install productmap@productmap
/mcp
```

`/mcp` shows the `productmap` server; pick it and sign in with your Product Map account in the browser.

Full documentation: [claude-plugin/README.md](claude-plugin/README.md). Website: https://www.productmap.io.
Support: hey@productmap.io.

This repository is the plugin's source: edit it here. The per-agent skills are generated from the Product Map
backend's agent catalogue by a script in the Product Map monorepo, which writes into this checkout.
