---
name: build-connector
description: Build a new Appmixer connector end-to-end — gather requirements, research the API, scaffold and generate components, then drive testing and publishing via the appmixer CLI. Use when user wants to create/scaffold/build a new connector, add components to an existing one, fix a bug in an existing component, continue an in-progress connector build, or discusses the connector development workflow. Triggers on "new connector", "create connector", "init connector", "build connector", "implement test()", "make trigger testable".
license: MIT
metadata:
  author: Appmixer
  version: "1.2.0"
  homepage: https://www.appmixer.com
  repository: https://github.com/Appmixer-ai/appmixer-skills
---

# Build Connector

Full end-to-end workflow for building an Appmixer connector: build → review →
test → publish. **You (the agent) do the scaffolding directly** — research the
API and write the files; review follows the `review-connector` skill and
testing the `test-connector` skill. No sub-agents, no install scripts.

## Prerequisites

- **Run from the connector workspace** — the current directory (or a parent)
  must contain `src/<vendor>/`; the connector is built at
  `src/<vendor>/<connector>/`. Only when running from elsewhere, point
  `APPMIXER_SKILL_CONNECTORS_DIR` at the workspace root (optional override).
  If no workspace exists yet, ask the user where to create one (`mkdir -p
  <dir>/src/<vendor>`) and continue from there.
- **`appmixer` CLI 2.6.0 or newer** (`appmixer --version`) — the validator, the
  component tests, `connector verify` and the `e2e` commands all come from it.
- **Design conventions** — bundled in this skill's own `references/` directory;
  no extra setup needed to read them.

## Design Reference

All connector design knowledge lives in the `references/` directory next to this
SKILL.md — the single source of truth for connector standards. Complete example
files (component.json, behaviors, auth.js, lib.js, an E2E flow) are in
`references/examples/`. Real-world example connectors:
https://github.com/appmixer-ai/appmixer-connectors.

| File | Content |
|------|---------|
| `00-overview.md` | Appmixer architecture overview |
| `01-connectors.md` | Connector structure, service.json, bundle.json |
| `02-authentication.md` | Auth patterns (API key, OAuth, etc.) |
| `03-plugins.md` | Plugin files (`plugin.js`, `routes.js`, `jobs.js`) — where shared helpers must live, `context.log` signature |
| `04-components.md` | Component structure and component.json |
| `05-component-config.md` | component.json schema, attribute order, input type mapping, output port schemas, nested titles, examples |
| `06-component-behavior.md` | Behavior file patterns |
| `07-component-types.md` | Actions, triggers, dynamic components |
| `08-best-practices.md` | Coding standards, naming, error handling |
| `09-testing.md` | E2E flow design, modifier functions, deterministic patterns |
| `10-trigger-test-method.md` | Trigger `test(context)` for Flow Test Mode — patterns per trigger group |
| `11-e2e-flow-generation.md` | Generating E2E test flows into `artifacts/test-flows/` (used by Step 3c) |
| `14-async-components.md` | Jobs that finish later — self-callback vs. continuation chain |
| `15-live-verification.md` | `appmixer connector verify` — authoring `artifacts/verify.json`, what the findings mean (used by Step 3b) |
| `16-agent-instructions.md` | Fixing a bug in an existing component — measured cause, smallest fix, one regression test; where to record what you learn |
| `17-demo-flows.md` | Optional demo flows in `artifacts/demo-flows/` — conventions, the schema-variable rule |
| `18-ai-agents.md` | AI Agent components — the `tools` port (plain tools, chains, `Tool Start`, MCP), memory, files, testing |
| `19-security-dependency-fixes.md` | Fixing a vulnerable npm dependency — `npm ci` lockfiles, Node 24, `overrides`, one bump per connector |
| `20-mcp-servers.md` | MCP server connectors (`appmixer.mcpservers.*`) — remote first, fixed vendor URL, own auth, the reference lib.js / MCPServer / CallTool, rewriting a stdio one |

