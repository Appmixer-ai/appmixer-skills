# MCP Server Connectors

How to build or rewrite an `appmixer.mcpservers.<module>` connector — an MCP
server that AI agents use through their `tools` port (see `18-ai-agents.md`
for the agent side). Read this before adding a new MCP server or touching the
`lib.js` / auth of an existing one.

## Remote first

**If the vendor runs an official remote MCP server, the connector calls it.**
Do not bundle, port or spawn a local copy of a server the vendor already hosts.

Decide in this order and write the outcome into the change description:

1. **Official remote server** (hosted by the vendor, Streamable HTTP or SSE) →
   use it. This is the default.
2. **Only an official local package** (npm / Docker, stdio) → stdio is allowed,
   under the dependency rules in `19-security-dependency-fixes.md` (Node 18 — a
   bundled `server.js` when the package needs a newer Node).
3. **No vendor server at all** (community package, or no external service) →
   only with a stated reason; prefer an action connector instead.

"Official" means documented on the vendor's own domain or published from the
vendor's own GitHub organisation. A hosted endpoint run by a third party
(Apify, Composio, Smithery, Merge, …) is not official. Check it live as well:
an `initialize` POST to the URL must answer — an unauthenticated `401` with a
`WWW-Authenticate: Bearer resource_metadata=…` header counts as live.

Why: the stdio copies pin a snapshot of the vendor's tools, have to be
re-ported by hand on every vendor change (upstream packages mostly need
Node 20+, tenants run Node 18), carry their own dependency tree and security
advisories, and start one child process per call with the account's
credentials in its environment. Most of them were ports of the reference
servers that `modelcontextprotocol/servers` archived in May 2025.

## Shape

