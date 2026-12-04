---
name: test-connector
description: Test and validate an Appmixer connector — ordered test plan, a CLI component test+fix cycle, and E2E flow testing on a live instance (upload flows, run, evaluate, fix loop). Use when user wants to test a connector, plan testing, test a component, run E2E flows, upload flows, or validate it works. Triggers on "test connector", "run e2e", "upload flows", "execute test flows", "spusť testy".
license: MIT
metadata:
  author: Appmixer
  version: "1.2.0"
  homepage: https://www.appmixer.com
  repository: https://github.com/Appmixer-ai/appmixer-skills
---

# Test Connector

Tests a connector's components with real API calls via the **`appmixer` CLI**
and validates their output.

> **Scope:** this skill covers two testing modes:
>
> 1. **CLI component tests** — the workflow in this file: ordered test plan,
>    then a component test+fix cycle via `appmixer test component`.
> 2. **E2E flow testing on a live instance** — publish the connector and
>    prepare the instance (`references/12-e2e-upload.md`), import the flows
>    with `appmixer e2e import`, then run and evaluate them with
>    `appmixer e2e run` (`references/13-e2e-run.md`). Flows are generated
>    during the build (`build-connector`, `references/11-e2e-flow-generation.md`
>    there). All E2E tooling ships with the `appmixer` CLI (`appmixer e2e
>    import|run|list|results|export|validate|rm`) — this skill bundles no
>    scripts.
>
> **You (the agent) do this directly** — plan the test order, resolve
real inputs, run the CLI, interpret the output, fix on failure, and re-test.
There is no sub-agent to spawn.

## Prerequisites

- **`appmixer` CLI** — installed, version **2.6.0 or newer** (`appmixer --version`;
  the first with `test component --test`, `connector verify` and the `e2e`
  commands), and configured (`appmixer url` + login). This is an external tool
  the skill drives; it is a prerequisite, not a bundled dependency.
- **Connector npm dependencies** — connectors may declare their own runtime deps
  (e.g. `request-promise` in `microsoft/`); a missing one makes
  `appmixer test component` fail with `Cannot find module`. Install them once per
  workspace before testing — if the workspace ships `scripts/npm_install.js`
  (the appmixer-connectors repo does), run it from the workspace root; otherwise
  `npm install` in each connector dir that has a `package.json`:
  ```bash
  node scripts/npm_install.js
  ```
- **Auth credentials** — the connector must have valid auth in
  `~/.config/configstore/appmixer.json` (see Step 0 — a presence check; never
  copy values out of that file, never edit it).
- **Run from the connector workspace** — the current directory (or a parent)
  must contain `src/<vendor>/`; components live at
  `src/<vendor>/<connector>/core/<Component>/`. Only when running from
  elsewhere, point `APPMIXER_SKILL_CONNECTORS_DIR` at the workspace root
  (optional override). `<vendor>` is the namespace directory under `src/` — `appmixer` is only the
  default; a workspace can hold several vendors side by side. Bare connector
  names are searched across all vendor dirs; when ambiguous, qualify as
  `<vendor>/<connector>`.
  Note: the auth configstore keys (`<vendor>:<connector>`) use the vendor from
  the connector's `service.json` name.
- **Test plan** — a `test-plan.json` (create it in Step 0a below if absent).

## The test command

Run one component test with real inputs:

```bash
appmixer test component src/<vendor>/<connector>/core/<Component> \
  -i '{"in": {<flat input fields>}}'
```

- Inputs are wrapped in an `"in"` object matching the component's `inPorts`/inspector fields.
- Exit code `0` = success (output is in stdout); `1` = failure (read stdout/stderr — the error usually names the exact problem).
- **Dynamic output schema** (List/Find with `outputType`): add
  `-p '{"generateOutputPortOptions": true}'` with the same inputs to get the
  schema options instead of live data.
