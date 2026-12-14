# PolicyCodex plugin for Claude Code

Brings your organisation's governed standards into Claude Code:

- **MCP server** `policycodex` (`list_domains`, `get_statements`, `get_rfc`, `check_compliance`)
- **Skill** `policycodex-standards`: Claude fetches the relevant statements before it writes code and checks its diff before it finishes
- **Command** `/policycodex:policycodex-check [base] [domain]`: checks the current branch against enforced standards

This folder is a self-contained Claude Code plugin marketplace. Publish it as the
public repo `Policy-Codex/claude-plugin` (the main repo is private, and Claude Code
needs to be able to clone the marketplace).

## Install (for customers)

1. Create an org API key in PolicyCodex → **Settings → API keys**.
2. Export it where Claude Code starts (shell profile, or `env` in `~/.claude/settings.json`):

   ```bash
   export POLICYCODEX_API_KEY=pcx_...
   ```

3. In Claude Code:

   ```
   /plugin marketplace add Policy-Codex/claude-plugin
   /plugin install policycodex@policycodex
   ```

4. Restart Claude Code and run `/mcp` to see `policycodex` connected.

`POLICYCODEX_MCP_URL` overrides the server URL (staging, self-hosted).

## Roll out to a whole team

Commit this to the governed repo's `.claude/settings.json`. Everyone who trusts the
folder is offered the marketplace and the plugin is turned on:

```json
{
  "extraKnownMarketplaces": {
    "policycodex": { "source": { "source": "github", "repo": "Policy-Codex/claude-plugin" } }
  },
  "enabledPlugins": { "policycodex@policycodex": true }
}
```

Each developer still sets their own `POLICYCODEX_API_KEY`. Never commit the key.

## MCP only (no plugin)

```bash
claude mcp add --transport http policycodex https://mcp.policycodex.cloud/mcp \
  --header "Authorization: Bearer $POLICYCODEX_API_KEY"
```

## Release

Bump `version` in `plugins/policycodex/.claude-plugin/plugin.json`, then sync this
folder to the public repo. Users get it with `/plugin marketplace update policycodex`.
