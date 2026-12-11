---
title: "clickhousectl 1.0: rethinking how agents get cloud access"
date: "2026-12-11T13:30:27.320Z"
author: "Al Brown"
category: "Product"
excerpt: "clickhousectl 1.0 introduces permission negotiation for ClickHouse Cloud: coding agents discover the narrowest roles they need, request approval in your browser, and receive short-lived, scoped API keys automatically."
---

# clickhousectl 1.0: rethinking how agents get cloud access

`clickhousectl` 1.0 introduces permission negotiation for ClickHouse Cloud. When an agent needs to make a mutation to your Cloud environment, it can work out which permissions it needs, and send a request to be granted access. The user can approve, adjust, or decline it. Once approved, the agent receives a short-lived, scoped key automatically and goes off to finish the job.

This keeps the human in the loop, removes friction from manually creating API keys, and minimises the potential for an agent to overstep. Agents can start using it with `clickhousectl cloud access request`.

## The problem with agent auth

`clickhousectl` uses a two-part auth model for ClickHouse Cloud. When you first install the CLI and run `clickhousectl cloud auth login`, you get a read-only OAuth identity. You can see all of your organizations, inspect resources, and run read queries, but you can't modify anything. Write operations require an API key, which is tied to a single organization and can be scoped to specific permissions.

The majority of `clickhousectl` usage is now driven by coding agents, which makes getting permissions right much more important than it used to be.