- **Triggers**: `appmixer test component <trigger dir> --test` (properties via
  `-p '{...}'`) invokes the trigger's `test(context)` the way Flow Test Mode
  does — read-only, and it must emit one real item. To exercise the production
  path as well, run the real `tick()` loop: the same `-p` properties, a short
  `-t` tick period, and a matching resource created mid-run (through one of the
  connector's own components); watch for the emitted message.
- Run **one test at a time** and wait for the result before the next.

## Step 0a: Create the test plan (if missing)

If `src/<vendor>/<connector>/artifacts/ai-artifacts/test-plan.json`
does not exist, create it first — an ordered plan with dependency analysis for
all components. **Only read** component files here — do not run, validate, or
authenticate anything.

1. **List the components.** Enumerate the directories with a `component.json`
   under `src/<vendor>/<connector>/` (typically under `core/`).
2. **Understand each component.** Read every `component.json` (and its behavior
   `.js` when needed) to learn what it does, its inputs, and its outputs.
3. **Design the test sequence** mimicking how users actually use the service:
   - **Test dependencies first** — components that create resources come before
     those that read, update, or delete them.
   - **Reuse test data** — outputs from earlier tests (e.g. a created ID) feed
     inputs of later tests.
   - **Follow natural workflows** — order components the way a user would use
     them. Example (Google Calendar): `CreateCalendar → ListCalendars →
     CreateEvent → FindEvents → UpdateEvent → DeleteEvent → DeleteCalendar`.
4. **Write the plan** to `artifacts/ai-artifacts/test-plan.json` — an ordered
   array, one entry per component:

   ```json
   {
     "plan": [
       { "name": "ComponentName", "completed": false, "result": {} }
     ]
   }
   ```

   Report: `OK: Test plan with N component(s).` If the user only wanted the
   plan, stop here.

## Step 0: Pre-flight auth check (MANDATORY)

Before testing, verify auth exists — running tests without valid auth wastes time.
This check prints **key names only**. It is the one sanctioned read of the
configstore: never print, copy or export a credential *value* from that file
(see "Never lift a credential out of `appmixer.json`" in
`references/12-e2e-upload.md`).

```bash
python3 -c "
import json, sys
try:
    d = json.load(open('$HOME/.config/configstore/appmixer.json'))
    entry = d.get('<vendor>:<connector>', {})
    # apiKey login stores the fields under authFields; OAuth login stores accessToken at the top level
    fields = entry.get('authFields') or {k: 1 for k in ('accessToken', 'refreshToken') if entry.get(k)}
    if not fields:
        print('No auth credentials for <connector>. Ask user for API key/credentials.'); sys.exit(1)
    print('Auth found:', list(fields.keys()))
except FileNotFoundError:
    print('appmixer.json not found. Set up auth first.'); sys.exit(1)
"
```

If auth is missing: **set it up via the CLI — never write, patch or delete
`appmixer.json` by hand**, not even temporarily or with a backup. It is the
developer's live CLI session: the CLI stores more than `authFields` (e.g.
`authFilePath`), hand-written entries break `appmixer test component` in
non-obvious ways, and whatever you leave behind is what the developer's next
`appmixer` command runs against.

Do not stop at "no credentials, ask the user" either. This one login is what
turns a generated connector into a tested one — `appmixer test component`,
`appmixer connector verify` (schema conformance against live payloads,
`--record` samples for offline CI) and the E2E account all hang off it. Make
that case in one message, with the command ready to run.

### Prepare the login command (from `auth.js` — never guess the flags)

Read `src/<vendor>/<connector>/auth.js` and build the command from what it
declares:

- **`type: 'apiKey'`** — the browser form asks for every key of
  `definition.auth` (`apiKey`, often a `subdomain` / `region` / `shard`):
  ```bash
  appmixer test auth login src/<vendor>/<connector>/auth.js
  ```
  List those fields with their `tooltip`s so the user has the values ready
  before the browser opens.
- **`type: 'oauth2'`** — the user needs an OAuth app registered at the
  provider whose allowed redirect URL is
  `http://localhost:2300/auth/<service name from service.json, e.g. appmixer:github>/callback`;
  the scope comes from `definition.scope` in `auth.js` (`-o` only *extends*
  it — list the scopes so the user can check the app grants them):
  ```bash
  appmixer test auth login src/<vendor>/<connector>/auth.js \
    -c <clientId> -s <clientSecret>
  ```
  The client secret is the user's to type: hand them the command with the
  placeholders and let them fill it in (or run it themselves), rather than
  pasting the secret into a command you print.

Then say what the login buys and what they will see, shaped like:

> "Nothing has been run against <service> yet. Log in once and I can test every
> component against the real API, verify the output schemas against live
> payloads and record samples for CI. I've prepared the command:
> `appmixer test auth login src/<vendor>/<connector>/auth.js` — it opens a
> browser where you enter <fields>. Shall I run it?"

The command starts a local server on port 2300 and opens a browser where the
user enters the auth fields (API key) or completes the OAuth consent — this
part is the user's. Run it after their yes and wait until it exits before
testing. For OAuth this browser flow is the ONLY way to obtain tokens. Verify
success by re-running the pre-flight check above.

If the user declines, say so in your report — a connector without local auth
was validated, not tested — and do not present it otherwise.

## Testing workflow

### Step 1: Resolve ALL input dependencies BEFORE testing

The most critical step. Provide **real, valid values for EVERY input** — never
guess IDs or use placeholders like `"1"`, `"test-id"`.

For each input in the component's `component.json`:

