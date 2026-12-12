---
title: "Hosted API"
linkTitle: "Hosted API"
description: "An optional hosted service: Intracav runs Lumen's models, reference tools and MagicAF research methods behind an HTTPS API and an MCP server, opened with a developer key."
weight: 9
keywords: [MagicAF hosted API, Intracav developer API, developer key, lmk key, MCP server, Claude Code, Codex, Lumen models API, research methods API, MAGICAF_API_KEY]
tags: [hosted-api, developer-keys, mcp, api]
categories: [reference]
difficulty: intermediate
---

Everything else on this site is a framework you run yourself. The **hosted API** is the one exception, and it is optional: Intracav runs Lumen's models, a set of read-only reference tools, and the MagicAF research methods on its own infrastructure, behind an HTTPS API and a remote MCP server. You call them with a developer key; you host nothing. Nothing in the framework depends on it, and a self-hosted or air-gapped MagicAF deployment never calls it.

This section is for developers and researchers whose Lumen account or team has developer access. Intracav grants it per person or per team: without it, Lumen's **Settings › Developer** page shows **Request access**, which sends a short form to Intracav under your account's email, and Intracav replies by email. You will leave knowing the base URL, how to authenticate, which endpoints exist, what happens to the text you send, and what is not hosted.

{{< card-grid >}}
{{< card title="Connect Claude Code and Codex" href="/docs/hosted-api/connect-claude-code-codex/" tint="accent" label="Setup" >}}
The exact commands and config, how the key gets from your environment to the server, and a troubleshooting table keyed by error code.
{{< /card >}}
{{< card title="Sign in from a terminal" href="/docs/hosted-api/cli-sign-in/" tint="blue" label="Device flow" >}}
`magicaf login`, and the raw device-authorization endpoints for your own tools.
{{< /card >}}
{{< card title="Limits and errors" href="/docs/hosted-api/limits-and-errors/" tint="green" label="Reference" >}}
Per-minute and daily limits, `Retry-After`, the error envelope, and every 401 and 403 code.
{{< /card >}}
{{< /card-grid >}}

## Keys