Consult these when generating code, debugging failures, or reviewing output.

**Before changing a `package.json` or `package-lock.json` for a security reason
(a security advisory, an `npm audit` finding), read `19-security-dependency-fixes.md`.**
The engine installs with `npm ci` on Node 24: a lockfile out of sync, or a fixed
version that does not load there, makes the connector uninstallable. A bundled HTTP
client is removed in favour of `context.httpRequest`, not upgraded; with no
fix that runs on Node 24, report it instead of forcing it.

**Before writing any component whose operation does not finish inside one
request — a transcription, a render, a scrape/dataset job, an enrichment, a
human approval — read `14-async-components.md` first.** The tell is that the API
returns a job/snapshot/task **id** rather than the result, and usually offers a
callback URL parameter or a companion status endpoint. Getting this wrong is
expensive to undo later: it changes the component's ports, so fixing it after
release is a breaking change. Never solve it by returning the id and leaving the
user to poll in the flow, and never expose the callback URL as a component input.

**Before adding or rewriting an MCP server connector (`appmixer.mcpservers.*`), read
`20-mcp-servers.md`.** If the vendor runs an official remote MCP server, the
connector calls it over Streamable HTTP at a fixed URL — no bundled `server.js`,
no stdio child process — with its own service `appmixer:mcpservers:<module>`,
never the main connector's. A local stdio server is only for vendors without a
hosted one. A remote server that takes only OAuth with a client obtained at
connect time (dynamic client registration, CIMD) cannot be connected yet —
planned in Appmixer-ai/appmixer-core#5249; stop and note it on the issue.

**Before writing an AI Agent for an LLM connector, read `18-ai-agents.md`.** All
agents share one contract: `model`, `instructions`, `prompt`, `threadId`, `fileId`,
`storeId` on the `in` port, ports `out` and `tools` only — every tool (component,
chain, `Tool Start`, MCP server) goes on `tools` — and the shared `tool.js` /
`toolChain.js` / `mcp.js` copied unchanged from `ai/mistral` (in the
appmixer-connectors repo). Do not add a separate
`tool` or `mcp` port.

## Pipeline Overview

```
Step 1: BUILD      → Requirements → research the API → scaffold + components  (this skill)
Step 2: REVIEW     → Audit against standards, fix findings              [review-connector]
Step 3a: TEST CLI  → gate: local login (make the case, prepare the command, ask)
                     → component test loop → finalize                   [test-connector]
Step 3b: VERIFY    → author artifacts/verify.json (this skill) → run     [test-connector]
Step 3c: TEST E2E  → generate flows (this skill) → upload + run          [test-connector]
Step 4: PUBLISH    → Lint, bundle bump, pack & publish via the appmixer CLI
```

Step 3b: authoring `artifacts/verify.json` (fixture recipes + enum round-trip
specs) is this skill's job — see `references/15-live-verification.md` for the
format and rules (account-agnostic recipes, mandatory round-trip cleanup);
running `appmixer connector verify` belongs to `test-connector`.

Step 3c: flow *generation* is this skill's job
(`references/11-e2e-flow-generation.md`); uploading and running the flows on a
live instance belongs to `test-connector` (its `references/12-e2e-upload.md`
and `13-e2e-run.md`). All E2E tooling ships with the appmixer CLI
(`appmixer e2e import|run|list|results|export|validate|rm`).

Progress is tracked in
`src/<vendor>/<connector>/artifacts/ai-artifacts/pipeline-state.json` —
read it to know where to resume if the pipeline was interrupted.

---

## Step 1: Build

### 1a. Requirements

Collect everything needed directly from the user and the service's public docs —
there is no external ticket to fetch. Ask for whatever is missing:

