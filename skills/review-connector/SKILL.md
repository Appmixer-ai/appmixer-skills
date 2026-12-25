---
name: review-connector
description: Review an Appmixer connector component against standards and best practices. Read-only — produces a list of issues without modifying files. Use when user wants to audit, check, review or validate a connector or a specific component.
license: MIT
metadata:
  author: Appmixer
  version: "1.2.0"
  homepage: https://www.appmixer.com
  repository: https://github.com/Appmixer-ai/appmixer-skills
---

# Review Connector

Audits an Appmixer component against the design standards bundled in this
skill's `references/` directory. **You (the agent) do the review
directly** — read the files and produce a structured issue list. There is no
sub-agent to spawn. **Do NOT modify any files.**

## Design Reference

The rules to check live in the `references/` directory next to this SKILL.md:

| File | Content |
|------|---------|
| `01-connectors.md` | Connector files — service.json, bundle.json, quota.js, icons, `artifacts/api-sources.json` |
| `02-authentication.md` | auth.js patterns, auth fields in the request host, OAuth scopes |
| `04-components.md` | Component structure, general principles |
| `05-component-config.md` | component.json schema, input type mapping, output port schemas, nested titles, examples |
| `06-component-behavior.md` | Behavior file (.js) patterns |
| `07-component-types.md` | Actions, triggers, dynamic components |
| `08-best-practices.md` | Coding standards, naming, error handling |
| `10-trigger-test-method.md` | Trigger `test(context)` rules for Flow Test Mode |
| `14-async-components.md` | Jobs that finish later — self-callback vs. continuation chain |
| `18-ai-agents.md` | AI Agent components — ports, the `tools` port mechanisms, memory, provider mapping |
| `19-security-dependency-fixes.md` | Dependency changes — lockfile in sync for `npm ci`, Node 24, no bundled HTTP client |
| `20-mcp-servers.md` | MCP server connectors — remote first, fixed vendor URL, own auth, request timeout, Tools enforced on callTool, breaking rewrite |

Complete example files (component.json, behaviors, auth.js, lib.js) are in
`references/examples/`. Real-world example connectors (when you want a
reference implementation): https://github.com/appmixer-ai/appmixer-connectors

## Prerequisites

- **Run from the connector workspace** — the current directory (or a parent)
  must contain `src/<vendor>/`; components live at
  `src/<vendor>/<connector>/`. Only when running from elsewhere, point
  `APPMIXER_SKILL_CONNECTORS_DIR` at the workspace root (optional override).

## Input

A full component name, e.g. `appmixer.MSPowerBI.core.CreateDashboard`
(`<vendor>.<connector>.<module>.<Component>` — `appmixer` is only the default
vendor; the first segment names the vendor dir under `src/`), or a whole
connector (`<vendor>.<connector>`, or its directory). For a connector, run the
process below for every component, do steps 3, 7 and 8 once, apply
"Connector-level files", and report in a single table.

## Review process

1. **Read the component.** Its `component.json` and behavior `.js`.
2. **Read established patterns.** List the connector's other components and read
   2–3 siblings to learn the connector's conventions (HTTP client, auth, output).
3. **Read the connector's `auth.js`.**
4. **Load the design rules** from the Design Reference files above.
5. **Detect the component type** — Action (Create/Update/Delete/Send/Post), Get,
   List, Find (outputType selector), or Trigger (On/When). Apply type-specific
   rules. Also detect whether the component is a **dynamic source**: grep the
   connector's `component.json` files for `<ComponentName>?outPort` in
   `source.url` references (ignore self-references that only pass
   `generateOutputPortOptions`).