The same three components as every MCP connector — `MCPServer` (what the agent's
`tools` port links to; answers `?action=listTools` / `?action=callTool`),
`ListTools` and `CallTool`. Reference implementation:
`appmixer.mcpservers.chatmcp_server_perplexity_ask` in appmixer-connectors
(appmixer-connectors#1583). Copy its `lib.js`, `MCPServer.js` and `CallTool.js`
and change only the URL, the headers and the vendor name in the messages; the
rest of this section says why each part is there.

```
src/appmixer/mcpservers/<module>/
├── module.json          # label "<Vendor> (MCP Server)", description names the remote URL + vendor docs link
├── bundle.json
├── package.json         # @modelcontextprotocol/sdk + zod only
├── lib.js               # withClient() / mcpCall() against the fixed vendor URL
├── auth.js              # own service appmixer:mcpservers:<module> (see Auth)
├── MCPServer/
├── ListTools/
└── CallTool/
```

No `server.js`, no vendor MCP package, no `pidusage`, no `StdioClientTransport`.

### lib.js

```javascript
'use strict';

const { Client } = require('@modelcontextprotocol/sdk/client/index.js');
const { StreamableHTTPClientTransport } = require('@modelcontextprotocol/sdk/client/streamableHttp.js');

// Fixed vendor endpoint. Never taken from component inputs.
const MCP_URL = 'https://mcp.example.com/mcp';

// How long one MCP request may take. The SDK default is 60 s; slow tools
// (Perplexity's perplexity_research takes 100-170 s) always time out with it.
const REQUEST_TIMEOUT_MS = 5 * 60 * 1000;

const getHeaders = auth => ({ Authorization: `Bearer ${auth.apiKey}` });

// Turn an MCP client error into one the user can act on.
const describeError = (context, err) => {
    // StreamableHTTPError carries the HTTP status as `code`.
    if ([401, 403].includes(err?.code) && /Streamable HTTP error/.test(err.message)) {
        // Retrying cannot fix a rejected credential.
        return new context.CancelError(`Example rejected the API key (HTTP ${err.code}). Reconnect the account. ${err.message}`);
    }
    if (err?.message === 'fetch failed' && err.cause) {
        // Node's fetch hides the network cause (ECONNREFUSED, UND_ERR_SOCKET, …) in err.cause.
        return new Error(`Cannot reach the Example MCP server: ${err.cause.code || err.cause.message}`);
    }
    return err; // timeouts, HTTP 5xx: the engine retries them
};

// Connect, run fn(call) and close, also when connect() or fn fails.
// Several requests (listTools, then callTool) share one connection.
const withClient = async (context, auth, fn) => {

    const client = new Client({ name: `appmixer:${context.flowId}:${context.componentId}`, version: '1.0.0' });
    const transport = new StreamableHTTPClientTransport(new URL(MCP_URL), {
        requestInit: { headers: getHeaders(auth) }
    });
    const call = (method, args = []) => {
        // Request options are the last parameter:
        // callTool(params, resultSchema, options), listTools(params, options).
        const options = { timeout: REQUEST_TIMEOUT_MS };
        return method === 'callTool'
            ? client.callTool(args[0], undefined, options)
            : client[method](args[0], options);
    };

    try {
        await client.connect(transport);
        return await fn(call);
    } catch (err) {
        throw describeError(context, err);
    } finally {
        // Closing aborts every request and stream still open, e.g. one that timed out.
        await client.close();
    }
};

module.exports = {
    withClient,
    mcpCall: (context, auth, method, args) => withClient(context, auth, call => call(method, args))
};
```

- **The URL is a constant.** The account's credential goes only to the vendor's
  origin. The one exception is a vendor with self-managed instances (GitLab):
  the account holds the instance base URL, `lib.js` appends the fixed path, and
  the base is validated in `auth.js` (`https:` only). A URL taken from a
  component input is what the generic `streamable_http_mcp` connector is for —
  never combine a user-supplied URL with a stored credential.
- **Close the client in `finally`**, including when `connect` throws. The SDK's
  timeout only rejects the pending request; the HTTP request or SSE stream
  behind it is aborted by `close()`. Without it, a timed-out call keeps its
  socket open.
- **Pass a request `timeout`** on every call. The SDK default of 60 s is
  shorter than many vendor tools take. Set it from the slowest tool you
  measured, with headroom; 5 minutes fits every server we use.
- **Translate errors in one place** (`describeError`): a 401/403 from the server
  is a `CancelError` (no retries on a dead credential), a `fetch failed` names
  its `cause`. Everything else passes unchanged, so the engine retries
  timeouts and 5xx answers.
- **A stream cut halfway waits for the timeout.** When the server answers with
  SSE and the stream breaks before the result, the SDK does not reject the
  request; it settles at `REQUEST_TIMEOUT_MS`. Known, accepted — do not try to
  detect it from SDK error texts.
- **Streamable HTTP.** Use `SSEClientTransport` only when the vendor offers SSE
  and nothing else.
- **Do not log headers or the transport options** — they hold the credential.
- **Vendor tool filters** (toolset headers such as `X-MCP-Toolsets` or
  `X-Gitlab-Enabled-Mcp-Server-Toolsets`, `?features=` query parameters, a
  read-only path) are exposed as `MCPServer` properties when the full tool list
  is large. An agent pays for every tool definition in its context.

### MCPServer

The agent calls the component's webhook: `POST /flows/<flowId>/components/<id>?action=listTools|callTool`.
**That URL answers without credentials** (Appmixer-ai/appmixer-components#3207)
— anyone who knows the flow and component ID can call it, on the account
owner's bill. Until the engine authenticates it:

- **`callTool` enforces the Tools selection**, not only `listTools`. A tool
  left out of **Tools** is refused before the MCP server is contacted, whoever
  names it.
- **A failed call is answered with status 200 and the reason as text**
  (`Error calling tool: <reason>`). The agent hands the answer to the model as
  the tool result; with an error status the model only sees "Request failed
  with status code 500" and cannot correct itself. It also keeps the engine
  from retrying the webhook message.
- Answer `output` on the `out` port as well, so a flow can act on the call.
- **Give the agent the data, not only the summary.** Some servers put a one-line
  summary in `content[0].text` and the data in `structuredContent` (Lara's
  `translate` answers "Translated 1 segments to cs-CZ" there, the translation
  only in `structuredContent`). Check what your tools return; when the text is
  only a summary, answer the summary, a newline and the `structuredContent`
  JSON on success, in `MCPServer` and on `CallTool`'s `out`.

```javascript
} else if (action === 'callTool') {
    const data = context.messages.webhook?.content?.data;
    const selectedTools = this.getSelectedTools(context); // [] = all tools allowed
    let output;
    try {
        if (!data?.name) throw new Error('the request names no tool.');
        if (selectedTools.length > 0 && !selectedTools.includes(data.name)) {
            throw new Error(`the tool ${data.name} is not enabled on this MCP server. Enabled: ${selectedTools.join(', ')}.`);
        }
        const result = await lib.mcpCall(context, context.auth, 'callTool', [{ name: data.name, arguments: data.arguments }]);
        const text = result?.content?.[0]?.text;
        output = typeof text === 'string' ? text : JSON.stringify(text, null, 2);
    } catch (err) {
        output = 'Error calling tool: ' + err.message;
    }
    await context.response(output, 200, { 'Content-Type': 'text/plain' });
    return context.sendJson({ output }, 'out');
}
```

### CallTool

- **Convert inputs to the tool's types.** The generated inspector gives
  `array`, `object` and `number`/`integer` parameters a text field, so their
  values arrive as strings and the server rejects them ("Expected array,
  received string"). Read the tool's `inputSchema` with `listTools` over the
  **same connection** as the `callTool` (`lib.withClient`), and convert:
  a JSON array (for an array of strings also a comma- or newline-separated
  list), a JSON object, a number, `true`/`false`. An empty field is dropped.
  A value that does not parse is a `CancelError` naming the field and the
  expected format. Read the type from a nullable form too: CircleCI declares
  optional parameters as `"type": ["null", "integer"]`. Map `integer` to the
  `number` inspector type and add the format to the field's tooltip.
- **`isError` fails the message** instead of sending the error text on `out`
  as if it were a result: a `CancelError` with the tool's text. A rate limit
  (`429` / "rate limit" in the text) is a plain `Error`, so the engine retries
  it.

### auth.js

- **`validate` calls the MCP endpoint** (an `initialize` POST, see Auth item 2)
  and on 401/403 shows the vendor's own reason (`err.response.data.error.message`
  or the vendor's field).
- **Never rethrow the HTTP client's error.** The axios error from
  `context.httpRequest` holds the request in `err.config`, with the
  `Authorization` header — the key is in `err.toJSON()` and `util.inspect(err)`.
  Throw a new `Error` with the status and the vendor's reason, or the network
  `err.code`.

### What the validator checks

`appmixer connector validate` rule `mcp-remote-standards` (Appmixer-ai/appmixer-cli#502)
runs on every module whose own `.js` files use the Streamable HTTP or SSE
client transport: a request `timeout:` in the client code, the Tools selection
read in `MCPServer`'s `callTool` branch (when `MCPServer` offers one; the
generic `streamable_http_mcp` does not), `isError` read in `CallTool`, no caught
error rethrown as is in `auth.js` (failures), and an `MCPServer` response
status other than 200 (warning). The other rules here are checked by the
review-connector skill.

## Auth

1. **An own service** `appmixer:mcpservers:<module>`, also when the vendor has
   a main connector whose credential the remote server would accept. A bundle
   cannot depend on another connector's service (Appmixer-ai/appmixer-components#3175,
   `teamwork_mcp` 2.0.0 moved to its own OAuth). When the module already has a
   service, keep its name and field names so existing accounts keep working.
2. **The credential the remote server documents for server-to-server use**: an
   API key or token in a header (`Authorization: Bearer …` or the vendor's
   header). `validate` sends `initialize` (or `tools/list`) to the MCP URL, so a
   credential the MCP server rejects fails at connect time — not at the first
   tool call. GitLab, for example, rejects legacy PATs on its MCP server while
   its REST API accepts them. Always try `validate` with a wrong key: some
   servers answer `initialize` and `tools/list` for any key (Firecrawl's keyless
   mode) — then validate against a vendor REST endpoint that needs the key, or,
   when there is none, call one cheap read-only tool (Google Maps rejects a
   wrong key only at `tools/call`).
3. **OAuth-only remote servers.** If the vendor lets you pre-register an OAuth
   app, write a normal `oauth2` auth.js against the vendor's authorization server
   (the protected-resource metadata at `/.well-known/oauth-protected-resource`
   names it). If the server has no app you can pre-register — the client is
   obtained by **CIMD** (a client metadata document) or **dynamic client
   registration** — the pattern is a module-level plugin (public CIMD document,
   discovery, one registration stored in the plugin's service state) plus an
   `oauth2` auth.js with PKCE. It depends on two engine changes
   (Appmixer-ai/appmixer-core#5249) and has no released reference connector yet:
   until it has one, stop and raise it instead of inventing a variant. In
   particular, a PKCE verifier derived from the ticket is not acceptable for a
   client without a secret — the ticket is public.
4. **Never put a credential in the URL**, even where the vendor still accepts it
   (Firecrawl once documented `/{API_KEY}/v2/mcp`): URLs end up in logs.

## Rewriting an existing stdio connector

A rewrite to the remote server is a **major** `bundle.json` bump with a
`BREAKING:` changelog entry that names what changes for the user:

- **Tool names and arguments.** They come from the vendor now. Agent flows
  mostly survive (tools are listed at run time), but the `MCPServer` **Tools**
  selection and every `CallTool` store tool names — list the removed and renamed
  tools.
- **Account.** Keep the module's own service name and auth field names whenever
  the remote server takes the same credential, so existing accounts keep
  working. When the credential changes (another key type, a new field), or the
  module moves off another connector's service to its own (Auth item 1), say
  that users reconnect once.
- **Removed options** (a self-hosted base URL the remote server no longer
  supports, a concurrency setting, …).

Keep the directory and component names — renaming them breaks every saved flow.

## Testing

- **Unit tests** (`test/mcpservers/<vendor>-call-tool.test.js`, SDK stubbed through
  `Module._load`): CallTool type conversion and one connection per call
  (`connect` and `close` once), the request `timeout`, `isError` →
  `CancelError` and 429 → retryable `Error`, a 401 → `CancelError`;
  `MCPServer` refusing an unselected tool without contacting the server and
  answering a failure with 200 + text; `validate` throwing an error that does
  not hold the key (no `config`).
- **E2E flow** (`artifacts/test-flows/`): `ListTools` against the live server
  with a real account — the tool list is the vendor's, so check the names the
  description relies on; `CallTool` with one read-only tool, and one tool with
  an array or number parameter typed as text; `MCPServer` through its own
  webhook as the agent calls it (`?action=listTools`, `?action=callTool`), with
  **Tools** limited and a `callTool` for a tool outside the selection asserted
  as refused. The caller is `appmixer.utils.http.Post`; its URL is its own
  `g_webhookUrl` with its component id replaced (`g_replace`) by the
  `MCPServer`'s, so the flow survives import to another instance.
- **The slowest tool** once, live: it must finish within `REQUEST_TIMEOUT_MS`.
- **An agent flow** with `MCPServer` on the `tools` port, as in
  `18-ai-agents.md`.
- **A wrong credential**: `validate` rejects it with the vendor's message.
