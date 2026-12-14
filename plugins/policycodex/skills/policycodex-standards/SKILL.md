---
name: policycodex-standards
description: Apply the organisation's governed engineering standards from PolicyCodex. Use before designing, writing or reviewing code, APIs, infrastructure, docs or runbooks in a repo governed by PolicyCodex, and when the user asks what the standards, rules, policies or RFCs say.
---

# Follow the organisation's PolicyCodex standards

The `policycodex` MCP server serves this organisation's engineering standards as
RFC 2119 statements. Each statement has a stable slug, a level (MUST, MUST NOT,
SHOULD, SHOULD NOT, MAY) and the RFC it comes from.

## Before you write

1. Call `list_domains` once per session to see which domains exist.
2. Call `get_statements` for the domains the task touches (for example
   `api-design` for an endpoint). Default status is `enforced`, which CI blocks
   on; pass `status: "approved"` to see advisory ones too.
3. Read an RFC with `get_rfc` only when a statement's intent is unclear.

## While you write

- MUST and MUST NOT statements are hard constraints. If the user asks for
  something that breaks one, say which statement (by slug) and ask before going
  ahead.
- Follow SHOULD and SHOULD NOT unless there is a stated reason not to; name the
  slug when you deviate.
- Cite slugs, not paraphrases, when you explain a choice the standards drove.

## Before you finish

Run `check_compliance` on the unified diff of your change (`git diff` against
the base branch). Pass the repo file listing as `tree` when docs might be
affected. Fix MUST-level findings; report the rest with their slugs.

If the `policycodex` server is not connected or returns 401, the user needs to
sign in: tell them to run `/mcp`, choose `policycodex` and authenticate with
their PolicyCodex account. A 403 means their account is not in the
organisation they chose; they should reconnect and pick the right one.
