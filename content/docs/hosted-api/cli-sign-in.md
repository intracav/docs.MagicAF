---
title: "Sign In from a Terminal"
linkTitle: "Terminal sign-in"
description: "Get a developer key without copying one: magicaf login and the device-authorization flow behind it, with the raw endpoints for building your own tool."
weight: 2
keywords: [magicaf login, device authorization, RFC 8628, device code, user code, developer activate, magicaf whoami, magicaf doctor, magicaf mcp setup, device token]
tags: [hosted-api, cli, device-flow, authentication]
categories: [guide]
difficulty: intermediate
prerequisites:
  - /docs/hosted-api/
---

A terminal sign-in gets a developer key to a tool without anyone copying a secret. The tool shows a short code, you approve that code in Lumen, and the tool receives a new key directly. It is the device-authorization grant of [RFC 8628](https://www.rfc-editor.org/rfc/rfc8628), and any tool can use it: the MagicAF CLI does, and the [raw flow](#the-raw-device-flow) below is for your own.

{{< callout type="info" title="The CLI is not published" >}}
The `magicaf` command-line tool is not distributed publicly. People with access to the private MagicAF repository build it from source ([request access](/docs/getting-started/installation/#access)). Everyone else uses the hosted API and the MCP server directly, with a key created in Lumen under **Settings › Developer**: see [Connect Claude Code and Codex](/docs/hosted-api/connect-claude-code-codex/).
{{< /callout >}}

## The MagicAF CLI

From a MagicAF checkout, build and install the `magicaf` binary:

```sh
cargo install --path magicaf-cli
```

### Sign in

```sh
magicaf login
```

The CLI asks the server for a code, prints the address and the code, and opens your browser at:

```text
https://lumen.intracav.ai/#/developer/activate?code=XXXX-XXXX
```

In Lumen, check the code matches the terminal, choose Personal or a team (and optionally a project), and click **Approve**. The full approval steps are in [Developer keys](https://docs.intracav.ai/developers/developer-keys/#how-to-approve-a-terminal-sign-in). Meanwhile the CLI polls every 5 seconds. Once you approve, it receives a new key and stores it.

| Option | Effect |
|---|---|
| `--no-browser` | Print the address and code without opening a browser (for SSH sessions and remote machines) |
| `--name <name>` | The key's name in Lumen (default `MagicAF CLI on <host>`) |
| `--scope <scope>` | Ask for fewer scopes; repeat for each, e.g. `--scope developer:read --scope mcp:connect`. Without it, the CLI asks for every scope that can be granted |

Facts about the sign-in:

- A code lasts **10 minutes** and can be approved once. If it expires, the CLI says so: run `magicaf login` again.
- The key it receives is a personal key (or a project key, if a project was chosen at approval) that **expires in 180 days**. It counts toward the workspace's active-key limit; if the workspace is at its limit, the sign-in is refused with the reason.
- Approval can only narrow what the tool asked for, never widen it.

### Where the key is kept

The CLI writes the key to `credentials.json` (mode `0600` on Unix) in the first of these directories that applies:

1. `$XDG_CONFIG_HOME/magicaf/`, when `XDG_CONFIG_HOME` is set and not empty;
2. `%APPDATA%\magicaf\`, when `APPDATA` is set (Windows);
3. `~/.config/magicaf/`.

When it calls the API, the CLI uses `MAGICAF_API_KEY` if that is set and not empty, and the stored key otherwise. The server is `--server` or `MAGICAF_SERVER` if given, else the one you signed in to, else `https://lumen.intracav.ai`.

Claude Code and Codex do not read the credentials file; they read `MAGICAF_API_KEY`. To put the stored key in your shell:

```sh
eval "$(magicaf env)"
```

### Other commands

| Command | What it does |
|---|---|
| `magicaf whoami` | The person, team, project (with its data policy) and plan behind the key |
| `magicaf logout` | Revoke the stored key at the server and delete the credentials file |
| `magicaf doctor` | Check the server, the credential, the API, the `mcp:connect` scope and an MCP handshake, end to end |
| `magicaf mcp setup claude` | Print the Claude Code setup; with `--write`, add the server to `.mcp.json` in the current directory |
| `magicaf mcp setup codex` | Print the Codex table; with `--write`, add it to `.codex/config.toml` in the current directory |
| `magicaf capabilities`, `usage`, `docs [topic]` | What the key can do, today's usage and allowances, and the developer guides |
| `magicaf ask "<prompt>" [--model lumen-light]` | Ask a Lumen model and stream the answer |
| `magicaf keys` | Open the Developer page in Lumen |

Every command takes `--json` for raw output. The files `mcp setup --write` creates name `MAGICAF_API_KEY`; the secret is never written into them. For Claude Code at user scope, use the single-quoted `claude mcp add` command on [Connect Claude Code and Codex](/docs/hosted-api/connect-claude-code-codex/#claude-code).

## The raw device flow

For your own tool, two unauthenticated endpoints under `https://lumen.intracav.ai/api/developer/v1` carry the whole flow.

### 1. Start

```sh
curl -s -X POST https://lumen.intracav.ai/api/developer/v1/device/code \
  -H "Content-Type: application/json" \
  -d '{"client_name": "Northwind analysis bot", "scopes": ["developer:read", "research:execute", "mcp:connect"]}'
```

The body is optional. `client_name` becomes the key's name (up to 80 characters; default `MagicAF CLI`). `scopes` is a list; a space-separated `scope` string is accepted instead. Without either, the tool asks for every scope that can be granted. A request with no body is a default start. The answer:

```json
{
  "device_code": "lmdc_…",
  "user_code": "ABCD-EFGH",
  "verification_uri": "https://lumen.intracav.ai/#/developer/activate",
  "verification_uri_complete": "https://lumen.intracav.ai/#/developer/activate?code=ABCD-EFGH",
  "expires_in": 600,
  "interval": 5
}
```

Show the person `user_code` and open `verification_uri_complete`. User codes avoid look-alike characters (no `0`, `O`, `1`, `I` or `L`). Keep `device_code` private: it is what claims the key.

### 2. Poll

Every `interval` seconds, until you get a key or a final error:

```sh
curl -s -X POST https://lumen.intracav.ai/api/developer/v1/device/token \
  -H "Content-Type: application/json" \
  -d '{"device_code": "lmdc_…"}'
```

While no key is issued, the answer is `400` with one of:

| `error` | Meaning | Do |
|---|---|---|
| `authorization_pending` | Not approved yet | Keep polling |
| `slow_down` | Polling too fast | Add 5 seconds to your interval |
| `access_denied` | Denied in Lumen, or approved but no key could be issued; then `error_description` says why (for example, the workspace is at its key limit) | Stop; show `error_description` if present |
| `expired_token` | The 10 minutes passed, or the code was already used | Stop; start again |
| `invalid_grant` | Not a device code this server issued | Stop |

```json
{ "error": "access_denied", "error_description": "This workspace already has 3 active keys, its limit. Revoke one first." }
```

On approval, the answer is `200`, once (the `key` object is trimmed here):

```json
{
  "access_token": "lmk_…",
  "token_type": "Bearer",
  "key": { "id": "…", "kind": "personal", "name": "Northwind analysis bot", "scopes": ["developer:read", "research:execute", "mcp:connect"], "expires_at": "…" },
  "endpoints": {
    "api_base": "https://lumen.intracav.ai/api/developer/v1",
    "mcp_url": "https://lumen.intracav.ai/api/developer/v1/mcp",
    "docs": "https://lumen.intracav.ai/api/developer/v1/docs"
  }
}
```

`access_token` is a normal developer key: store it as you would any secret, and send it as `Authorization: Bearer …`. Lumen keeps only a fingerprint, so this is the only time it is shown. To sign out, call `DELETE /key` with it.

Both endpoints are rate-limited per network address; a refused start is `429 rate_limited` with `Retry-After: 60`, and a refused poll is `slow_down`.
