# Behind agentgateway

How to serve kb through [agentgateway](https://agentgateway.dev) (checked against
v1.6.0): one kb per scope, or kb as one target of a multiplexed backend beside
the server its skills are for. For flags and probes see [Deployment](Deployment);
for scopes see [Scoping](Scoping).

## One backend, two targets

A backend of Penpot's MCP server plus kb scoped to Penpot's skills:

```yaml
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayBackend
metadata:
  name: penpot-kit
spec:
  mcp:
    prefixMode: Never        # plain tool names; they must be unique across targets
    failureMode: FailOpen    # one dead target doesn't take the bundle down
    targets:
    - name: penpot
      static:
        backendRef:
          name: penpot-mcp
        port: 4401
        protocol: StreamableHTTP
    - name: kb
      static:
        backendRef:
          name: mcp-kb
        port: 8000
        protocol: StreamableHTTP
```

Scope kb at the gateway with the standard Gateway API filter on the
`HTTPRoute` rule, so the client config carries no scope of its own:

```yaml
filters:
- type: RequestHeaderModifier
  requestHeaderModifier:
    set:
    - name: Kb-Library
      value: penpot
    - name: Kb-Resource-Prefix
      value: kb+
```

kb reads `Kb-Library`, `Kb-Category`, `Kb-Tag`, `Kb-Resource-Prefix` or the
matching query parameters; a header beats the parameter. The old names
(`X-Skill-Library`, `X-Skill-Categories`, `X-Skill-Tags`, `X-MCP-Resource-Prefix`)
still work, but a pin set under an old name does not hold against a client that
sends the `Kb-` name, so set route pins under the `Kb-` names. The prefix must equal `<target>+` for the kb target's name (`kb+`
here).

## Why the links resolve

With more than one target the gateway rewrites every resource URI to
`<target>+<uri>` (`skill://penpot/x` becomes `kb+skill://penpot/x`) and refuses
a read of a URI without a known `<target>+` prefix ("invalid resource URI"),
whatever `prefixMode` is. It does not touch text, so with `Kb-Resource-Prefix`
kb writes `kb+skill://…` in its instructions, indexes and hints, and the gateway
strips `kb+` before it forwards a read. The client sees
`kb+skill://penpot/penpot-router/SKILL.md`, the library kept. Skills stay
resources; tools mode (`X-MCP-Resources: off`) is no longer needed.

## Tool names

Under the default `prefixMode: Conditional`, tool and prompt names get a
`<target>_` prefix once there is more than one target. `Never` keeps plain names
and routes by looking the name up, so names must be unique across targets (the
gateway refuses to start on a clash). Penpot's tools (`high_level_overview`,
`penpot_api_info`, `execute_code`, `export_shape`) and kb's prompts and mirror
tools (`list_resources`, `read_resource`) do not clash. In resources mode kb's
footer names no tool; a client that opts into tools mode (`X-MCP-Resources: off`)
is told to use `read_resource`, which `Conditional` would rename `kb_read_resource`.

## How the instructions arrive

The gateway answers with its own instructions: a preamble, then each target's
instructions under a `[<target>]` heading. A backend with one target passes the
server's own instructions through unchanged. The v1.6 Kubernetes CRD has no field
for the preamble.

```
This server is a gateway to a set of mcp servers. It is responsible for routing requests to the correct server and aggregating the results.

[penpot]
<penpot's own instructions>

[kb]
Penpot design tooling.
Start at penpot-router. Call high_level_overview before any Penpot write.
Skills (kb+skill://penpot/_index.md): penpot-anti-slop, penpot-audit-accessibility, …, penpot-router

Read a listed skill at kb+skill://<library>/<path>/SKILL.md; read its _manifest in place of SKILL.md for the other files it ships.
```

The merged text shares Claude Code's 4,096-character budget for server
instructions.

## Gateway facts that bite

| Fact | What to do |
|---|---|
| The gateway forwards the caller's `Host` (`mcp.example.com`), not the Service name | A server with a DNS-rebinding Host allowlist answers 403; allow the public host |
| MCP calls time out at 10 s | Set `backend.http.requestTimeout` (for example `2m`) on the route or backend policy |
| `skills/list` and `skills/get` are refused with `unsupported method` ([agentgateway#3579](https://github.com/agentgateway/agentgateway/issues/3579)) | Skills still work through resources or tools |
| `agents/list` and `agents/get` are refused the same way, as an unknown method; [agentgateway#3579](https://github.com/agentgateway/agentgateway/issues/3579) tracks the Skills case | Connect an agents client to kb directly; agents have no resource or tool form |
| `failureMode: FailClosed` (the default) fails the whole session when any target fails to initialize | `FailOpen` serves the healthy targets |

---

[Home](Home) · [Deployment](Deployment) · [Scoping](Scoping) · [Tools](Tools)