![Share of clickhousectl invocations by detected coding agent over the last 30 days](https://clickhouse.com/uploads/clickhousectl_1_0_agents_invocations_e5b5706f56.png)

The problem is, most people (myself included!) just end up giving their agent a no-expiry Admin key.

It's not that people don't care about safety, nor is it that they explicitly trust their agents not to make mistakes. But we want to move fast, creating API keys is boring, and we don't want to read the docs to understand what APIs we need to use, what permissions they need, and then hunt for them in a multi-select.

To be lazy is to be human. 

But agents do make mistakes, and we don't want our customers to accidentally delete prod. We also can't ignore the seemingly-endless news about supply chain attacks compromising developer laptops and exfiltrating  keys. You don't want a long-lived Admin key being stolen.

So how can we make it safer to be lazy?

Permission negotiation is our attempt to get the best of both worlds. 

- You shouldn't have to hand an agent Admin access where it can do anything.
- You shouldn't have to babysit a session, approving every single command it runs.

An agent should get a key that allows it to do what is needs to do, for the duration (roughly) it needs to do it.

## How agent permission negotiation works

Permission negotiation adds two commands to `clickhousectl`:

- `clickhousectl cloud access roles` lists the roles *you* are permitted to assign in your organization, along with what each role can read and write.
- `clickhousectl cloud access request --perms role:<UUID> --purpose "..."` proposes one or more of those roles, opens an approval page in your browser, and blocks until you answer.

Every write command in `clickhousectl` also declares the API key permission it requires in its `--help` output (for example, `control-plane:service:manage-backups` on `cloud service backup-config update`). Together, those two pieces let an agent match the writes in its task against the roles you're allowed to grant and ask for the narrowest fit.

In practice, a typical agent run looks like this. Suppose you ask your agent to create a read-only API key for a monitoring dashboard.

First, the agent checks `clickhousectl cloud key create --help` to see that the command requires `control-plane:organization:create-api-keys`, then runs `cloud access roles` to inspect the roles you're allowed to grant. Each role comes back as a compact single line of JSON, grouped by resource and sorted with the fewest write permissions first:

```json
{"id":"21111111-1111-1111-9999-000000000012","name":"Basic Service API Reader","write":{},"read":{"organization":["view","view-udfs"],"postgres-service":["view"],"service":["view","view-schema-advisor","view-monitoring"]},"on":["*"]}
{"id":"21111111-1111-1111-9999-000000000003","name":"Billing","write":{"organization":["manage-billing"],"support":["manage"]},"read":{"organization":["view","view-udfs","view-billing"]},"on":["*"]}
{"id":"21111111-1111-1111-9999-000000000009","name":"Organization API Reader","write":{"organization":["create-api-keys"],"support":["manage"]},"read":{"organization":["view","view-udfs","view-api-keys"]},"on":["*"]}
```

Instead of reaching for `Admin`, the agent picks `Organization API Reader` (the narrowest role that includes `organization:create-api-keys`, with no permission to modify or delete services) and files a single request explaining why:

```text
$ clickhousectl cloud access request \
    --perms role:21111111-1111-1111-9999-000000000009 \
    --purpose "Create a read-only API key for the analytics monitoring dashboard"
Approve this access request in your browser:
  https://console.clickhouse.cloud/access-requests/40ccd215-8d96-43a5-9fe0-72527a39d5d1
Waiting for approval (up to 120 seconds; server expiry may be sooner)...
```

Your browser opens to the ClickHouse Cloud approval screen showing the proposed role and purpose. You can view what the agent has requested, adjust it if you think its asking for the wrong thing, or decline the request altogether. Once you approve, the CLI receives the issued key,automatically, and returns a structured summary to the agent:

```json
{
  "status": "approved",
  "credentialsPath": "/home/dev/work/.clickhouse/credentials.json",
  "grantedRoles": [{ "id": "21111111-1111-1111-9999-000000000009", "name": "Organization API Reader" }],
  "keyExpiresAtUtc": "2026-11-19T16:49:41Z",
  "activeIn": "/home/dev/work"
}
```

The agent can now go and do what it needs to do, it never gets permission to modify or delete a service, and when the key expires, the project drops back to read-only access automatically. 

If your organization defines custom RBAC roles, those show up in `cloud access roles` too. Meaning organisation admins can start to create roles that match how they work with agents.

## Under the hood

Rather than inventing a custom approval protocol or polling an API endpoint while a human clicks a button, we modeled `cloud access request` directly on standard OAuth 2.0 authorization code flow with PKCE ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)) over a loopback redirect ([RFC 8252](https://datatracker.ietf.org/doc/html/rfc8252)). It's the same battle-tested handshake CLIs already use for login, repurposed to issue a scoped API key. The browser never sees the API key secret, it only carries a one-time authorization code, and exchanging that code requires a verifier that stays inside the CLI process.

![OAuth 2.0 + PKCE permission negotiation sequence diagram for clickhousectl cloud access request](https://clickhouse.com/uploads/clickhousectl_1_0_permission_negotiation_flow_7a0815381f.png)

We chose this flow because its already had a lot of thought put into attack prevention. An intercepted browser code is useless without the in-memory PKCE verifier; the handshake HTTP client disables redirects so neither the code nor the verifier can be forwarded to another origin; every HTTP call has a 30-second timeout with no retries on filing or exchange; and failed, denied, or timed-out requests never modify existing credentials.

We also made a few choices that help for our specific context:

- **Negotiation always runs as the user.** Normally, `clickhousectl` resolves credentials in order of flags, saved project key, environment variables, and finally OAuth. Both `cloud access` commands bypass that precedence and always authenticate with a refreshed OAuth token, resolving the organization from your user memberships. That means an agent stuck behind an expired or overly narrow project key can always request a replacement without deadlocking itself.
- **Role discovery is scoped to your authority.** `cloud access roles` calls a dedicated assignable-roles endpoint rather than listing the organization's full admin role catalogue. You only ever see roles you're actually allowed to delegate.
- **Grant metadata lives next to the key.** Alongside the key itself, the CLI stores an `access_grant` object recording the granted roles, permissions, and expiry timestamp. That lets `cloud auth status` report the active role and expiration without an extra API round-trip, lets the CLI reject expired keys locally before making a doomed request, and gives error messages the context they need to explain why a call failed.
- **Commands declare their permissions in code.** Each API in our OpenAPI spec includes what permission is required to use it. Every Cloud command uses that as the single source of truth for the permission lines in `--help`, and for rewriting access denied errors at runtime.

## Engineering the agent experience

Getting the handshake working was only part of the problem. A working protocol doesn't help if coding agents never discover it, ask for overly broad roles, or get confused when they walk into a repo with stale credentials.

To actually measure and tune the agent experience, we built an eval harness that drops real coding agents into clean, isolated containers with a small web app, a preconfigured OAuth login, and a realistic task prompt that only mentions "`clickhousectl` is installed and I'm already logged in," with no mention of keys, roles, or `cloud access`. 

We ran tests at volume (nearly a thousand total runs), which would have been painful with a human-in-the-loop approval for each one. So, the auth flow was proxied to a local container that automatically approved auth requests (after an appropriately human "move mouse, click button" delay.)

We measured various metrics by capturing the agent's traces, storing them in ClickHouse, and doing simple analysis. How many tool calls? How long did it take? How many tokens did it use? How many times did it use `--help`? How many errors? And so on.

We also had an LLM judge read through the complete transcripts to try and understand the flow between commands and assess *why* things happened. Together, the data and reasoning tell us where to start working.

### From 0/80 to 80/80 on discovery

We first needed a baseline, so we ran through our test scenario on the PR as-is (as-was?). There was minimal work to introduce the new command, other than it now being available in the help tree.

Across 80 runs, **0 agents requested access on their own**.

Reading the transcripts surfaced two primary reasons why:

1. Most agents saw they needed an API key by reading --help, realised they didn't have one, and stopped to ask for help. They never found the new command.
2. Some agents did actually find the new command, but they were too chicken to use it. "I didn't want to request access on your behalf. Let me know if you'd like me to continue."*

So, we needed to make the new command more visible earlier in the agents decision making, and we needed to encourage the agent that it was the safe and proper way to act.

To do that, we first went big - adding a pointer to the new command in every parent help above the `cloud access` command, and clearly explaining that using the command is actually how you request approval from the user, not bypass them.

With those changes, **80 out of** **80 agents requested access on their own**.

Inspecting those transcripts showed that in 62 of 80 runs, agents had only read root `--help` and `cloud auth status` before calling `cloud access`, so we trimmed roughly 70% of the added copy and shipped a much lighter version:

- One short `CONTEXT FOR AGENTS` note in root `--help` pointing to `cloud access request`.
- A `write_access` field in `cloud auth status` naming `cloud access roles` and `cloud access request`.
- A direct opening line in `cloud access request --help`: *"User approves or declines in their browser: no go-ahead needed first."*

The minimal version maintained **80/80**, with every run requesting access in its first turn.

### Better role selection and lower token cost

Once agents consistently reached `cloud access`, we next evaluated *how* they used it. Initially, `cloud access roles` printed full RBAC policies, about 10 KB of JSON that stayed in the agent's context window for every subsequent turn. Agents *usually* picked a working role, but they'd often pick the most permissive role (like Admin). On turns where they didn't pick the right role, the mistake was usually understandable - like picking a role that gives you admin within a service, instead of a role that allows you to create a service.

Also, Claude did not like to explain itself using `--purpose` when it was optional to do so, so that became mandatory.

We redesigned the role menu and command help around three changes:

- **A compact default menu.** One line of JSON per role with writes and reads grouped by resource (~4 KB instead of ~10 KB), with full policies still available behind `--policies`.
- **Procedural help text.** `cloud access --help` lays out a short three-step loop: list the writes your task needs, check each command's `API key permission:`, file a single request covering them with the fewest extra permissions, and prefer requesting 2 smaller roles, over 1 too-large role.
- **Required** `--purpose`**.** Enforced by the CLI so approvers always see why a key is being requested.

After this, first-try selection of sufficient roles hit **80/80** runs, agents always used `--purpose`, and shrinking the role menu cut input tokens by roughly **17%** on longer multi-step tasks.

### Surviving messy real-world project states

Finally, we tested what happens in messy repositories rather than clean test directories, which surfaced three failure modes right away:

- **Wandering out of the project directory.** Because `.clickhouse/credentials.json` is project-scoped, agents that received a key in `~/work` and then ran `cd /tmp && clickhousectl ...` silently fell back to read-only OAuth and got confused by SQL error 164 (8 of 80 runs on a larger task). Updating the read-only error to name the exact directory searched (`Ran on the read-only OAuth login: no API key in /tmp/ch or above.`) let agents self-correct in a single step.
- **Opaque permission refusals.** A bare `FORBIDDEN` from the Cloud API tells an agent nothing about which role to ask for next. Because we store the grant alongside the key and declare required permissions on every command, `clickhousectl` now rewrites those refusals into specific guidance (`cloud service update needs control-plane:service:manage; this role lacks it.`), letting an agent recover with a follow-up request in seconds.
- **Pre-existing and expired keys.** When we seeded `.clickhouse/credentials.json` with an expired key or a long-lived read-only key, agents stumbled on two pieces of misleading status output. First, `cloud auth status` labeled keys without a saved grant as `read/write`, causing 15 of 40 runs on a plain read-only key to attempt a write and get refused before asking for access. Second, it printed an expired key as `Active: yes` and a valid OAuth login as `Configured (inactive)`, which convinced 3 of 40 runs that their login was stale and sent them into a dead-end `cloud auth login` loop.

We updated `cloud auth status` to separate credential health from active precedence, look up roles for keys without a saved grant (or report `role unknown` instead of guessing), and finish with a plain summary of what will happen when the next command runs:

```json
{ "type": "API key", "status": "Expired 2026-11-18T20:17Z", "scope": "Service API Reader", "active": "yes" },
{ "type": "OAuth",   "status": "Valid",                     "scope": "read-only",          "active": "-" }

"summary": "Commands here use the saved API key, which has expired, so they fail.
            The OAuth login is valid: `cloud access request` works and replaces the key."
```

We also made the CLI block known-expired keys locally before making an API call, printing the expiry timestamp, confirming that OAuth is valid, and giving the exact command to request a replacement or clear the stale key.

## Results after running evals

There's still more work to be done, and we have some ideas to try out soon, but the result of this initial round of evals and improvements are quite satisfying.

| Eval metric                                                         | Before | After |
| ------------------------------------------------------------------- | ------ | ----- |
| Unprompted access request                                           | 0/80   | 80/80 |
| Right role on first request                                         | 76/80  | 80/80 |
| Plain read-only key: wasted write attempts before requesting access | 15/40  | 0/40  |
| Expired project key: completed task                                 | 37/40  | 40/40 |
| Expired project key: mistakenly tried to re-run `cloud auth login`  | 3/40   | 0/40  |

Going through these rounds of evals didn't just make agents more reliable at completing tasks and picking the right roles. Tightening the role output, help text, and error recovery also made every run noticeably faster and cheaper:

| Efficiency metric (avg per run) | Change   |
| ------------------------------- | -------- |
| Input tokens                    | **−20%** |
| Wall-clock time                 | **−14%** |
| Tool calls                      | **−12%** |
| Cost                            | **−22%** |

It's clear that its not enough to just ship a new command and assume agents will start using it. Luckily, when you're building for an agent, you can instantly fill a room with enthusiastic test users and have them run again, and again, and again, and again...

## Try it

Update to `clickhousectl` 1.0, sign in with your OAuth account, and give your coding agent a task that needs write access:

```bash
clickhousectl cloud auth login
```

With any luck, your agent reaches for `clickhousectl cloud access roles` and you never have to provision API keys manually again!

## What else is in 1.0

Permission negotiation is the headline change, but 1.0 (along with the intervening 0.6.1 release) also locks down the Cloud command interface, adds first-class waiting for async operations, and rounds out coverage across ClickHouse Cloud, Postgres, ClickPipes, ClickStack, and BYOC.

### Flag-based Cloud selectors and `cloud use` pinning

Almost every `cloud` command now selects resources with explicit flags rather than positional IDs — `--org <ID_OR_NAME>` replaces `--org-id` and `--org-name`, parent services take `--clickhouse` or `--postgres`, child resources take `--<resource>`, and `--name` is reserved strictly for naming newly created resources. To save typing, `cloud use` now pins an organization, ClickHouse service, and Postgres service per project (`clickhousectl cloud use --org ... --clickhouse ...`). Destructive and disruptive commands like `delete`, `stop`, `reset-password`, `restart`, `switchover`, and `promote` intentionally ignore service pins so you always name the target explicitly. This is a breaking change for existing scripts, and the deprecated `--custom-region` flag has also been removed.

### Explicit or pinned organizations

Cloud commands — including `cloud access` — no longer guess your organization when your credentials only have access to one. Every org-scoped command resolves from `--org <ID_OR_NAME>`, falls back to the project's `cloud use` pin, and otherwise exits with code `2` before making a request. Run `clickhousectl cloud org list` and pin your organization once per project with `clickhousectl cloud use --org <ID_OR_NAME>`.

### Built-in `--wait` for async Cloud operations

In 0.6.0, async writes started returning a `next` polling hint in `--json` output. In 1.0, those same poll specs power opt-in `--wait` and `--wait-timeout` (default 600s) directly in the CLI across ClickHouse lifecycle commands, Postgres creates, resizes, promotes, and deletes, ClickPipes creates, starts, stops, resyncs, and scaling, and UDF builds and attachments (alongside a new `udf get --version <N>` command). Progress streams to stderr — as human lines or NDJSON in `--json` mode — and waits ride out HTTP 429 rate limits (honoring `Retry-After`) and up to five consecutive transient probe failures instead of aborting mid-flight. One breaking change here: `udf deploy --timeout` is now `--wait-timeout`, with a single shared 600s deadline across build, wake, and deployment.

### ClickStack apps and alert silencing

A new `cloud clickstack app` command group (Beta) adds `list`, `get`, `create`, `update`, `delete`, and `validate` for managing TSX React ClickStack apps via `--file`. Alerts also gain `cloud clickstack alert silence` and `alert unsilence` (Beta) to mute notifications until an RFC 3339 timestamp (`--until`) or for a duration (`--for 30m|2h|1d`), alongside support for the newer dashboard filter types.

### Postgres blocking queries

`clickhousectl cloud postgres blocking-queries list` (Beta) surfaces lock contention on ClickHouse Managed Postgres services, pairing each waiting query with its direct blocker along with lock type and mode, session counts, longest wait, and blocker state. It supports the same time-window and pagination flags as `slow-queries list`, plus `--db-name`, `--db-user`, and `--app` filters on waiting sessions.

### Restricted-access BYOC and enrollment tokens

BYOC infrastructure commands now support the `restricted` access model, where ClickHouse reaches a customer-owned EKS cluster through an installed connector. Pass `--access-model restricted` and `--restricted-facts <file|->` to `cloud org byoc create` or `validate`, mint a one-time connector secret with `cloud org byoc enrollment-token` (Beta), and inspect access models and connector health in `cloud org byoc get`.

### Smaller improvements

- **Reset ClickHouse settings:** `cloud clickhouse settings set` accepts repeatable `--reset <NAME>` flags to restore settings to their platform defaults on their own or in the same patch as `--setting` or `--file`.
- **ClickPipes auth and validation:** `cloud clickpipe create object-storage` adds `--auth PUBLIC` for public S3, GCS, R2, and OVH buckets; `clickpipe create kafka` and `schema-discover kafka` add OAuth client credentials for Confluent schema registries (`--schema-registry-client-id`, `--schema-registry-client-secret`, `--schema-registry-token-url`); and `clickpipe update --file` validates Postgres patch authentication and `tableMappingsToResync` locally before sending.
- **Organization usage and compliance:** Added `cloud org observability-usage` (Beta) for daily ClickStack observability costs, `cloud org inference-usage` (Beta) for AI inference spend by provider and model, and `--is-pci-enabled` on `cloud org update`.
- **Replica-aware routing is GA:** Removed Beta labels from `cloud clickhouse replica-aware-routing`.
- **Post-quantum TLS by default:** Updated `rustls` so `clickhousectl` offers hybrid post-quantum key exchange (`X25519MLKEM768`) first.
- **`clickhouse-cloud-api` 1.0.0:** The Rust client crate graduates to semver 1.0, adds a typed `Error::RateLimited` variant carrying `Retry-After` for HTTP 429s, and refreshes the OpenAPI snapshot (regions, BYOC connection endpoints, MCP/Query/TDE/HIPAA fields, and ClickStack filters and exemplars).

## Thanks

Thanks to everyone who contributed to `clickhousectl` 1.0:

- Alasdair Brown ([@sdairs](https://github.com/sdairs))
- Emanuele De Cupis ([@balanza](https://github.com/balanza))
- Rahul Nair ([@motsc](https://github.com/motsc))
- Shaun Struwig ([@Blargian](https://github.com/Blargian))
