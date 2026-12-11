---
title: "Limits and Errors"
linkTitle: "Limits and errors"
description: "Per-minute and daily limits on the hosted MagicAF API, the Evaluation plan's numbers, Retry-After, the error body, and every authentication and access code."
weight: 3
keywords: [MagicAF API limits, rate limit, Retry-After, daily_request_limit, daily_token_limit, key_daily_limit, rate_limited, error codes, missing_credential, not_entitled]
tags: [hosted-api, limits, errors, reference]
categories: [reference]
difficulty: intermediate
prerequisites:
  - /docs/hosted-api/
---

The hosted API meters every call. A limit is enforced before the work runs, and a refusal tells you which limit and when to come back. This page lists the limits, the Evaluation plan's numbers, and every error code you can act on.

## How the limits work

| Limit | Counted | Applies to | Code when reached | `Retry-After` |
|---|---|---|---|---|
| Requests per minute | Per key (session tokens count toward their key) | Every metered call | `429 rate_limited` | `60` |
| Requests per day | Per workspace: every key in it, together | Every metered call | `429 daily_request_limit` | Seconds until midnight UTC |
| A key's own requests per day | Per key, only if the key has its own daily limit | Every metered call | `429 key_daily_limit` | Seconds until midnight UTC |
| Model tokens per day | Per workspace: input plus output tokens | Model calls only | `429 daily_token_limit` | Seconds until midnight UTC |

- A **workspace** is either a person's Personal workspace or one team. Every key in it draws on the same daily allowance.
- **Days are UTC days.** A daily refusal's `Retry-After` is the number of seconds to the next midnight UTC. Don't retry before then: every attempt is refused the same way.
- **What counts:** calls that ran, whether they succeeded or failed. Refused calls are recorded but do not use up the daily allowance.
- **Spent tokens block model calls only.** Tools, research methods and the read endpoints keep working until the request allowance runs out.
- **A streamed model call cut short** (you disconnect, or the stream times out) is still metered, using an estimate if the provider sent no token counts.
- **Active keys** are limited per workspace too. Creating or signing in to another key past the limit is refused with `409 key_limit_reached`; revoke one first. Session tokens do not count.

## The Evaluation plan

Intracav assigns a plan when it grants developer access (people ask from Lumen under **Settings › Developer** › **Request access**), and can set custom daily and key limits for a workspace. The **Evaluation** plan, for trying the platform, has these defaults:

| Evaluation | |
|---|---|
| Requests per day (workspace) | 500 |
| Model tokens per day (workspace) | 200,000 |
| Active keys (workspace) | 3 |
| Requests per minute (per key) | 30 |
| Models | `lumen-light` |

Your actual limits are in Lumen under **Settings › Developer** (**Daily allowance**), from `GET /usage`, and from the `magicaf_usage` and `magicaf_capabilities` MCP tools.

## Error body

Every error from the REST API, and every authentication failure on the MCP endpoint, has the same shape:

```json
{
  "error": {
    "code": "daily_request_limit",
    "message": "The workspace has used its 500 requests for today (UTC).",
    "request_id": "…"
  }
}
```

Branch on `code`; show `message` to people; quote `request_id` when you contact Intracav. A `401` also carries `WWW-Authenticate: Bearer realm="intracav-developer"`, and a `429` carries `Retry-After`.

Over MCP, once the request is authenticated, a refused or failed tool call is a tool result with `isError: true` and the text `message (code)`, for example `The workspace has used its 500 requests for today (UTC). (daily_request_limit)`, plus `structuredContent.error` with the same `code` and `message`.

## Authentication and access errors

These are checked on every request, before anything runs.

| Status | Code | Meaning |
|---|---|---|
| 401 | `missing_credential` | No `Authorization: Bearer` header, or its value was empty or an unexpanded variable such as `${MAGICAF_API_KEY}` |
| 401 | `invalid_credential` | A developer-shaped value that matches no key, or a malformed one |
| 401 | `credential_revoked` | The key (or the key a session token came from) was revoked or rotated |
| 401 | `credential_expired` | The key or session token is past its expiry |
| 401 | `wrong_credential_type` | Not a developer key or session token, for example a Lumen sign-in token or a website assistant `sk_` key |
| 403 | `membership_ended` | The key's person is no longer in its team, or no longer an owner or admin for a team key |
| 403 | `project_unavailable` | The key's project is archived, or its person no longer has the owner or developer role in it |
| 403 | `not_entitled` | Developer access for the key's workspace has ended |
| 403 | `scope_missing` | The key lacks the scope this endpoint or tool needs |
| 403 | `capability_not_in_plan` | The plan does not include this capability |
| 403 | `model_not_in_plan` | The plan does not include this model class |
| 501 | `capability_not_hosted` | The capability is not hosted (planned, or local-only such as Reflex) |
| 404 | `developer_platform_disabled` | The server you called has the developer platform switched off |

## Data policy refusals

| Status | Code | Meaning |
|---|---|---|
| 422 | `patient_data_not_allowed` | The key's project is set to No patient data or De-identified data, and the request contains what looks like a Social Security number, medical record number, email address, phone or fax number, or date of birth. The message names the kinds found, never the values. Checked on model calls, tool calls, and research review and interpretation. See [Project data policy](/docs/hosted-api/#project-data-policy) |

## Other errors

| Status | Code | Meaning |
|---|---|---|
| 400 | `invalid_body` | The JSON body could not be read |
| 400 | `unknown_model` | `model` is not `lumen-light`, `lumen-standard` or `lumen-advanced` |
| 400 | `prompt_or_messages` | Send `prompt` or `messages`, not both and not neither |
| 400 | `invalid_messages`, `invalid_role`, `invalid_temperature` | A model request outside its bounds |
| 413 | `input_too_long` | More than 200,000 characters across the messages |
| 400 | `invalid_arguments`, `reserved_argument` | Tool arguments are not a JSON object, or use a key starting with `__` |
| 413 | `arguments_too_large` | Tool arguments over 32 KB |
| 404 | `tool_not_offered` | Not one of the developer tools (see `GET /tools`) |
| 403 | `tool_not_permitted` | The tool refused this key's team boundary |
| 422 | `tool_error` | The tool ran and failed; `message` says why |
| 504 | `tool_timeout` | The tool did not finish in 60 seconds |
| 502 | `upstream_error` | The model provider failed |
| 504 | `upstream_timeout` | The model did not answer in time (120 seconds; 180 for a stream) |
| 404 | `method_not_found` | No research method with that id |
| 503 | `research_disabled` | Research methods are switched off on this server |
| 400 | `session_from_session`, `scope_not_held` | `POST /token` was given a session token, or asked for a scope its key lacks |
| 413 | `body_too_large` | An MCP message over 256 KB |
| 403 | `origin_not_allowed` | An MCP request from a browser origin other than Lumen's |
| 500 | `internal` | Something failed on Intracav's side; try again |

For the device sign-in endpoints, which use the OAuth error shape instead, see [Sign in from a terminal](/docs/hosted-api/cli-sign-in/#2-poll).
