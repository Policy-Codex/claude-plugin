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
2. In Claude Code:

   ```
   /plugin marketplace add Policy-Codex/claude-plugin
   /plugin install policycodex@policycodex
   ```

   Claude Code asks for the API key and keeps it in its credential store (the
   macOS Keychain), not in `settings.json`. Change it later with
   `/plugin configure policycodex@policycodex`. From a script:
   `claude plugin install policycodex@policycodex --config api_key=pcx_...`.

3. Run `/mcp` to see `policycodex` connected.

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

Each developer is asked for their own key when the plugin is first enabled. Never commit a key.

## MCP only (no plugin)

```bash
claude mcp add --transport http policycodex https://mcp.policycodex.cloud/mcp \
  --header "Authorization: Bearer pcx_..."
```

## Release

Edit the source in the main PolicyCodex repo (`apps/claude-plugin/`), never this
mirror. Release steps: `docs/CLI.md` → "Claude Code plugin (apps/claude-plugin)".