- **Connector name** — lowercase, alphanumeric (e.g. `pipedrive`). Ask if ambiguous.
- **Vendor** — the namespace directory under `src/` the connector belongs to
  (component names become `<vendor>.<connector>.<module>.<Component>`).
  Determine it in this order: (1) the user named it explicitly; (2) the cwd is
  inside `src/<vendor>/` — use that; (3) the workspace has exactly one vendor
  dir — use it; (4) otherwise ask the user (default suggestion: `appmixer`).
  Workspaces can hold several vendors side by side — never assume `appmixer`
  when other vendor dirs exist.
- **API docs URL** — the service's API reference (or an OpenAPI/Swagger spec).
- **Auth type** — derivable from the docs if not stated. Prefer OAuth 2.0: if
  the vendor's OAuth is multi-tenant (one OAuth app serves every customer
  account), it is the choice even when API keys exist. Use an API key or another
  non-OAuth method only when the vendor has no OAuth or its OAuth needs an app
  per customer account or instance. See "Choosing the Auth Type" in
  `02-authentication.md`.
- **Component list** — which actions/triggers to build. If the user doesn't have
  one, propose a sensible set from the API docs (CRUD on the core entities +
  the most useful triggers) and confirm it before generating.

**Abort if the connector already exists** —
check `src/<vendor>/<connector>/service.json`. If it exists and the
user wants more components, use the "Adding New Components" flow below instead.

### 1b. Load the design rules

Read this skill's `references/` — at minimum: `01-connectors.md`,
`02-authentication.md`, `04-components.md`, `06-component-behavior.md`,
`07-component-types.md`, `08-best-practices.md`. These are the canonical
conventions everything below must follow. Use the complete example files in
`references/examples/` as scaffolding templates.

When a reference implementation helps (auth pattern, pagination, dynamic
sources), browse real connectors at
https://github.com/appmixer-ai/appmixer-connectors (`src/appmixer/<connector>/`).

### 1c. Research the API

Read the API documentation. For each component from 1a, identify: endpoint,
method, required/optional parameters, response shape, auth mechanism, and rate
limits. If the docs link to an OpenAPI/Swagger spec, read the relevant paths
from it.

Note the URLs as you go: the API reference, the auth page, the changelog or
release notes, the machine-readable spec. They go into
`artifacts/api-sources.json` in 1d.

### 1d. Scaffold core files

Under `src/<vendor>/<connector>/`:

1. **service.json** — name `<vendor>.<connector>`, label from the requirements,
   category `"applications"`, version `"1.0.0"`.
2. **bundle.json** — same name, version `"1.0.0"`,
   `changelog: { "1.0.0": ["Initial release."] }`.
3. **auth.js** — matching the auth type (see `02-authentication.md`).
4. **quota.js** — rate limits from the docs, or sensible defaults.
5. **artifacts/api-sources.json** — where the vendor documents the API (see
   `01-connectors.md`, "artifacts/api-sources.json"): `apiReference` is required;
   `changelog` and `openApi` are `null` only after you looked for them. Only URLs
   you opened.

### 1e. Generate components

For each component, under `src/<vendor>/<connector>/core/<ComponentName>/`:

1. **component.json** — proper inPorts, outPorts (typed schema with `example` on
   every leaf property), auth, quota, icon.
2. **<ComponentName>.js** — a working implementation using `context.httpRequest`
   based on the API documentation.

Rules:
- Follow Appmixer conventions strictly (component types table: Get/Find/
  Create/Update/Delete/Trigger semantics per `07-component-types.md`). Do not
  generate public List components: offer a Find with the API's filters, and
  add a `List…` component only as a `"private": true` dropdown source.
- Keep HTTP client, auth handling, and output conventions consistent across all
  generated components.
