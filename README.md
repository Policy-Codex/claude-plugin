# PolicyCodex plugin for Claude Code

Brings your organisation's governed standards into Claude Code:

- **MCP server** `policycodex` (`list_domains`, `get_statements`, `get_rfc`, `check_compliance`)
- **Skill** `policycodex-standards`: Claude fetches the relevant statements before it writes code and checks its diff before it finishes
- **Command** `/policycodex:policycodex-check [base] [domain]`: checks the current branch against enforced standards

This folder is a self-contained Claude Code plugin marketplace. Publish it as the
public repo `Policy-Codex/claude-plugin` (the main repo is private, and Claude Code
needs to be able to clone the marketplace).

## Install (for customers)

In Claude Code:

```
/plugin marketplace add Policy-Codex/claude-plugin
/plugin install policycodex@policycodex
```

Then run `/mcp`, choose `policycodex` and sign in with your PolicyCodex account.
If you belong to more than one organisation, pick the one to use on the consent
screen. No API key is needed.

To pick up new versions: `/plugin marketplace update policycodex`, then update
the plugin.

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

Each developer signs in with their own PolicyCodex account.

## MCP only (no plugin)

```bash
claude mcp add --transport http policycodex https://mcp.policycodex.cloud/mcp
```

Then sign in through `/mcp`. Scripts and CI can send an org API key instead
(`Authorization: Bearer YOUR_API_KEY`, from Settings → API keys).

## Release

Edit the source in the main PolicyCodex repo (`apps/claude-plugin/`), never this
mirror. Release steps: `docs/CLI.md` → "Claude Code plugin (apps/claude-plugin)".
