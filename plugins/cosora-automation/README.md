# Cosora Automation for Claude

This plugin connects Claude Code and Claude Code Desktop to Cosora Automation MCP and installs the Cosora master workflow skill.

## Install from the Cosora marketplace

```text
claude plugin marketplace add Cosora-Solutions-Hub/cosora-claude-plugins
claude plugin install cosora-automation@cosora --scope user
```

When Claude enables the plugin, paste the `cosora_mcp_` token from **Cosora Dashboard → Agent Connection** into the protected configuration prompt.

Run `/reload-plugins`, then open `/mcp`. The `cosora_automation` server must show as connected and expose tools.

## Verify

Use this read-only prompt:

```text
Load my active Cosora workspace and research demand intent in Vietnam for AI workflow automation. Do not create, publish, or schedule content.
```

The plugin must load the active workspace and use Cosora MCP tools instead of answering from assumptions.