- Every component referenced as a dropdown `source.url` (dynamic inspector
  source) MUST follow the four dynamic-source rules in `07-component-types.md`
  ("Dynamic Source Calls"): `text` input type (never `select`), optional
  dependency inputs, error suppression, and a **cached** fetch
  (`context.staticCache` + `context.lock`, TTL `context.config.listCacheTTL`,
  default 120 s). The designer fires these calls in concurrent bursts on every
  inspector open — uncached sources trip API rate limits (429). For heavily
  rate-limited APIs, cache unconditionally in `receive()` (see the Xero
  `withCache` variant in `07-component-types.md`).
- Every connector gets a `MakeApiCall` component ("MakeApiCall (Arbitrary
  Authorized Call)" in `07-component-types.md`). Its component.json layout is
  enforced by the `makeapicall-standards` validator — copy the example and let
  the validator judge it. The behavior MUST pin the origin with a
  `resolveApiUrl()`-style check (it attaches the account's credential to the
  URL it is given) — string concatenation or `startsWith` is not enough. Base
  URL, auth header and version headers come from the connector's `lib.js`.
- `multiselect` inputs are normalized through `lib.normalizeMultiselectInput()`
  ("Multiselect Inputs" in `08-best-practices.md`); the value may arrive as
  a comma-separated string from a variable.
- Do NOT create `package.json` unless the connector genuinely needs npm dependencies.
- Where a rule asks for a test (an auth field that becomes part of the request
  host, plugin tenant isolation, a polling trigger's paging, an AI Agent), write
  it as a unit test in `artifacts/test/` — `09-testing.md`, "Unit Tests".
- **Every trigger gets a `test(context)` method** so Flow Test Mode can emit one
  realistic item — follow `references/10-trigger-test-method.md` (thin wrapper
  over the shared request+mapping path, read-only, no state writes, throw when
  no real example exists). Also use it when a user asks to add/retrofit
  `test()` on existing triggers.

### 1f. Summary

Report what was created (files, component count, auth type and why), then continue with
Step 2.

---

## Step 2: Review

Follow the `review-connector` skill — a read-only audit of every generated
component against the standards in `references/` (component.json contract,
behavior patterns, dynamic-source rules, trigger `test()` rules). Fix every
`error` finding that a rule in `references/` backs by editing the component files
directly; a finding that contradicts a rule or cites none is not applied (see
"Applying a Review Finding" in `references/16-agent-instructions.md`). Use
judgement on warnings. Re-run the review after fixes until clean.

---

## The gate into Step 3: one local login — make the case, prepare the command, then ask

Everything up to here is static. The connector has been generated and reviewed
against rules, but **nothing has run against the service yet**. The gate into
Step 3 is one browser login, `appmixer test auth login`, and it unlocks the
whole local test chain:

- **`appmixer test component`** (Step 3a) — every component executes locally
  against the real API with real inputs; the CLI injects the stored auth.
- **`appmixer connector verify`** (Step 3b) — declared output schemas checked
  against live payloads, select labels round-tripped against the service, and
  `--record` saves sanitized samples so CI re-checks conformance offline from
  then on.
- **E2E flows** (Step 3c) need a bound account on the instance anyway; the local
  login is where the test credentials get sorted out first.

Without it the connector ships on static validation alone — and real defects
have shipped with every static gate green: a field Create accepted that the
schema never declared, select labels inverted against the service
(`references/15-live-verification.md`). A connector that skipped this gate is
generated, not tested.

So never ask a bare "shall I run tests?". **Make the case and hand the user a
ready command:**

1. **Prepare the exact login command from `auth.js`** — follow "Prepare the
   login command" in `test-connector` Step 0 (auth type → command, the fields
   or the OAuth app the user needs to have ready). Never guess the flags.
2. **Say what the login buys and what the user will do**, in one message —
   shape it like:

   > "The connector is generated and reviewed, but nothing has been run against
   > <service> yet. If you log in now, I can test every component against the
   > real API, verify the output schemas against live payloads and record
   > samples for CI — a much better tested connector. I've prepared the command:
   > ```
   > appmixer test auth login src/<vendor>/<connector>/auth.js
   > ```
   > It opens a browser where you enter <the fields from auth.js>. Shall I run
   > it?"