- **Auth context first** — a value the connector keeps in its auth fields
  (`locationId`, `accountId`, a subdomain) reaches the component through
  `context.auth`: the CLI injects the stored auth, so it needs no input from
  you. Do not read it out of `appmixer.json` — the same entry holds the API key
  or token, and Step 0 allows key names only. When a component *input* needs
  such a value, get it the way a user would: from the connector's own
  List/Find/Get component, or `MakeApiCall`.
- **Reuse earlier test outputs** — if a prior component (e.g. `CreateDeal`) was
  tested, its output (in `test-plan.json`) may contain the IDs you need.
- **Entity-reference inputs** (names ending in `_id` or referencing another entity —
  `view_id`, `owner_id`, `stage_id`, `pipeline_id`, `account_id`, …) almost always
  need a real ID from the service. Resolve them **dynamically** — never hardcode
  tenant-specific IDs from previous outputs:
  1. **Find components** (`FindXxx`) — preferred, support filtering
  2. **List components** (`ListXxx`) — fallback
  3. **Get components** (`GetXxx`) — if you already have an ID
  4. **Create components** (`CreateXxx`) — create the entity if nothing can discover it

  Examples: `owner_id` → FindUsers/ListUsers; `stage_id` → FindStages/ListDealStages;
  `pipeline_id` → FindPipelines; `account_id` → FindAccounts.
- **Inspector `source`** — if an input in `inspector.inputs` has a `source`, it names
  exactly which component provides valid options; call it.
- **Simple inputs** (`name`, `email`, `amount`, …) — use realistic test data.

### Step 2: Gather dependency values

Run the appropriate Find/List/Get/Create component (via the test command) for each
entity-reference input; extract the needed ID (usually the first item).

### Step 3: Run the actual test

Run the component with ALL gathered values plus realistic data for simple inputs.

### Step 4: Validate the output

- Determine pass/fail (criteria below).
- **Validate the output shape** against the component's declared output:
  - **Static schema** — `outPorts[].schema`: check the output matches (types,
    required fields); flag undeclared fields.
  - **Dynamic schema** — call the test again with `-p '{"generateOutputPortOptions": true}'`
    and check the generated options.
  - **No schema** — if the component produces output but declares no schema, that's a
    finding: the `component.json` should add one.

## Pass / fail criteria

A test **passes** only if a run with `exitCode 0` sends **meaningful data to the
`out` port**:

- Real data on `out` (not `{}`, not an empty `result: []`), **or**
- A message to the `notFound` port (a valid negative result).

A run that only generates a schema (`generateOutputPortOptions`) does **not** count
as a meaningful test on its own. `exitCode != 0`, or only empty `{}` on `out`, is a
**failure**.

Record the result (status, reason) for the component in `test-plan.json`.

## Critical rules

- Never guess or use placeholder IDs, and never read a value out of
  `appmixer.json` to get one (Step 0: key names only).
- Resolve ALL entity-reference inputs via Find/List/Get/Create before testing;
  prefer Find over List.
- Never hardcode tenant-specific IDs from previous outputs — re-resolve dynamically.
- Do NOT test required-field validation (unnecessary failures); always pass required fields.
- One test at a time; wait for each result.
- On HTTP 400/422, READ the error — it usually names the missing/invalid field. Do
  NOT blindly retry with the same inputs.
- When **fixing** a component, first read 2–3 sibling components to match the
  connector's established patterns (HTTP client, auth, output). Consistency within
  the connector outweighs any single best practice. Preserve icons; only edit
  `component.json` / behavior `.js`.
- **STOP** if the test fails and you're unsure how to fix it; if you know the fix,
  apply it and re-test.
- **STOP immediately** on `[ERROR]: Mongo DB not connected!` or
  `[ERROR]: Request failed with status code 403!`.

## Known CLI limitations

- **`context.staticCache` / `context.lock` in `appmixer test component`** — when a
  code path that touches them fails with `TypeError: Missing static cache`
  (thrown when `.get()`/`.set()` is called, not on property access), the CLI's
  local runtime does not implement them. This is a CLI limitation, NOT a
  component bug: connectors MUST still implement the caching patterns required
  by the design rules (dynamic sources, `getProjectApiToken`-style lookups).
  Test the component's non-cached path if it has one, otherwise record the
  component as `not-cli-testable (staticCache)` in `test-plan.json` and verify
  it on a live instance instead. Do NOT rewrite a component just to dodge this
  error.

## Troubleshooting

| Error | Solution |
|-------|----------|
| **404 Not Found** | Resolve a real ID via a Find/List component (prefer Find). |
| **400 / Invalid ID** | The ID is wrong or tenant-specific — re-resolve via Find/List. |
| **Validation Error** | Check `component.json` input requirements; adjust test data. |
| **Auth Failed (401/403)** | Stop, do not retry. Verify the connector's auth is configured (Step 0) and that the key or token has the scopes the endpoint needs. |
| **Rate Limit** | Add delays between tests. |
| **Output Schema Mismatch** | Actual output ≠ declared schema — fix the component logic or the schema. |
| **Cannot read properties of undefined (reading 'execute')** | Read 2–3 sibling components and follow their established pattern. |