6. **Ask whether the operation finishes later.** This is a separate question from
   the component type and it is easy to miss, because an async component looks
   like an ordinary action from the outside — it returns quickly, with an id.
   Answer YES if any of these hold, then apply `14-async-components.md`:
   - the behavior sends a job/snapshot/task/render/transcription **id** rather
     than the result the component's label promises;
   - the API accepts a callback, webhook, `notify` or `endpoint` **URL
     parameter**, or the connector exposes one as a component input;
   - the connector ships a companion "get status" / "is it ready" component, or
     its own e2e flow reaches the result through a `Wait`/timer step;
   - the behavior sleeps, polls in a loop, or blocks on a long request.

   The smell is often spread across **several** components rather than visible in
   one file, so check the connector's component list and its test flows, not just
   the file in front of you.
7. **Run the validator on the whole connector**:
   `appmixer connector validate <connector>` from the workspace root. The
   validators ship with the appmixer CLI, so this works in every workspace;
   when the workspace wraps the command to add its own rules (appmixer-connectors:
   `node scripts/validate.js --connector <connector>`), run the wrapper. It
   only reads files, so it fits a read-only review. Read the full output. Failures outside the
   component under review are connector debt: list them in the report's
   **Connector debt** section so the user can decide whether to fix them. Do
   not drop them because they are "not this component". Flag blind spots first:
   `dynamic-outport-item-schema` (no `ITEM_SCHEMA` export) means the output
   schema's titles and examples were never checked, so review that schema by
   hand against `05-component-config.md`.
8. **Place the connector in its family** — only when reviewing a whole
   connector (or a new one), not a single component. Plenty of connectors are
   one of a kind, but some belong to an obvious group doing the same job
   against a different vendor — storage (`google/drive`, `box`, `dropbox`,
   `microsoft/onedrive`, `microsoft/sharepoint`, `aws/s3`, `utils/ftp`), AI
   (everything under `src/appmixer/ai/`, where the family is already the
   directory), and the usual CRM / ticketing / e-commerce / calendar clusters.
   When there is a family, list the components of one or two peers and compare.
   Pick the best-maintained peer (for storage, `google/drive`), not the nearest
   one — comparing against a weak peer only spreads its gaps. This is a
   **soft** check — see "Family consistency" below — and its findings go to the
   report's **Family suggestions** section, not the issues table.
9. **Check against the rules below** and output the issue list. Report real
   issues only — do not flag correct things.

## What to check

