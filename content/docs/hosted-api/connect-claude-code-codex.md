---
title: "Connect Claude Code and Codex"
linkTitle: "Connect Claude Code and Codex"
description: "Add the hosted MagicAF MCP server to Claude Code or Codex with a developer key from the environment, verify it, and fix each error code the server returns."
weight: 1
keywords: [MagicAF MCP, Claude Code MCP, Codex MCP, claude mcp add, codex config.toml, bearer_token_env_var, MAGICAF_API_KEY, Streamable HTTP, MCP troubleshooting, missing_credential]
tags: [hosted-api, mcp, claude-code, codex, setup, troubleshooting]
categories: [guide]
difficulty: beginner
prerequisites:
  - /docs/hosted-api/
---

The hosted MagicAF MCP server gives a coding assistant a short list of tools: Lumen's models, read-only reference lookups, and the MagicAF research methods, all on Intracav's infrastructure. This page is the exact setup for Claude Code and Codex, the one rule that makes it work (the key comes from your environment every time the tool connects), and what each error code means.

{{< prerequisites >}}
- A developer key (`lmk_…`) with the `mcp:connect` scope, from Lumen **Settings › Developer** ([how](https://docs.intracav.ai/developers/developer-keys/)).
- The key exported in the shell or profile your coding assistant starts from:

```sh
export MAGICAF_API_KEY='lmk_…'
```
{{< /prerequisites >}}

The MCP address is:

```text
https://lumen.intracav.ai/api/developer/v1/mcp
```

## Claude Code

Add the server once, for every project:

```sh
claude mcp add --transport http --scope user magicaf \
  'https://lumen.intracav.ai/api/developer/v1/mcp' \
  --header 'Authorization: Bearer ${MAGICAF_API_KEY}'
```

**Keep the single quotes.** With single quotes, your shell passes the text `${MAGICAF_API_KEY}` through unchanged. Claude Code stores that literal in its config and expands it from its own environment each time it connects. The key is never written to Claude Code's config, and after a rotation you only update the variable. With double quotes, the shell expands the variable before Claude Code sees it: the key is frozen into the config, or, if the variable was unset in that shell, an empty `Bearer ` is saved and every connection fails with `missing_credential`.

To share the setup with a repository instead, commit a `.mcp.json` at its root. It names the variable, never the key:

```json
{
  "mcpServers": {
    "magicaf": {
      "type": "http",
      "url": "https://lumen.intracav.ai/api/developer/v1/mcp",
      "headers": { "Authorization": "Bearer ${MAGICAF_API_KEY}" }
    }
  }
}
```

## Codex

Add this table to `~/.codex/config.toml`:

```toml
[mcp_servers.magicaf]
url = "https://lumen.intracav.ai/api/developer/v1/mcp"
bearer_token_env_var = "MAGICAF_API_KEY"
tool_timeout_sec = 120
```

Or add it from the command line:

```sh
codex mcp add magicaf --url https://lumen.intracav.ai/api/developer/v1/mcp \
  --bearer-token-env-var MAGICAF_API_KEY
```

`bearer_token_env_var` names the variable; Codex reads its value when it connects and sends it as `Authorization: Bearer …`. `tool_timeout_sec = 120` gives model calls room to finish. A project-scoped `.codex/config.toml` with the same table works too.

## The environment rule

Both tools read `MAGICAF_API_KEY` from the environment they were started from.

- Export it in your shell profile (`~/.zshrc`, `~/.bashrc`), not only in one terminal tab, if you start the tool from elsewhere.
- A tool that is already running keeps the environment it started with. After you set or change the variable, restart Claude Code or Codex.
- **After rotating a key** in Lumen, the old secret stops working at once: update `MAGICAF_API_KEY` to the new one, then restart the tool.

## Verify

```sh
claude mcp list
```

`magicaf` should show as Connected. Inside a Claude Code session, `/mcp` shows the server and its tools. In Codex, `codex mcp list` lists it and `/mcp` in the Codex TUI shows its tools.

Then ask the assistant to call `magicaf_capabilities`: it returns your plan, the key's scopes, every capability with where it runs, and today's allowance.

## Tools

`tools/list` shows only the tools this key's scopes and plan allow. A tool that was listed is still re-checked when it is called, so a key revoked or narrowed in between is refused.

| Tool | Scope | What it does |
|---|---|---|
| `magicaf_capabilities` | `developer:read` | What this key may do: plan, scopes, each capability with where it runs (hosted or local) and whether it is available, and today's allowance |
| `magicaf_docs` | `developer:read` | The developer guides: with no `topic`, the list; with a `topic`, that guide as Markdown |
| `magicaf_ui_components` | `developer:read` | The Lumen UI component registry, every component type with its props schema |
| `magicaf_usage` | `developer:read` | Usage today and over the last 30 days for this key's workspace |
| `lumen_list_models` | `models:read` | The Lumen models this key may call, with the provider each runs on |
| `lumen_invoke_model` | `models:invoke` | Call a Lumen model (`model`, then `prompt` or `messages`, optional `system`, `max_tokens`, `temperature`); returns the answer and token counts. Input is de-identified first. No streaming over MCP |
| `lumen_list_tools` | `tools:discover` | The reference tools this key may call, with input schemas |
| `lumen_call_tool` | `tools:execute` | Call one reference tool (PubMed, openFDA, ICD-10, RxNorm, clinical calculators and others) by `name` with its `arguments` |
| `research_list_methods` | `research:execute` | The validated statistical methods, optionally for one `category` |
| `research_get_method` | `research:execute` | One method's definition (`method_id`): parameters, assumptions, outputs |
| `research_render` | `research:execute` | Generate a method's R code from `params` and dataset `schemas` (names and types only); run it in your own R session |
| `research_review` | `research:execute` | Rule-based review of an analysis plan |
| `research_check_interpretation` | `research:execute` | Check written conclusions against the results they claim |

Every call needs `mcp:connect` as well, and counts against the same limits as the REST API.

## Protocol details

- **Transport:** Streamable HTTP, stateless. `POST` only, answered with `application/json`; notifications get `202 Accepted`. `GET` and `DELETE` return `405`: the server opens no server-sent stream and issues no `Mcp-Session-Id`, because every request carries its own key.
- **Batches:** a JSON-RPC batch holds 1 to 20 messages. One message is limited to 256 KB.
- **Protocol versions:** `2025-06-18`, `2025-03-26`, `2024-11-05`. A client asking for another version gets `2025-06-18`.
- **Methods:** `initialize`, `ping`, `tools/list`, `tools/call`; `resources/list` and `prompts/list` return empty lists.
- **Browsers:** a request with a web `Origin` other than Lumen's own is refused with `403 origin_not_allowed`. Command-line clients send no `Origin`.
- **Auth failures** are HTTP `401` or `403` with the [error envelope](/docs/hosted-api/limits-and-errors/#error-body), before any JSON-RPC.
- **Tool failures,** including limit refusals, are a normal tool result with `isError: true` and the text `message (code)`, for example `This key is limited to 30 requests per minute. (rate_limited)`, so the model can read and act on them.

## Troubleshooting

Find the code in the tool's error output or in `claude mcp list`, then check this table.

| Status and code | What it means | Fix |
|---|---|---|
| `401 missing_credential` | No key arrived: the header was missing, empty, or still held an unexpanded `${MAGICAF_API_KEY}` | Export `MAGICAF_API_KEY` in the environment the tool starts from and restart it. In Claude Code, check you added the server with single quotes |
| `401 invalid_credential` | The value looks like a developer key but matches none: mistyped, truncated, or from another server | Copy the key again, or create a new one |
| `401 credential_revoked` | The key was revoked, or rotated (the old secret stops at once) | Put the new or replacement key in `MAGICAF_API_KEY` and restart the tool |
| `401 credential_expired` | The key passed its expiry date | Create a new key; an expired key cannot be rotated |
| `401 wrong_credential_type` | The value is not a developer key: a Lumen sign-in token, or a website assistant `sk_` key | Use an `lmk_` key from **Settings › Developer**. If the value starts with `$`, it is an unexpanded variable: see `missing_credential` |
| `403 membership_ended` | The person the key acts for left the team, or no longer holds the owner or admin role a team key needs | Ask a team admin, or create a personal key |
| `403 project_unavailable` | The key's project was archived, or its person no longer has the owner or developer role in it | Use a key for an active project |
| `403 not_entitled` | Developer access for the key's workspace has ended | In Lumen, **Settings › Developer** › **Request access**; support@intracav.ai if the form won't send |
| `403 scope_missing` | The key lacks a scope: `mcp:connect` for any MCP call, or the tool's own scope | Create a key with the scope |
| `403 capability_not_in_plan` | Your plan does not include that capability | Check `magicaf_capabilities` |
| `422 patient_data_not_allowed` | The key's project is set to No patient data or De-identified data, and the call contained what looks like an SSN, medical record number, email, phone or fax number, or date of birth | Remove it and call again. If your institution has approved this data, a project owner changes the project to Institutional approval on file |
| `429 rate_limited` | The key's per-minute limit | Wait a minute |
| `429 daily_request_limit`, `key_daily_limit`, `daily_token_limit` | A daily allowance is spent | Wait until midnight UTC; see [Limits and errors](/docs/hosted-api/limits-and-errors/) |
| `405 method_not_allowed` | The client sent `GET` to open a stream | Use a client that speaks Streamable HTTP over `POST` |

If the server never answers at all, check the URL ends in `/api/developer/v1/mcp` and that you can reach `https://lumen.intracav.ai` from that machine.