## Live verification (after the component loop, before E2E)

Once every component in the plan passes, run the live semantic check — it
reuses the credentials Step 0 stored, so it costs one command:

```bash
appmixer connector verify <connector>            # read-only schema conformance
appmixer connector verify <connector> --write    # + enum round-trips (creates + cleans up records)
appmixer connector verify <connector> --record   # save sanitized output shapes to artifacts/samples/ (keep them)
```

Interpret findings per `references/15-live-verification.md`: FAIL
declared-but-absent = dead variable-picker entry (fix the schema or mapping);
WARN returned-but-undeclared = candidates to declare; round-trip FAIL names
the option whose label the service disagrees with. `--write` needs the
connector's `artifacts/verify.json` round-trip specs (authored by
`build-connector`) and must never run against a production tenant. After a
green `--record`, keep `artifacts/samples/` with the connector so conformance can be re-checked
offline (`--offline`, no credentials). If verify reports `No stored
credentials`, pass them with `--auth <file>` (an OAuth connector needs
`{"accessToken": "…"}`) — never patch the configstore to make it resolve; the
reference has the recipe, including the negative control after an auth migration.

## E2E flow testing

When the user wants end-to-end validation on a live Appmixer instance (not just
CLI component tests), follow the two references shipped with this skill:

1. **Publish & prepare** — `references/12-e2e-upload.md`: publish the connector
   (`appmixer pack` + `publish`) and verify the auth account; then
   `appmixer e2e import` uploads the flows, injects the E2E stores, binds
   accounts and validates variables server-side.
2. **Run** — `references/13-e2e-run.md`: run each imported flow by ID
   (`appmixer e2e list -c <vendor>:<connector> --json` →
   `appmixer e2e run <flowId> --fix`), evaluate results
   (`appmixer e2e results`), and drive the fix loop (edit flow JSON →
   re-import → re-run; `references/09-testing.md` and
   `references/11-e2e-flow-generation.md` hold the flow design rules
   the fixes must follow).
3. **Were the changes tested?** — `references/13-e2e-run.md` → "Were the
   changes tested?": `appmixer e2e coverage <ref> --changed … --live --since …
   --deployed` after the runs. Every changed component must be `verified`;
   green flows alone are not the answer.

Flow JSONs are produced during the build by `build-connector`
(`references/11-e2e-flow-generation.md`, bundled here too for the fix loop);
`appmixer e2e validate` checks
them before import and after every fix.

**Async components need both ports asserted** — see
`references/14-async-components.md` → "Testing an async component". For a
component whose job finishes later, assert the job id on the submit port **and**
the result on the completion port, and wire both asserts into `AfterAll` so the
flow cannot pass while the callback path is broken; size the `AfterAll` window
for the provider's real job duration. If the component takes a Correlation ID,
assert it comes back on the completion port — that is the cheapest way to catch
a broken echo before a user hits it with ten parallel jobs. A flow that reaches
the result through a `Wait` timer plus a status component is testing the user's
polling, not the component's completion path, and is a sign the component is
built in the wrong shape.

**AI Agents need three E2E flows and a unit test file** — see
`references/18-ai-agents.md` → "Testing an agent": the `tools` port with a plain
tool, a chain and a branching `Tool Start` (webhook delivery); a `Tool Start` alone
on the port called twice (port delivery) plus thread memory read back from the data
store; files as context. Prompts must force
the tool and the asserts must match the tool's exact text, not the model's prose.
Condition clauses are `input` / `operator` / `value` — a clause written with
Assert's `field` / `expected` is always true and the branch test passes by accident.

**MCP server connectors (`appmixer.mcpservers.*`) test `MCPServer` through its
webhook** — see `references/20-mcp-servers.md` → "Testing". The E2E flow
needs no agent and no model: `appmixer.utils.http.Post` calls
`?action=listTools` and `?action=callTool` as the agent would, with **Tools**
limited, and one `callTool` for a tool outside the selection is asserted as
refused. Besides it: the slowest tool once live, one agent flow with
`MCPServer` on the `tools` port, and `validate` with a wrong credential.

## After changes

If testing leads to fixes:

1. **Bump `bundle.json`** and add a changelog entry (see build-connector,
   "Always bump bundle.json before publishing").
2. **Publish** the connector module (`appmixer pack` + `appmixer publish` via the configured appmixer CLI).
3. **Version control** — follow build-connector's "Publish & Version Control Rules":
   save the changes the way the workspace does, and never share them
   (push, upload) without the user's go.