3. **Run it only after a yes** — the login is the user's action, and the tests
   behind it make real API calls (`verify --write` creates records) and take a
   while. Wait for the command to exit, then re-run the Step 0 presence check.

The yes at this gate covers the test plan (CLI-2) and the component loop
(CLI-3) — do not re-ask per component; report progress instead. Ask again only
for the CLI-4 decisions and before `connector verify --write`.

**If the user declines**, record `"localTests": "skipped-by-user"` in
`pipeline-state.json`, continue with Step 3c / Step 4, and say plainly in the
final summary that the connector was **not run against the real API**. Never
present a connector that skipped this gate as tested.

---

## Step 3a: Test CLI

### CLI-1. Auth (REQUIRED — human step)

Run the login command prepared at the gate above (after the user's yes):
`appmixer test auth login src/<vendor>/<connector>/auth.js`, with
`-c <clientId> -s <clientSecret>` for OAuth 2.0 (`-o scope1,scope2` only to
*extend* the scope `auth.js` declares). The command opens a browser where the
user enters the API key fields or completes the OAuth consent — wait for them
to finish.

**`~/.config/configstore/appmixer.json` is the developer's live CLI session — leave it
alone.** Never write, patch or delete keys in it: not to fix a failing command, not
temporarily, not with a backup. Hand-written entries miss keys the CLI stores (e.g.
`authFilePath`), and whatever you leave behind is what the developer's next `appmixer`
command runs against. Never read a credential *value* out of it either — not into a shell
variable, a command line or a script; the `test-connector` Step 0 presence check (key
names only) is the sanctioned read. When a command cannot resolve credentials on its own,
pass them explicitly (`connector verify --auth <file>`, see `15-live-verification.md`)
rather than editing the store.

### CLI-2. Test plan

Covered by the yes at the gate. Follow Step 0a of the `test-connector` skill —
read the connector's component definitions and write an ordered
`test-plan.json` directly (no sub-agent).

### CLI-3. Test + fix loop

Covered by the yes at the gate — report progress per component instead of
re-asking.

For each component in the test plan, test sequentially (port 2300 conflict if
parallel) by following the `test-connector` skill (drives `appmixer test component`).

On failure → fix the component (edit `component.json` / behavior directly) → re-test. Max 3 iterations per component.

After 3 failures → report to user: skip or investigate manually.

### CLI-4. Finalize

Ask user about consistently failing components: remove or keep?

---

## Step 3b: Author the live-verification spec

Write `src/<vendor>/<connector>/artifacts/verify.json` following
`references/15-live-verification.md`:

1. **Fixtures** — a recipe per ID the read checks need, resolved from the
   connector's own List/Find components (`{ "from": "ListBusinesses", "path": "id" }`).
   Never concrete IDs: the file must work on any tenant.
2. **Read cases** — every List/Find/Get component, wiring fixture placeholders
   into required inputs.
3. **Round-trip specs** — one per `select` input whose stored value the service
   echoes back (`valueField`, ideally `labelField` too — the label comparison is
   what catches inverted label/value maps). Each spec MUST define a `cleanup`
   through the connector's own components (`MakeApiCall` when there is no
   delete action).

Running verify (read-only, `--write` round-trips, `--record` samples,
`--offline`) belongs to the `test-connector` skill, after the component loop
passes and before the E2E flows.

---

## Step 3c: Test E2E

Generate E2E test flows into `src/<vendor>/<connector>/artifacts/test-flows/`
following `references/11-e2e-flow-generation.md` (coverage rules, template,
validator loop). Then hand off to the `test-connector` skill, which publishes
the connector, imports the flows (`appmixer e2e import`) and runs them on a
live instance (`appmixer e2e run` — its `references/12-e2e-upload.md` and
`13-e2e-run.md`). Skip this step if the user
has no live instance — continue with Step 4.

