# Behind agentgateway

Serve mcp-kb through [agentgateway][] with one kb per scope, or with kb as one target of a
multiplexed backend beside the [MCP][] server its skills are for. The gateway behavior below was
checked against agentgateway 1.6.0. For flags and probes read [Deployment](Deployment), and for
scopes read [Scoping](Scoping).

## One backend, two targets

This backend joins Penpot's MCP server and a kb scoped to Penpot's skills:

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

Apply the scope at the gateway with the standard Gateway API filter on the `HTTPRoute` rule, so
the client config carries no scope of its own:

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

kb reads `Kb-Library`, `Kb-Category`, `Kb-Tag` and `Kb-Resource-Prefix`, or the matching query
parameters, and a header beats the parameter. The prefix must equal `<target>+` for the kb target's
name, which is `kb+` here. Pin routes under the `Kb-` names: a pin set under one of the older names
doesn't hold against a client that sends the `Kb-` one.
[Parameters and headers](Parameters-and-Headers) lists every name, old and new.

## Why the links resolve

With more than one target, the gateway rewrites every resource URI to `<target>+<uri>`, and it
refuses a read of a URI without a known `<target>+` prefix ("invalid resource URI"), whatever
`prefixMode` is. It doesn't touch text. So with `Kb-Resource-Prefix` set, kb writes its addresses in
its instructions, indexes and hints in the gateway's form, and the gateway strips the prefix before
it forwards a read. From agentgateway 1.8, a skill address is written `skill://kb/penpot/…` and
the other kinds keep the prefix in front (`kb+prompt://…`). Before 1.8 a skill was
`kb+skill://penpot/…`, and kb still reads that form. Skills stay resources, so you don't need tools
mode (`Kb-Resources: off`).

## Tool names

Under the default `prefixMode: Conditional`, tool and prompt names get a `<target>_` prefix once
there is more than one target. `Never` keeps plain names and routes by looking the name up, so the
names must be unique across targets, and the gateway refuses to start on a clash. Penpot's tools
(`high_level_overview`, `penpot_api_info`, `execute_code`, `export_shape`) and kb's prompts and
mirror tools (`list_resources`, `read_resource`) don't clash. In resources mode kb's footer names
no tool. A client that opts into tools mode (`Kb-Resources: off`) is told to use `read_resource`,
which `Conditional` would rename `kb_read_resource`.

## How the instructions arrive

The gateway answers with its own instructions: a preamble, then each target's instructions under a
`[<target>]` heading. A backend with one target passes the server's own instructions through
unchanged. The v1.6 Kubernetes CRD has no field for the preamble. With the prefix above, the kb
part looks like this:

```text
This server is a gateway to a set of mcp servers. It is responsible for routing requests to the correct server and aggregating the results.

[penpot]
<penpot's own instructions>

[kb]
Penpot design tooling.
Start at penpot-router. Call high_level_overview before any Penpot write.
Skills (skill://kb/penpot/_index.md): penpot-anti-slop, penpot-audit-accessibility, …, penpot-router

Read a listed skill at skill://kb/<library>/<path>/SKILL.md; read its _manifest in place of SKILL.md for the other files it ships.
```

The merged text shares [Claude Code][]'s 4,096-character budget for server instructions.

## Gateway facts that bite

| Fact | What to do |
|---|---|
| The gateway forwards the caller's `Host` (`mcp.example.com`), not the Service name | A server with a DNS-rebinding Host allowlist answers 403. Allow the public host |
| MCP calls time out at 10 s | Set `backend.http.requestTimeout` (for example `2m`) on the route or backend policy |
| `skills/list` and `skills/get` are refused with `unsupported method` ([agentgateway#3579](https://github.com/agentgateway/agentgateway/issues/3579)) | Skills still work through resources or tools |
| `agents/list` and `agents/get` are refused the same way, as an unknown method; [agentgateway#3579](https://github.com/agentgateway/agentgateway/issues/3579) tracks the Skills case | Connect an agents client to kb directly. Agents have no resource or tool form |
| `failureMode: FailClosed` (the default) fails the whole session when any target fails to initialize | `FailOpen` serves the healthy targets |
| The gateway strips a bearer once it has checked it | With kb's sign-in set, kb then refuses the call. Set `backend.auth.passthrough` on the route's policy so kb sees the bearer |

The gateway runs on [Kubernetes][], so the backend above is applied with `kubectl`.

---

See also: [Deployment](Deployment) for probes and flags, [Scoping](Scoping) for what a scope reaches,
[Parameters and headers](Parameters-and-Headers) for every header, [Tools](Tools) for the resource pair.

[agentgateway]: https://agentgateway.dev/
[Claude Code]: https://code.claude.com/docs/en/overview
[Kubernetes]: https://kubernetes.io/
[MCP]: https://modelcontextprotocol.io/