### component.json
1. **name** matches `<vendor>.<connector>.<module>.<ComponentName>` (matching the disk path `src/<vendor>/<connector>/<module>/<ComponentName>/`).
2. **label** — human-readable, title-case, no redundant connector prefix.
3. **description** — present, meaningful, not identical to the label.
4. **icon** — present.
5. **auth** — references the connector's auth service.
6. **inPorts** — valid schema; required fields marked `required: true`.
7. **outPorts** — static components have a typed schema with **`type` + `example`
   on every leaf property** (and `title` for the label); List/Find have an
   `outputType` input and a dynamic `source`; correct JSON Schema types; no
   invented fields. Dynamic `source` URLs supply all of the target's required
   inputs (`"dummy"` for ones that don't shape the schema). `ignoreAuth=true`
   belongs only on a source that never touches the account; on a source that
   reads `context.auth` it is an `error` ("`ignoreAuth=true` on a source URL"
   in `07-component-types.md`).
8. **Dynamic output options quality (`getOutputPortOptions`)** — the generated
   options MUST derive from a single shared schema const where every leaf has
   `type` + `title` (human label, e.g. "Event ID", not the raw field name) +
   `example`; nested objects use proper JSON Schema `properties` (`{type, title}`
   nodes — never `{label, value}` inside `properties`). Raw field names as labels
   or missing types render as bare keys in the designer variable picker. If the
   behavior appends fields to each record (e.g. `index`/`count`), declare them too;
   only declare fields the behavior actually sends.
   That const MUST be a complete JSON Schema exported as **`ITEM_SCHEMA`**
   (`{ type, required, properties }`, declared above `module.exports`, passed to the
   helper as `ITEM_SCHEMA.properties`) — see "Export the item schema as
   `ITEM_SCHEMA`" in `07-component-types.md`. A dynamic port declares nothing in
   component.json, so without the export the whole output contract is invisible to
   offline checks and `verify` must treat every field as required. Missing export =
   `warning` (rule `outport.item-schema-missing`); exported but with no `required`
   on a payload that is polymorphic or has optional fields = `warning`
   (`outport.required-missing`).
9. **inspector.inputs** — labels, descriptions, types for all inputs;
   entity-reference inputs have a `source` pointing to a List/Find component.
10. **quota** — present for components that call external APIs.
11. **Input types** (per `08-best-practices.md`, "component.json Requirements",
   and "Type Mapping for Input Ports" in `05-component-config.md`): a date or
   date-time input rendered as inspector `text` = `warning`; a `toggle` without
   `defaultValue` = `info` (it reads as `undefined`, not `false`); a select with
   a single option = `info`; a **new** input name with a pipe `|` = `error`,
   with snake_case = `warning` (existing inputs are never renamed).

### Behavior file (.js)
1. **HTTP client** matches the connector's established pattern (consistency is paramount).
2. **Auth** uses the same fields/headers as `auth.js`; no hardcoded credentials.
3. **Error handling** — API errors handled and wrapped with context, not crashing.
4. **Output** — sent on the correct port; no undefined/null output.
5. **Find page size** — one request with the API's maximum page size, that
   maximum named in the description together with a hint to narrow the filters,
   no `limit`/`offset` inputs ("Find (Items) Components" in
   `07-component-types.md`). A **public List component** (`List…` without
   `"private": true`) on a new component = `error`: it should be a Find with the
   API's filters, or a private dropdown source. A `limit`/`offset` input on a new
   component = `error` (it fails the `find-list-no-pagination` validator); on
   a released component it is connector debt, not a rename to make.
6. **outputType** supported for Find components (flat, first, count, …).
7. **tenantId / accountId** passed correctly for multi-tenant connectors.
8. **MakeApiCall pins the origin** — the component sends the account's
   credential to the URL it is given, so it MUST resolve the input against
   the API base with the `URL` parser and reject a foreign origin,
   credentials in the URL and protocol-relative input ("MakeApiCall" in
   `07-component-types.md`). A `startsWith`/concatenation check, or an
   unrestricted "full URL" input, = `error` (credential exfiltration).
9. **Multiselect normalization** — every `multiselect` inspector input is
   passed through the shared `lib.normalizeMultiselectInput()` before the
   API call ("Multiselect Inputs" in `08-best-practices.md`); a raw value
   breaks when it arrives as a comma-separated string from a variable.
   `text` inputs that accept comma-separated values are NOT normalized.
10. **Dynamic-source caching** — if the component is referenced as a `source.url`
   from any sibling `component.json` (detected in review step 5), its live fetch
   MUST be cached (`context.staticCache` + `context.lock`, TTL
   `context.config.listCacheTTL`) and errors suppressed for source calls, per
   `07-component-types.md` → "Dynamic Source Calls". The cache key must include
   every result-shaping input (token, tenant, params). Uncached source fetch =
   `error` — inspector opens fire concurrent bursts that trip API rate limits
   (429). Self-references used only for `generateOutputPortOptions` (static
   options) are exempt and must not call the API at all.
11. **User input in the request host** — check `auth.js`, `lib.js` and the
   behavior file together. A subdomain, instance or region field interpolated
   into a host (`https://${context.auth.domain}.service.com`) MUST pass an
   allowlist check first (`/^[a-z0-9][a-z0-9-]*$/i`), on the value as stored,
   in one helper used by `auth.js` and every component (`serviceOrigin()` in
   `examples/auth/api-key.js`). Severity follows the file:
   - **`auth.js` unchecked = `error`** (credential exfiltration: `evil.example/x?`
     sends the API key, the access token, or in `requestAccessToken` the OAuth
     client secret of the platform's app to `evil.example`).
   - **A component that reads the stored value unchecked = `info`**, when
     `auth.js` checks it. The stored value passed that check at login. An
     account stored before the check could only have been created by its owner,
     against a host that answered the login, so it holds that owner's own key or
     a token the host issued — no other user's credential. Using the helper
     everywhere is still right for new code; on an existing connector it is a
     follow-up, not a blocker. Same split as the `auth-field-in-request-host`
     validator (failure in `auth.js`, warning elsewhere).
12. **Every output send is awaited or returned** (per `06-component-behavior.md`
   → "Sending Output"). A bare `context.sendJson(...)` / `send` / `sendArray`
   statement, or a send inside a `forEach` callback, is an `error`. The
   component resolves before the output is sent: an Each item can be reported
   as `dropped`, and a failed send is swallowed. Also check that callers await
   helpers that send (`lib.sendArrayOutput`). The `send-output-awaited`
   validator cannot follow helpers.
13. **CSV output quoting** — if the connector defines `toCsv` (lib.js,
   lib.generated.js or a commons file), a cell holding a comma, a double quote
   or a line break MUST be quoted with its inner quotes doubled (RFC 4180), and
   cells MUST be taken by header column, not `Object.values(record)` ("outputType
   Helper Functions" in `07-component-types.md`). An unquoted join, or an
   `Object.values` row, = `error`, rule `csv-cells-quoted`: a JSON-stringified
   array always holds commas and quotes, so every record with an array field
   splits into extra columns.
14. **Required inputs asserted** — every input in `schema.required` is checked
   in the behavior and a missing one throws `context.CancelError('<Name> is
   required!')` (`08-best-practices.md`). Missing assert = `warning`.
15. **`context.setTimeout` below one minute** — a delay under 60 000 ms, or a
   total duration computed from one, = `warning`: production rounds it up to a
   minute silently while `appmixer test component` does not ("Scheduling Work
   Later" in `06-component-behavior.md`).

### Async components only (when review step 6 answered YES)

Apply `14-async-components.md`. Its decision rule is: if the provider offers a
callback/webhook URL parameter, the component MUST use the **self-callback**
shape (`"webhook": true` + `context.getWebhookUrl()` + a second, completion
port); if the provider only offers a status endpoint to poll, it MUST use a
**continuation chain** (`context.setTimeout`, minimum interval one minute).

1. **Callback URL exposed as a component input** — `error`, rule
   `async.callback-url-as-input`. The reference file names this explicitly: the
   moment a user fills it in, the provider delivers elsewhere and the completion
   port silently never fires. None of the four reference implementations
   (`clearbit/enrichment/FindPerson`, `plivo/sms/SendSMSAndWaitForReply`,
   `twilio/calls/ForwardCall`, `utils/tasks/RequestApproval`) expose one.
2. **Neither shape implemented** — `error`, rule `async.no-completion-path`.
   Returning a job id on `out` and leaving the user to poll — whether by hand in
   the flow, via a `Wait` timer, or through a companion status component — is
   not a completion path. Check which of the two shapes the provider's API
   supports before deciding which one to recommend.
3. **Blocking instead of continuing** — sleeping or polling in a loop inside
   `receive()` holds a worker for the whole job. `warning` normally, `info` when
   a sibling connector does the same deliberately AND the wait is short enough
   that the one-minute continuation floor would be too coarse.
4. **`tick()` used to deliver completion**, or a separate polling trigger used as
   an action's completion path — `error`. A tick emit has no message scope, so it
   cannot continue the branch that started the job. (A polling trigger is still
   legitimate on its own, for jobs submitted outside Appmixer.)
5. **Missing echo** on the self-callback shape — one component instance has ONE
   callback URL, so parallel jobs arrive in completion order. The job's inputs
   plus a **Correlation ID** input must be echoed on both ports; without them a
   downstream component cannot tell which result belongs to which input —
   `warning`.
6. **Echo carried in component state** rather than in the callback URL —
   `warning`, rule `async.echo-in-state`. `stateSet` after the submit races the
   provider's callback (it starts working the moment it accepts the job), a
   redelivered callback finds the entry already `stateUnset`, and state has no
   TTL so a job that never calls back leaks its entry forever. The fix is to
   append the echo to `context.getWebhookUrl()` and read it back from
   `context.messages.webhook.content.query`.
7. **Callback emitted without checking it carries a job id** — `warning`, rule
   `async.unguarded-callback`. Anything can POST to a webhook URL; without the
   guard a stray or replayed request emits a `done` carrying an empty result.
8. **`context.response()` not in a `finally`** — `warning`, rule
   `async.ack-not-guaranteed`. An emit (or a state call) that throws before the
   ack means no 2xx, the provider redelivers, and the redelivery re-runs the
   same failure.
9. **Submit drops a file read stream on the error path**, or accepts a missing
   job id from the submit response — `warning`. An un-destroyed stream holds a
   descriptor per failed attempt; a missing job id sends `request_id: undefined`
   into the flow and silently unlinks the callback, so it should throw.
10. **A `limit-concurrency` quota rule whose comment describes capping in-flight
    jobs** on a component that submits and returns — `info`. The slot is released
    when `receive()` returns, so it caps concurrent submissions only; the comment
    must not claim protection the rule no longer provides.

### Triggers only
1. **`test(context)` present** — triggers should implement `test()` so Flow Test
   Mode works; its absence is a `warning` (rule `trigger.test-missing`).
2. **`test()` quality** (per `10-trigger-test-method.md`): shares the
   request+mapping path with `tick()`/`receive()` (no duplicated URL/auth/query
   logic); read-only upstream; no state writes (`saveState`/`stateSet`/…);
   honors `context.properties` filters; emits exactly ONE item via `sendJson`
   on the correct port; throws (never fabricates synthetic data) when no real
   example exists.
3. **Polling trigger that diffs known IDs** (per `07-component-types.md`
   "Results That Do Not Fit on One Page"): asks for the newest items first
   explicitly, and does not fire an older item that moves onto the page when a
   newer one leaves the results (a stored floor, or all pages read). A known-ID
   diff over a single page with neither is an `error`. Per "A Partial or Empty
   Answer Keeps the State", a tick that saves a partial answer, or an empty one
   while the state knows items, as the new state is an `error` too: the next
   tick fires the whole page again.
4. **Plugin route scopes every event to its tenant** (connectors with
   `plugin.js` + `routes.js`, per "Tenant isolation" in `07-component-types.md`).
   Every `context.triggerListeners` call either carries the tenant in
   `eventName` (`${type}:${tenantId}`) or passes a `filter` matched against
   `listener.params`. When the tenant cannot be determined it delivers nothing
   (fail closed). A constant `eventName` with no `filter` = `error`: one
   tenant's events reach every other tenant's flows. A route with `auth: false`
   and no signature check that routes by an id from the payload = `error`
   (anyone can inject events into a tenant's flows).
5. **Webhook trigger verifies that a call is authentic** (`webhook: true`, per
   "Verify that a call is authentic" in `07-component-types.md`). `receive()`
   checks the vendor's signature or a per-registration secret kept in state,
   with `crypto.timingSafeEqual`, before any API request or emit, and fails
   closed. A `receive()` that emits whatever the payload names with no such
   check = `error` on a new trigger, `warning` on an existing one. A vendor that
   offers neither signature nor custom headers/URL must be stated in a comment.

### AI Agents only (an `AIAgent` component of an LLM connector)

Check against `references/18-ai-agents.md`:

1. **`model` or `instructions` as component properties** instead of inputs on the
   `in` port — `error` on a new agent (they cannot be bound to flow variables);
   `warning` on an existing one that keeps the properties as a fallback.
2. **A separate `tool` or `mcp` port on a new agent** — `warning`. Every tool,
   MCP servers included, belongs on the `tools` port; `ai/openai` keeps its
   released `mcp` port only for existing flows.
3. **`sendJson` on the `tools` port while a plain tool or an MCP server is on it**
   — `error`. The engine enqueues one copy per link, so every tool on the port
   runs. Next to other tools a `Tool Start` is called through
   `POST /flows/{flowId}/components/{id}?enqueueOnly=true` with the agent's
   `correlationId`; `sendJson` is right only when the port holds Tool Starts only.
4. **A function definition without `parameters`** — `error` for Mistral (422),
   `warning` elsewhere; a tool without inputs declares an empty object schema.
5. **A tool call left unanswered** (timeout or parse error not turned into an
   output text, or `executeComponentTool` allowed to throw) — `error`: the next
   request is rejected, or the whole agent retries because one tool failed.
   Two calls of the same `Tool Start` run at once — `error`: they share the
   flow-state key and can swap outputs.
6. **Instructions stored inside the thread history** — `warning`: a thread then
   runs on stale instructions and loses them when the history is summarized.
7. **`tool.js` / `toolChain.js` / `mcp.js` that differ from `ai/mistral`'s**
   — `warning`, name the drift; the files are copied, not shared. Compare
   agents only: `ai/mcptools` (MCP Gateway) differs on purpose.
8. **Model content read as a string only** — `warning`: reasoning models return a
   list of chunks; take the `text` parts.

### MCP server connectors only (`appmixer.mcpservers.*`)
Check against `references/20-mcp-servers.md`:
- A new or changed MCP connector spawns a local server (`StdioClientTransport`, `server.js`, a vendor MCP package) although the vendor runs an official remote MCP server — **error**. Name the remote URL.
- The MCP URL comes from a component input or the account while a stored credential is sent with it — **error** (credential exfiltration). Exception: a self-managed instance base URL from the account, checked as `02-authentication.md` requires (`https:` only, no userinfo, only `url.origin`, one helper for `auth.js` and every component), with a fixed path appended.
- A credential in the URL (path or query) — **error**.
- `client.close()` not in a `finally` that also covers a failed `connect` — **warning**.
- No request `timeout` passed to `callTool` / `listTools` (the SDK default of 60 s cuts slow tools off) — **error**.
- `MCPServer` `callTool` runs a tool that is not checked in **Tools** (its webhook answers without credentials) — **error**.
- `MCPServer` answers a failed `callTool` with an error status (the agent's model then sees only "status code 500") — **warning**.
- `auth.js` (`validate`, or an OAuth2 function) rethrows the caught HTTP client error, or has no `try`/`catch` so it escapes uncaught (its `config` holds the credential) — **error**. Whether the new error still tells the engine that a token was rejected: "Connector-level files", item 6.
- Headers or transport options logged (they hold the credential) — **error**.
- `CallTool` sends text-field values to `array` / `object` / `number` parameters unconverted (nullable types such as `["null", "integer"]` included), or sends an `isError` result on `out` — **error**.
- `MCPServer` or `CallTool` answers only `content[0].text` where the server puts just a summary there and the data in `structuredContent` or in a later part of `content` (an embedded `resource`) — **warning**.
- `MCPServer` does not send `output` on its `out` port — **warning**.
- A 401/403 from the MCP server is retried instead of failing as a `CancelError` — **warning**.
- The module points at another connector's service (`appmixer:<vendor>`) instead of its own `appmixer:mcpservers:<module>` — **error**: a bundle cannot depend on another connector.
- `validate` does not call the MCP endpoint (or, for a server that accepts any key, a vendor endpoint or a cheap tool that needs it), so a rejected credential passes connect — **warning**.
- An OAuth connector for a server whose client is obtained at connect time (dynamic client registration, CIMD), or a PKCE verifier derived from the ticket — **error**: not supported until Appmixer-ai/appmixer-core#5249 ships.
- A stdio → remote rewrite without a major `bundle.json` bump and a `BREAKING:` entry naming changed tools and account changes — **error**.
- A rewrite to a cloud-only server that drops a base URL field but still sends the token of an account that carries one, or `validate` sends the token to the stored base URL — **error**.
- A rewrite whose changelog does not name the new outbound host — **warning**.

### Dependency changes only (a `package.json` or `package-lock.json` changed)
Check against `references/19-security-dependency-fixes.md`:
- `package-lock.json` changed together with its `package.json` and in sync (`npm ci` passes) — **error** otherwise: the engine installs with `npm ci`.
- The new versions run on Node 24 (`engines.node` allows it, the file that requires them loads) — **error** otherwise. ESM-only or "needs Node 20/22" is not a finding.
- No connector-level `axios` / `request` / `node-fetch`; HTTP goes through `context.httpRequest` — **error** for a newly added one.
- `overrides` used only for transitive dependencies, with the reason in the change description — **warning** otherwise.
- One `bundle.json` bump per changed connector with a changelog entry; workspace-root tooling is not changed together with connectors — **warning** otherwise.

### Connector-level files (a whole-connector review, or when one of them changed)

Check against `references/01-connectors.md` and `references/02-authentication.md`:

1. **service.json / bundle.json** — both carry the same `<vendor>.<connector>`
   name, matching the directory; mismatch = `error`. An unreleased connector has
   exactly one `bundle.json` version entry ("Single Version Rule") — extra
   pre-created versions = `warning`.
2. **Icons are SVG** — `service.json` and every `component.json` carry a
   `data:image/svg+xml` URI; a PNG or JPEG data URI = `error` (it fails the
   `component-icon-svg` validator).
3. **`artifacts/api-sources.json`** — present, with `apiReference`; `changelog`
   and `openApi` either a URL or an explicit `null`. Missing file on a new
   connector = `warning`, rule `connector.api-sources-missing`. A read-only
   review does not open the URLs.
4. **A new OAuth scope on an existing connector** without a major `bundle.json`
   bump and a `BREAKING:` changelog entry = `error`: every existing user has to
   re-authenticate ("OAuth 2.0 Authentication" in `02-authentication.md`).
5. **`requestProfileInfo` of an `apiKey` auth** returns the profile, or an object
   with the obfuscated key when the API has no profile endpoint
   ("auth.js Requirements" in `08-best-practices.md`) — `warning` otherwise.
6. **A rejected token reaches the engine** (MCP connectors included; "An error
   thrown by `validateAccessToken`…" in `02-authentication.md`):
   - an OAuth2 `validateAccessToken` or `refreshAccessToken` replaces the HTTP
     client's error with one that has no `statusCode` and is no
     `context.InvalidTokenError` = `error`: a revoked token is neither refreshed
     nor marked invalid;
   - `validateAccessToken` reports a rejected token only through its return value
     (`return false`, `return !!data.id`), which the engine ignores = `error`
     when the vendor answers a rejected token with HTTP 200; no finding when it
     answers 400/401/403, that error already gets through;
   - `context.InvalidTokenError` thrown for a temporary failure (429, 5xx,
     network) = `error`: it can invalidate a working account.

### Cross-cutting
- Naming consistency with sibling components.
- Inspector field labels match outPort schema field names.

### Family consistency (soft — suggestions, not defects)

Connectors in the same family should be recognizable to someone who already
knows a sibling: a flow built on Drive should be rebuildable on SharePoint
without relearning the vocabulary. Compare against one or two peers, in this
order of value:

1. **Missing operations** — `family.missing-operation`. What do peers offer
   that this connector doesn't, and does the vendor's API actually support it?
   This is the check worth doing; the rest is polish. It is how gaps surface —
   at the time of writing, for instance, `microsoft/onedrive` had no delete,
   search or copy although `google/drive` has all three and the Graph API
   supports them. Name the peer that has it. A read-only review does not
   research the vendor API: when you do not know whether the API supports the
   operation, phrase the suggestion as a question ("does the API allow
   deleting a file?") rather than as a gap.
2. **Gratuitous naming divergence** — `family.naming-divergence`. Same concept,
   different name: `GetFile` vs `GetFileMetadata`, `query` vs `q`, `fileTypes`
   vs `fileTypesRestriction`. For a **new, unreleased** component, suggest
   adopting the family's existing name — it is free now. For an **already
   released** one, record it as a note for a future migration and do not offer
   a rename as the fix: renaming a published component breaks live flows and
   costs a major bump.
3. **Family conventions** — `family.convention`. Behavior the family has
   settled on beyond the general rules — for storage, a Find whose query is
   empty lists the folder instead of failing, so no separate List component is
   needed. The general shape rules (`outputType`, `notFound`, `ITEM_SCHEMA`,
   `{}` from Delete/Update) are already checked above as defects; report a
   breach of those in the issues table, not here.

Do **not** report these — each is a legitimate difference, not drift:

- **Output field names that follow the vendor's API** (`modified_at` vs
  `modifiedTime` vs `lastModifiedDateTime`). Keep the vendor's vocabulary. A
  synthetic normalized one stops matching the vendor's docs and the connector's
  own MakeApiCall output, which costs more than it buys.
- **Operations the API genuinely cannot do.** S3 has no folders, no move and no
  rename; FTP has no IDs, no search and no sharing; Dropbox is path-based where
  the others are ID-based. A family is a resemblance, not a lowest common
  denominator — do not propose faking a capability to fill a slot.
- **Vendor-specific components with no peer analogue** — Box locking and
  comments, Graph `ListDrives`/`ListSites`, S3 buckets, Drive `GooglePicker`.
  Breadth beyond the family is a feature.
- **Input order, labels and tooltips**, and differences that exist because the
  underlying APIs differ rather than because nobody looked.

## Output format

Report the findings as readable Markdown — no JSON. Structure:

1. **Header line** — component (or connector) name, detected type, one-sentence
   purpose, and the issue count by severity (e.g. `0 errors, 2 warnings, 3 info`).
2. **Issues table** — one row per finding, most severe first:

   | Severity | Component | Rule | Finding | Suggested fix |
   |----------|-----------|------|---------|---------------|
   | warning | FindPersons | source.required-inputs-missing | generateOutputPortOptions source doesn't supply required `projectId` | add `"in/projectId": "dummy"` to `source.data.messages` |

   - `Rule` is a short kebab-case id (e.g. `schema.type-missing`) so findings are
     easy to reference in a follow-up ("fix the two source.* warnings").
   - Group identical findings that hit multiple components into ONE row listing
     the components — don't repeat the same finding per component.
   - When reviewing a whole connector, keep a single table for all components.
3. **Connector debt** (only when step 7 ran) — validator failures outside the
   reviewed component: the count per rule, the affected components, and whether
   each fix is mechanical or needs API knowledge, a live check or a breaking
   change. End with the question for the user: fix now, in a separate change, or
   leave it. Write "none" when the connector is clean.
4. **Family suggestions** (only when step 8 ran) — the peer(s) compared
   against, then one bullet per finding with its `family.*` rule id, missing
   operations first. No severity and no count in the header line: these are
   suggestions for the user to weigh, not defects. Write "none" when the
   connector matches its family.
5. **Passed checks** — a short bullet list of what was verified and found OK, so
   a clean review is distinguishable from a shallow one.

If there are no findings, say so explicitly and still list the passed checks.

| Severity | Meaning |
|----------|---------|
| `error` | Violates a mandatory rule — must be fixed |
| `warning` | Should be fixed — may cause issues |
| `info` | Improvement suggestion — optional |