That hand-off is the connector's first publish: run Step 4's validator + lint
before it, and for a connector that existed before, bump `bundle.json` first.

Optionally ship 1–2 presentable demo flows in `artifacts/demo-flows/`
(`references/17-demo-flows.md` — conventions and the schema-variable rule).

---

## Step 4: Publish

Run after Step 3a is complete (component list final).

1. **Validator + lint** — catch errors early. The connector validators ship
   with the appmixer CLI, so the validator runs in **every** workspace:
   ```bash
   # from the workspace root
   appmixer connector validate <connector>
   ```
   A workspace may wrap that command to add rules of its own — the
   appmixer-connectors repo does (`node scripts/validate.js --connector
   <connector>`, same flags otherwise). Use the wrapper when there is one.

   Lint is **optional and workspace-provided**: run it only when the workspace
   ships an eslint config (appmixer-connectors does); a bare customer workspace
   has none and that is fine.
   ```bash
   npm install   # only needed once
   ./node_modules/.bin/eslint src/<vendor>/<connector>/ --ext .js
   ```
   Fix every validator failure before proceeding (warnings: use judgement). Common
   lint issues: trailing spaces, `max-len` (120 char limit), extra blank lines.
   When the connector existed before this change, failures in files you did not
   touch are pre-existing debt. Handle them with the **Connector debt check**
   below, not silently.

2. **Publish** — follow the Publish & Version Control Rules below (bundle bump → pack →
   publish via the appmixer CLI).

---

## Adding New Components to an Existing Connector

When a connector already exists and you only need to add one or more new components (not rebuild from scratch), use a shorter flow:

0. **Connector debt check** (below). Run it *before* you start, so the user
   decides the scope while it is still cheap to change.
1. **Research (optional)** — if the API endpoint is unknown, check the API docs.
   If the connector has no `artifacts/api-sources.json`, create it from the docs
   you read; if it has one, update `checkedAt` and anything that changed.
2. **Scaffold the new component(s)** using the existing connector structure as a
   reference:
   - Copy a similar existing component directory. The copy inherits its
     source's defects: if the debt check listed findings for that component,
     do not carry them into the new one.
   - Update `component.json`, `component.js`, and any output/transform files to match the new endpoint
   - A new component that has a sibling for the same resource (Get next to
     Find/List) returns the **same** item schema: same fields, same titles.
     If the current rules make the new one differ from a legacy sibling, the
     sibling is debt. Say so in the debt report instead of shipping two
     shapes.
3. **Test + Fix** (same as Step 3a) — auth is usually already set up. Follow
   the `test-connector` skill to test only the new components. Max 3 iterations.
4. **Publish** — lint, run the validator again, bump, publish — same
   as Step 4 and the Publish & Version Control Rules below.

---

## Fixing a Bug in an Existing Component

A bug fix is not a rebuild: none of Steps 1–3 apply as written. Read
`references/16-agent-instructions.md` first and follow its three rules:

1. **Measure the cause before you write it down.** Reproduce the bug against
   the live API (`appmixer test component`, following `test-connector`) or read
   it out of the flow logs. The cause in your report and in the changelog is an
   observation, not a guess.
2. **Keep the fix inside the existing structure and as small as the bug
   needs.** No refactoring, no new capability, no handling of states you have
   not seen. Report further improvements separately and let the user decide.