Developer keys start with `lmk_`. Create them in Lumen under **Settings › Developer**: choose the workspace (Personal or a team), the kind (personal, project, or team), the scopes and the expiry. A key is shown once. The step-by-step guide, including rotating, revoking and approving a terminal sign-in, is [Developer keys](https://docs.intracav.ai/developers/developer-keys/) on the Lumen docs.

Put the key in your environment, not in code:

```sh
export MAGICAF_API_KEY='lmk_…'
```

| Variable | Read by | Meaning |
|---|---|---|
| `MAGICAF_API_KEY` | Claude Code and Codex (as configured on the [setup page](/docs/hosted-api/connect-claude-code-codex/)), the `magicaf` CLI, the `magicaf-client` crate | The developer key |
| `MAGICAF_SERVER` | The `magicaf` CLI and the `magicaf-client` crate | The Lumen server; defaults to `https://lumen.intracav.ai` |

{{< callout type="warning" title="Not the website assistant keys" >}}
The `sk_` and `pk_` keys that Lumen's website assistants use belong to a different API, documented at [docs.intracav.ai/developers/api](https://docs.intracav.ai/developers/api/). They do not work here, and `lmk_` keys do not work there.
{{< /callout >}}

## Base URL and authentication

```text
https://lumen.intracav.ai/api/developer/v1
```

Send the key in one header, and only this header:

```text
Authorization: Bearer lmk_…
```

There is no `x-api-key` header and no query-string key. The server accepts a developer key (`lmk_…`) or a one-hour session token made from one (`lmdt_…`, see `POST /token` below). A Lumen sign-in token is refused with `wrong_credential_type`, and developer keys are refused by Lumen's own app routes: a key can never read a person's chats, change a team, or create another key.

Every request re-checks the key, the person's team membership and project role, and the workspace's developer access, so a revocation takes effect on the next request.

```sh
curl -s https://lumen.intracav.ai/api/developer/v1/me \
  -H "Authorization: Bearer $MAGICAF_API_KEY"
```

## Endpoints

Paths are relative to the base URL. Each needs the scope shown; a key without it gets `403 scope_missing`.

| Method and path | Scope | What it does |
|---|---|---|
| `GET /me` | `developer:read` | The person, key, team, project and plan behind this key |
| `GET /capabilities` | `developer:read` | Every capability: hosted or local, available or planned, in your plan, usable with this key |
| `GET /docs`, `GET /docs/{topic}` | `developer:read` | The developer guides, as Markdown |
| `GET /ui/components` | `developer:read` | The [Lumen UI](/docs/lumen-ui/) component registry with props schemas |
| `GET /usage` | `developer:read` | Today's usage, your limits, and the last 30 days |
| `POST /token` | `developer:read` | Exchange a key for a one-hour session token (`lmdt_…`), optionally with fewer scopes: `{"scopes": [...]}` |
| `DELETE /key` | none | Revoke the credential making the request (a key also revokes its session tokens) |
| `GET /models` | `models:read` | The model classes you can call, and the provider each runs on |
| `POST /models/invoke` | `models:invoke` | Call a model |
| `GET /tools` | `tools:discover` | The reference tools, with input schemas |
| `POST /tools/{name}/call` | `tools:execute` | Call one tool: `{"arguments": {...}}` |
| `GET /research/methods[?category=]` | `research:execute` | The validated statistical methods |
| `GET /research/methods/{id}` | `research:execute` | One method: parameters, assumptions, outputs |
| `POST /research/methods/{id}/render` | `research:execute` | R code for a method from `{"params": {...}, "schemas": [...]}` (column names and types only) |
| `POST /research/review` | `research:execute` | Rule-based review of an analysis plan |
| `POST /research/interpret/check` | `research:execute` | Check written conclusions against the results they claim |
| `POST /mcp` | `mcp:connect` | The remote MCP server ([setup](/docs/hosted-api/connect-claude-code-codex/)) |
| `POST /device/code`, `POST /device/token` | none (no key) | Terminal sign-in ([device flow](/docs/hosted-api/cli-sign-in/#the-raw-device-flow)) |

### Models

Models are named by class, not vendor: `lumen-light`, `lumen-standard`, `lumen-advanced`. Your plan decides which you can call (the Evaluation plan has `lumen-light` only; others get `403 model_not_in_plan`). `GET /models` and every answer name the provider behind the class, so you can see where your text goes.

```sh
curl -s https://lumen.intracav.ai/api/developer/v1/models/invoke \
  -H "Authorization: Bearer $MAGICAF_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "lumen-light", "prompt": "Name three assumptions of a two-sample t-test."}'
```

Send `prompt` or `messages` (`[{"role": "user", "content": "..."}]`, roles `system`, `user`, `assistant`), not both, plus optional `system`, `max_tokens` (1 to 8,192, default 1,024) and `temperature` (0 to 2, default 0.2). One call takes at most 100 messages and 200,000 characters. The response:

```json
{
  "id": "…", "model": "lumen-light", "provider": "…", "provider_model": "…",
  "output_text": "…", "finish_reason": "stop",
  "usage": { "input_tokens": 18, "output_tokens": 96 },
  "deidentified_entities": 0
}
```

With `"stream": true` the answer arrives as server-sent events: `delta` frames `{"text": "..."}`, then one `done` frame with the whole response above (plus an `error` field, `null` when the stream finished normally).

### Tools

The tools are an allowlist of read-only reference lookups that take no caller identity and write nothing: literature (PubMed), openFDA drug, adverse-event, device-event and recall searches, ICD-10, RxNorm, NPI, ClinicalTrials.gov, HCPCS, CMS coverage, NCCI, the Medicare fee schedule, drug interactions, lab reference ranges, a medical calculator, a renal dose check, an IV drip calculator, and the current time. `GET /tools` lists the exact names and input schemas. Arguments are limited to 32 KB, keys starting with `__` are reserved, and a call that runs past 60 seconds returns `504 tool_timeout`.

### Research methods

The research methods are MagicAF's validated statistical methods, served so you can plan and check an analysis without running anything on Intracav's side. Your data never leaves your machine: you send method parameters and dataset schemas (column names and types only), and you get back R code to run in your own R session.

- `GET /research/methods` lists the methods, optionally for one `category`; `GET /research/methods/{id}` gives one method's parameters, assumptions and outputs.
- `POST /research/methods/{id}/render` returns the method's R code for your `params` and `schemas`.
- `POST /research/review` runs a rule-based review of an analysis plan; `POST /research/interpret/check` checks written conclusions against the results they claim. The text you send for these two is checked against your project's [data policy](#project-data-policy).

Over MCP the same methods are the `research_list_methods`, `research_get_method`, `research_render`, `research_review` and `research_check_interpretation` tools. Every research call needs the `research:execute` scope. The library itself, to run in your own deployment, is [`magicaf-research`](/docs/crates/magicaf-research/).

## De-identification

{{< callout type="danger" title="Send no patient data" >}}
De-identification is a pattern-based safeguard on model calls only, not a guarantee. Tool and research calls are sent as written. Do not send patient-identifiable information through any endpoint.
{{< /callout >}}

- **Model calls** (`POST /models/invoke`, and `lumen_invoke_model` over MCP) are de-identified by pattern before the text reaches the model provider, whatever else the server is configured to do. Identifiers found are replaced with placeholders, and the placeholders in the answer are restored before it is returned. `deidentified_entities` counts what was replaced.
- **Streaming:** `delta` frames carry the model's text before identifiers are restored, so they may contain placeholders. Only `done.output_text` is restored; treat it as the answer.
- **Tool and research calls** are not de-identified. Research rendering takes dataset schemas (column names and types), never values; run the R code it returns in your own session.

### Project data policy

A key that belongs to a [project](https://docs.intracav.ai/developers/developer-keys/#how-to-use-projects) carries that project's data policy, and the server enforces it before the request runs:

| Data policy | Requests carrying a direct identifier |
|---|---|
| No patient data | Refused: `422 patient_data_not_allowed` |
| De-identified data | Refused: `422 patient_data_not_allowed` |
| Institutional approval on file | Allowed; model input is still de-identified before the provider |

- **Direct identifiers checked:** Social Security number, medical record number, email address, phone number, fax number, date of birth. Names, plain dates, ages, ZIP codes and URLs do not trigger a refusal.
- **Calls checked:** model calls (REST, streaming, and `lumen_invoke_model` over MCP), tool calls, `POST /research/review` and `POST /research/interpret/check`.
- **The refusal** names the kinds of identifier found, never the values. Over MCP it arrives as a tool result with `isError: true` ending in `(patient_data_not_allowed)`.
- **Keys outside a project** (personal and team keys) are not checked this way.
- Detection is pattern-based, so it can miss an identifier. A project owner, or a team owner or admin, changes the policy in Lumen under **Settings › Developer** with **Change data policy** on the project's row.

## Limits

Each key has a per-minute limit, and each workspace has a daily request and model-token allowance shared by all its keys, reset at midnight UTC. Refusals are `429` with a `Retry-After` header. The numbers, codes and the full error table are on [Limits and errors](/docs/hosted-api/limits-and-errors/).

## What is not hosted

- **MagicAF Reflex** and **routing** run locally with the MagicAF SDK. `GET /capabilities` lists them as local-only; there is no hosted endpoint and no `reflex:execute` scope you can grant. See [MagicAF Reflex](/docs/reflex/) and [`magicaf-routing`](/docs/crates/magicaf-routing/).
- **Agents, knowledge (RAG), documents, workflows and artifacts** are listed by `GET /capabilities` as planned. Their scopes exist but cannot be granted yet. Until they are hosted:
  - **Agents:** build them in your own deployment with [`magicaf-agent`](/docs/crates/magicaf-agent/).
  - **Knowledge and RAG:** run retrieval yourself with [`magicaf-knowledge`](/docs/crates/magicaf-knowledge/).
  - **Documents:** parse and ingest with [`magicaf-document`](/docs/crates/magicaf-document/).
  - **Workflows:** Lumen's own workflows run inside the Lumen app; see [Workflows](https://docs.intracav.ai/workflows/) in the Lumen docs.
  - **Artifacts:** generated documents, decks and sheets are made in Lumen chat, not through the API.
- **The framework itself.** The hosted API does not replace a MagicAF deployment: it is a convenience for calling what Intracav already runs. To run retrieval, agents or models inside your own network, start with the [Quickstart](/docs/getting-started/quickstart/).
