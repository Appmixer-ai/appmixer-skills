# E2E Test Flows

Generate E2E test flow JSON files for a connector's components. **You (the agent)
write the flows directly** — there is no separate sub-agent. After writing them
you run a deterministic validator and fix anything it flags, looping until clean.

> **Tooling:** the validator ships with the
> `appmixer` CLI (`npm i -g appmixer`, version **>= 2.6.0** — the version-gate
> snippet is in `12-e2e-upload.md` Prerequisites; quick probe:
> `appmixer e2e validate --help`). No other setup is needed.

## How it works

1. **Pick the components** to cover (one scenario per flow — the CRUD chain of one
   entity, a List/Find pair, one trigger with its provoke; default: all testable
   components of the connector).
2. **Read the canonical template**
   [`examples/e2e-test-flow.json`](examples/e2e-test-flow.json)
   (shipped next to this document) — copy its structure (OnStart →
   component-under-test → Assert → AfterAll → cleanup → ProcessE2EResults).
   It is a complete, working example.

   ⚠️ **The template is the ONLY structural source of truth. Do NOT copy patterns
   from other connectors' existing test flows** — many pre-date the current
   rules and still contain deprecated shapes, most notoriously
   `appmixer.utils.test.BeforeAll` (forbidden — the `no-beforeall` validator
   rejects it) and components without `errorHandling`. If a flow you are looking
   at disagrees with the template, the template wins.
3. **Read each component's `component.json`** under
   `src/<vendor>/<connector>/...` (`<vendor>` = the namespace dir under `src/`;
   `appmixer` is only the default) to get the REAL input
   schema and output port name(s) — do not guess them.
4. **Write** each flow to
   `src/<vendor>/<connector>/artifacts/test-flows/test-flow-<name>.json`.