3. **One regression test that fails on the old code**, plus a test of the
   behaviour that must stay — in `artifacts/test/` (`09-testing.md`, "Unit
   Tests"). Not a suite.

Around the fix: run the **Connector debt check** (below) before you start,
re-test the fixed component, then bump `bundle.json` (patch) and publish per
the Publish & Version Control Rules.

---

## Connector debt check

Whenever you change a connector that existed before: adding components, fixing
a bug, continuing a build.

`connector validate --changed` reports only *new* failures in the files you
changed, so a change can pass it while the rest of the connector is out of
standard. Validators are there to make connectors better, not only to stop
regressions, so look at the whole connector:

```bash
appmixer connector validate <connector>   # whole connector, strict, prints every failure
appmixer connector validate --changed     # your change only, must be clean
```

(With a workspace wrapper, the same two runs are `node scripts/validate.js
--connector <connector>` and `node scripts/validate.js --changed`.) `--changed`
compares with a git base ref, `dev` by default: pass `--base <ref>` when the
workspace's main line has another name, and skip the `--changed` run when the
workspace is not a git repository.

Read the full output (no `tail`, no `grep` for your own files). Sort each
failure into one of two groups:

- **Yours.** The failure is in a file you created or changed, or a new file
  copied the problem from another one. Fix it. This is not debt.
- **Pre-existing.** Everything else in the connector. Do not fix it on your
  own initiative, and do not skip it silently either. Report it and let the
  user decide.

The report to the user, before you finish the change:

- the count per rule, with the affected components
- one line per rule saying what the failure means for users of the connector
- which fixes are mechanical and which need API knowledge, a live check or a
  breaking change (renamed inputs or ports, new OAuth scopes)
- **blind spots first.** Some failures switch other checks off.
  `dynamic-outport-item-schema` (no `ITEM_SCHEMA` export) means
  `outport-nested-title-prefix` and `output-port-examples` never look at that
  output. Its schema is effectively unvalidated, and whatever you copy from it
  goes unchecked as well.

Then ask one question: **fix it in this change, in a separate one, or leave it?**
Record the answer in `pipeline-state.json` (`"validatorDebt": {"found": <n>,
"decision": "fixed" | "separate-pr" | "left"}`) and put one line in your final
report. When the answer is "fix", re-run both commands and state the
before/after counts. When a debt fix changes a schema, prove it changed
nothing except what you meant to change, for example by diffing old and new
with titles stripped.

---

## How the skills execute

No skill spawns a sub-agent or runs bundled scripts — every skill is pure
instructions you follow directly with your own tools (build-connector,
test-connector, review-connector), driving
the `appmixer` CLI where needed.

---

## Publish & Version Control Rules

**Version control** (only when the workspace uses one — the skills do not
assume any particular tool or hosting):

- **Follow the workspace's own conventions** for where changes go (branches,
  commit messages, review). When they are not evident, ask the user.
- **Never share changes without the user's go** — no push, upload or opened
  review request until the user confirmed where it goes. Once confirmed for the
  session, later updates to the same place may proceed without re-asking.
- **Never rewrite history others may have** (no force-push, no rewriting a
  shared branch) and never write to a protected or release line directly.

After every meaningful change (component created, refactored, fixed):

1. **Save** the change the way the workspace does (with version control: a
   commit with a descriptive message).

2. **Publish** to the Appmixer instance via the appmixer CLI (run from the
   workspace root; ask the user for the instance URL/login if the CLI is not
   configured yet):
   ```bash
   appmixer url <api-url>
   appmixer login <username>
   cd src/<vendor> && appmixer pack <connector>
   appmixer publish <vendor>.<connector>.zip
   ```
   Publish the whole module (not individual components) when there's a service dependency.

3. **Share** the changes (push, upload, review request) only as the user
   confirmed — see Version control above.

### Always bump bundle.json before publishing
- **Patch** (`x.x.+1`) — bug fixes, no new inputs/outputs
- **Minor** (`x.+1.0`) — new features, new properties supported, behaviour changes
- **Major** (`+1.0.0`) — breaking changes
- Add a changelog entry describing what changed — do this **before** `appmixer pack && appmixer publish`

---

## Parallel execution

- **Step 1 (build):** Single run, one long job
- **Step 3a (test/fix):** Sequential — port 2300 conflict if parallel
- **Step 3a (fix-only, no test run):** Can parallelize 3–5 at a time (no port conflict)