5. **Validate**:
   ```bash
   appmixer e2e validate src/<vendor>/<connector>/artifacts/test-flows
   ```
   Fix every reported failure and re-run until it prints `Validation passed`.
   Warnings are informational (improve them when easy, but they don't block).
   (`--ruleset basic` limits the run to the generic flow rules; server-side
   validation of a live flow is `appmixer flow validate <flowId>`.
   `--connectors-dir <dir>` points the coverage rules at the workspace when
   running from elsewhere.)

## Critical rules (the validator enforces these)

0. **Every component MUST carry fail-fast error handling** —
   `"errorHandling": { "autoRetry": false, "onError": "stopFlow" }` on every
   component in the flow (the template already does this). **Why it matters:**
   without it the engine silently auto-retries a failing component with backoff
   while the flow keeps "running" — failures surface late and
   non-deterministically. With it, the first component error stops the flow
   immediately: the run has a clear terminal state, logs carry the single real
   error, and the runner detects the failure in seconds. Enforced by
   `error-handling`.

0b. **Component ids MUST be unique UUIDs** — every key under `flow` (and every
   reference to it in `source.in`, `config.transform.in`, and `$.<id>.<port>`
   variable paths) must be a freshly generated UUID (`crypto.randomUUID()`), NOT
   a readable slug like `create-project` / `get-project`. The template already
   does this. **Why it matters:** the engine resolves a component's OAuth scopes
   via a GLOBAL `findByComponentId(userId, componentId)` lookup that ignores the
   flow id; readable ids are reused across every flow, so connecting an account
   binds to the wrong flow and requests only the base scope → the provider
   rejects auth ("no supported scopes"). Enforced by `component-id-uuid`.

0c. **Key `source` and `config.transform` by the component's REAL inPort name** —
   read it from the component.json `inPorts` of the component you are wiring INTO.
   It is `in` for most components, but NOT all (salesforce CreateLead/UpdateLead →
   `lead`, CreateContact/UpdateContact → `contact`). **Why it matters:** a wrong
   key uploads fine and even passes the variables check, but the engine rejects
   flow START with an opaque 400 "Malformed transformation" that names no
   component. Enforced by `inport-key-match`.

0d. **Don't invent `config.properties.account`** in newly generated flows —
   binding happens at import time (`appmixer e2e import`, optionally
   `--account <accountId>`). Flows exported from a live instance
   (`appmixer e2e export`) DO carry that instance's account IDs — leave them
   in place; the import ignores IDs that don't exist on the target instance and
   rebinds a live account instead.

1. **Flow name starts with `E2E `** and is descriptive.
2. **Required components present**: `OnStart`, `AfterAll`, `ProcessE2EResults`
   (wired per the template).
3. **NEVER assert on Raw Output** — `$.comp-id.out` / `$.comp-id.channels` always
   contains something, so the assertion is meaningless. Assert a SPECIFIC field,
   e.g. `$.comp-id.out.id`.
4. **Use the REAL output port name** — it is not always `out` (e.g. Slack
   `ListChannels` uses `channels`, `utils.files.SaveFile` uses `file`). Read
   `outPorts[*].name` in `component.json`. A link to a non-existent port uploads
   and starts fine but the listener NEVER receives a message — the flow stalls
   with zero errors until AfterAll times out. Enforced by `outport-exists`
   (both links and `$.id.port.…` variable paths).
5. **List/outputType components need a single-item `outputType`** in the flow
   transform so the component emits one item and individual fields like
   `$.comp-id.out.id` are accessible — assert on those fields **directly** (do NOT
   route through SetVariable/CodeBlock). **Read the component's
   `inspector.inputs.outputType.options` and use a value that is actually
   declared there** — connectors differ (`first` vs `object` = "one item at a
   time"); a value the runtime happens to accept but the inspector doesn't
   declare renders as a validation error in the designer. The validator allows
   `$.comp.out.field` precisely when the flow sets a single-item outputType.
   Note: with `first` an empty result throws CancelError; with per-record modes
   (`object` microsoft-style, `item` xero-style) an empty result emits NOTHING
   (flow stalls until AfterAll timeout) — filter for data you created in the
   same flow so the result is never empty.
5b. **Connectors without `first` (e.g. xero: `item`/`items`/`file`)** — prefer the
   array mode (`items`/`array`) for components under test and assert the wrapper
   field notEmpty (`$.comp.<port>.items` / `.result` for `array`): it always
   emits, so an empty result fails LOUDLY in the Assert instead of hanging
   AfterAll.
5c. **Per-record modes must NOT feed the middle of a chain** — `item`/`object`
   emit one message PER RECORD, so every downstream component re-executes once
   per record (real case: ListTenants in `item` mode on an account with two
   Xero organisations ran the entire pipeline twice, in both orgs). Mid-chain,
   use `items`/`array` (single message) and extract the first record on the
   consumer with a `g_jsonPath "$[0].<field>"` modifier. Enforced by
   `outputtype-fanout`.
6. **Assert variable paths must resolve to a scalar** (string/number/boolean) —
   never an object or array; use `g_jsonPath` / `g_first` to extract a leaf.
6b. **Never reference deeper than the sender's STATIC outPort contract** —
   `$.x.out.body.opportunityid` resolves at RUNTIME (the flow even passes),
   but if the sender declares only `statusCode`/`headers`/`body`
   (MakeApiCall), the designer's variable picker cannot offer the deep path
   and renders a red invalid-variable chip. Reference the deepest DECLARED path
   and extract the leaf with a modifier:
   `"variable": "$.x.out.body", "functions": [{ "name": "g_jsonPath",
   "params": [{ "value": "$.opportunityid" }] }]` (note: `params`, not `args`).
   Older MakeApiCall components name these fields differently (`status`,
   `response`): read the sender's `outPorts` in its `component.json`, as for
   any other component.
   Dynamic outPorts (options generated by a live `source` call, e.g. entity
   triggers) DO offer leaf fields — reference those directly. Enforced by
   `static-outport-deep-path`.
7. **Input fields** should use realistic values that satisfy the component's
   `inPorts[0].schema` (required fields set, no generic placeholders).
8. **No numeric array indexing** in variable paths (`$.x.out.items.0.id` does NOT
   resolve) — use a modifier (`g_jsonPath "$[0].field"`, `g_first`, `g_last`).
9. **Bind every modifier in `lambda`** — a field that defines `modifiers` must have
   a non-empty lambda value (`{{{var-id}}}`); Assert clause `field` must not be
   empty. An empty binding silently ignores the modifier.
9b. **String-typed inputs take STRINGS — and key-value inputs take what the
   Designer writes** — key-value inspector inputs (MakeApiCall `headers`/
   `parameters`) declare `"type": "string"` in the schema, and the Designer
   stores them as the **JSON string of an object**, one property per row
   (`JSON.stringify(entriesObject)` in appmixer-fe
   `inspector-field-input-key-value.vue`). Write exactly that:
   `"headers": "{\"Prefer\": \"return=representation\"}"`. A raw array
   (`"headers": [{ "key": "Prefer", … }]`) fails the designer's schema validation
   with a red "must be string" chip, and the JSON string of an array
   (`"[{\"key\": \"Prefer\", …}]"`) is a shape the Designer never produces: a
   flow written that way tests something no user sends. Real case: until 2026-10
   nearly every MakeApiCall parsed only `{key, value}` arrays and silently
   dropped the headers and query parameters users set in the Designer, while
   the E2E flows — written with array strings — kept passing. Make the flow prove the values arrive: assert on
   something the header or parameter changes (an `Accept` that switches the
   response format, a filter that changes the first item), not just on a 200.
   Enforced (string type) by `lambda-string-schema`.
10. **Assert assertions** are only `equal`, `notEmpty`, `regex`. Write `expected`
    as a **string, for booleans too**: `"expected": "true"`, never `true`. Assert
    turns a boolean `field` into `"true"` / `"false"` before it compares, so a JSON
    boolean in `expected` never matches and the flow fails on a correct value.
11. **Prefer modifiers over CodeBlock** (g_jsonPath/g_first/g_now+g_addTimeSpan/…);
    CodeBlock is a last resort.
12. **No hardcoded dates** — compute with `g_now` + `g_addTimeSpan` (determinism).
    `g_now` is evaluated again in **every step** that uses it, so two steps get two
    different values. A value a later step must match (a unique name, an alias, a
    date to filter by) comes from one place: `$.<onStart>.out.started`, or the
    output of the step that created the record.
13. **Clean up what you create** — a flow that Creates a resource should Delete it.
14. **Layout flows as a left→right staircase** — grid minimums **MIN_DX = 208**
    (horizontal gap between components) and **MIN_DY = 128** (vertical). Pattern: a
    tested component and **its** Assert share the same **y**; the Assert sits at the
    component's **x + MIN_DX**. The next tested component steps down to **y + MIN_DY**
    (and right), so each component→Assert pair gets its own row. OnStart/SetVariable
    lead in on the first row; AfterAll → cleanup (Delete) → ProcessE2EResults follow
    to the right after the last Assert. Connected components either share a row
    (Δy = 0) or are ≥ MIN_DY apart; never backward/overlapping edges. Enforced
    (as warnings) by `layout`.
15. **Cover every component** — each public connector **action** should appear in at
    least one flow. `component-coverage` excludes `trigger: true` and
    `"private": true` components, so it only flags uncovered public **actions** —
    but triggers CAN and SHOULD be E2E-covered too, using the provoke pattern below.
    A private component (a dynamic-input source) must NOT be a flow node at all
    (`no-private-component-node`); unit-test it instead.
16. **Never verify a Create via full-text search** — search endpoints
    (`searchTerm`-style inputs) read an eventually-consistent index: a record
    created a second earlier is deterministically missing (and archived/deleted
    records are often excluded by default). Verify with Get-by-ID or a
    consistent list filter (`where Name=="…"` + `includeArchived` in Xero).
    Most list endpoints read the primary store, but **not all**: Hunter's
    `GET /leads` misses a lead created a second earlier. When the flow has to run a
    Find on a record it just created and the docs do not promise consistency, put a
    `Wait` of `1m` between the Create and the Find.
17. **Unique names per run where the API enforces uniqueness** — contact names,
    option/category names etc. reject duplicates. Either make the name unique
    per run (append `{{{mod}}}` bound to `$.<onStart>.out.started`, or
    `g_now` when no later step needs the same name, see rule 12) or create+archive/delete in the same flow so
    the name is reusable. NEVER create per-run instances of org-capped
    resources (e.g. Xero allows max 2 active tracking categories per org) —
    reuse an existing one via `items[0]` instead.
18. **Trigger flows (provoke pattern)** — the trigger sits **sourceless** in the
    flow next to the normal OnStart chain; an action in the same flow provokes the
    event it listens for:
    - webhook trigger: `OnStart → SetVariable → Wait 1m → Create/Update/Delete
      (provokes) …` + `Trigger → Assert → cleanup` — the Wait lets the provider-side
      subscription propagate before provoking; the trigger's subscription itself is
      created during flow start, before OnStart fires.
    - polling trigger (e.g. event-start): create data the first poll will match
      (an ongoing/imminent item) — no Wait needed.
    - **baseline-and-dedupe polling trigger** (`tick()` records the current item
      set on its first poll and only emits items that appear LATER): the provoke
      MUST run after that first tick, so keep the `Wait 1m` before the
      provoking action — a cart/record created at flow start lands in the
      baseline and is never emitted (prestashop AbandonedCart).
    - Webhook notifications can take **minutes** to arrive (MS Graph: ~5 measured)
      — set the AfterAll `timeout` to 420 and expect the runner to wait, not fail.
    - Cleanup should consume the TRIGGER's output (`$.trigger.out.id`) — it then
      doubles as the assertion that the trigger fired.
    - **No native action component for the provoke?** Use the connector's
      `MakeApiCall` in the provoke lane. Extract values from its response with
      `$.<makeApiCallId>.out.body` + a `g_jsonPath` modifier (its out port is
      `{statusCode, headers, body}` — see rule 6b; deep paths like
      `.out.body.order.id` are designer-invalid). Chain as many calls as the
      provoke needs (create → lookup → mutate), each step reading ids from the
      previous step's `body`.
    - **Transition-fired webhooks**: many events fire on a STATE TRANSITION, not
      on a state (orders/paid, fulfilled, closed…). The provoke must create the
      entity in a NON-target state and then explicitly transition it — and watch
      for API defaults that silently pre-satisfy the target state (Shopify:
      API-created orders default to `financial_status: paid` even when omitted,
      so orders/paid never fires unless you create with `pending` and then POST
      a `sale` transaction). If a created-as-X entity doesn't fire "X" events,
      that's why.
    - **An event a person normally causes is often provokable from the flow
      anyway** — "via API" means any API the flow can reach, not only this vendor's.
      Email opens, clicks and replies of a sequence/campaign tool: send to a mailbox
      the test account owns (Gmail plus-address), read it with Gmail `FindEmails`,
      fetch the tracking pixel or link from the flow with `utils.http.Get`
      (→ opened/clicked), answer with Gmail `ReplyToEmail` (→ replied). Example:
      hunter `test-flow-sequence-email-triggers.json`. Look for such a path before
      you mark a flow manual.
    - **One-time instance setup is not "manual"**: a subscription made once on the
      vendor's developer portal, a webhook secret in the connector's config, an
      account that must exist. The flow still provokes the event by itself once that
      is in place — leave it unmarked, and name the setup in your report (Not
      verified / what a person sets up once), like connecting an account.
    - **Event not provokable via API at all** (real storefront/UI action:
      checkout sessions, customer-portal steps)? Still generate the flow —
      trigger lane + `OnStart → Wait` (validators require OnStart) — and add a
      sticky note (top-level `notes`, rule 19) with numbered manual steps to
      fire the event, plus a longer AfterAll `timeout` (600) so a human has time to click
      through. The flow then serves as a repeatable manual verification harness.
      Mark it with `"customFields": { "manual": "<one line: what the person does, and why the
      API cannot>" }` next to `name`. Unattended runs (the pipeline's Testing stage) skip a
      flow with the marker instead of waiting for its timeout, and `appmixer e2e coverage`
      reports it as manual. Put the marker in `customFields`, not at the top level: the flow
      API rejects an unknown top-level key with 400. Example: cliniko
      `test-flow-newinvoice-trigger.json` (the Cliniko API cannot create invoices). Before you
      reach for it, check that the event really cannot be provoked: a manual flow proves
      nothing in CI, and a changed trigger covered only by a manual flow stops the
      pipeline's Testing stage for a person (run the flow by hand, or descope the
      trigger). When you do mark it, give the trigger a `test()` (10-trigger-test-method.md)
      and unit-test its decision logic (`receive()` checks, `tick()` baseline/dedupe), and
      say in your report which part only the manual run can prove.
    - **The vendor fires the event on its own schedule** (Google processing a sitemap,
      nightly recalculations — delays of hours or unknown)? Provoke what you can (submit
      the sitemap) and mark the flow manual with that reason; the same `test()` and unit
      tests apply.
    - **Verify the trigger's topic fires at all** before writing the flow: a
      generic "updated" topic can be dead for the whole real journey (per-step
      topics fire instead). Probe the topic with a direct API call first — a
      wrong topic produces a flow that registers fine and times out forever.

19. **Document data assumptions with a designer sticky note** — a flow that
    assumes tenant data (a hardcoded entity ID that must exist), provokes its
    own data (state transitions, seeded records), or carries a timing
    constraint (a Wait that must not be removed) MUST carry a top-level
    `notes` entry explaining the assumption and how to satisfy it on a fresh
    tenant. Anyone opening the flow in the designer sees the warning instead
    of debugging a silent timeout. Shape (markdown `content`):

    ```json
    "notes": {
        "<uuid>": { "x": 64, "y": 32, "width": 672, "height": 224,
                    "content": "## ⚠️ Test data assumption\n\n…what must exist, why, and the setup steps…" }
    }
    ```

    Notes survive `appmixer e2e import`. Real cases: prestashop find-returns
    (self-provoked Refunded state + required POST permission), customer-orders
    (demo customer with orders vs. the GDPR anonymous account).

(Failures 1-10 — including 5c, 6b and 9b — fail validation; 11-19 are warnings
or generation guidance.)

## Adding / changing a rule

The validator suite lives in the appmixer CLI repo (`src/validators/rules/*.js`):
each rule exports `{ name, description, run(ctx) }` and calls `ctx.addFailure` /
`ctx.addWarning`; shared check logic lives in `src/validators/rules/lib/`. Add a
new file there to add a rule — the suite auto-discovers it.

## Next step

Publish the connector and upload the flows per `12-e2e-upload.md` (part of the `test-connector` skill).
