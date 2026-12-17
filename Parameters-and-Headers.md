# Parameters and headers

Everything a client can set per connection, on the MCP URL or as an HTTP header. All of them are
optional. To connect a client, start at [Installing](Installing); to learn what a scope is for,
read [Scoping](Scoping).

## Every setting

Each setting has a query parameter for the [MCP][] URL and a `Kb-` header. The older names in the last
column still work.

| Parameter | Header | Older names | Does |
|---|---|---|---|
| `?library=<name>` | `Kb-Library` | `X-Skill-Library` | Limits the client to one library, by name |
| `?category=<name>` | `Kb-Category` | `X-Skill-Categories`, `?categories=` | Limits it to the libraries listing that category and the plugins declaring it |
| `?tag=a,b` | `Kb-Tag` | `X-Skill-Tags`, `?tags=` | Limits it to what carries all of those tags |
| `?resources=off` | `Kb-Resources` | `X-MCP-Resources` | Says the client can't read MCP resources, so `list_resources` and `read_resource` appear |
| `?listed=<what>` | `Kb-Listed` | `X-MCP-Listed` | What `resources/list` holds: `skills` (the default), `prompts`, `agents`, `rules` or `none` |
| `?via=<mode>` | `Kb-Via` | `X-MCP-Via` | Where the client gets its skills: `mcp` (the default), `extension` or `local` |
| `?max=<n>` | `Kb-Max` | `X-MCP-Max` | Lists at most n skills, 100 by default; `all` lists every one |
| `?show=<tools>` | `Kb-Show` | `X-MCP-Show` | Lists the tools it names, `read_resource` say, whatever `resources` says |
| `?prefix=kb+` | `Kb-Resource-Prefix` | `X-MCP-Resource-Prefix` | Writes every address in text in a gateway's form |
| `?client=<name>` | `Kb-Client` | `X-MCP-Client` | Names the client, for the defaults kb keeps per client |

## Which one wins

When a setting arrives more than one way, the first of these that has a value wins: the `Kb-`
header, the older header, the parameter, the older parameter. An empty value counts as not sent,
so `Kb-Category: ""` with `X-Skill-Categories: ops` scopes to `ops`. Header names match in any
case; parameter names match exactly.

A header beats the URL, so a setting pinned in a credential or a gateway route is one the caller
can't change by editing the URL. A pin set under an older header doesn't hold against a client
that sends the `Kb-` header, so set pins under the `Kb-` names.

Over stdio there is no URL and no header: nothing is narrowed and every MCP feature is assumed
present.

## Values

- `library` takes the first value only. A name that isn't a library fails every request, and
  the error lists the libraries there are.
- `category` can repeat, meaning any of them. A comma inside one value is refused, since a
  plugin has exactly one category.
- `tag`: a comma inside one value means all of, and a repeated parameter means any of.
  `?tag=oncall,runbooks&tag=lgtm` is (oncall and runbooks) or lgtm.
- `resources`: `off`, `false`, `0`, `no` or `none` shows the two tools; `on`, `true`, `1` or
  `yes` hides them. Any other value is ignored. With none, a client is taken to read resources,
  except [VS Code][], which kb recognises by its `clientInfo` and shows the two tools.
- `listed`: each skill's `SKILL.md` by default, or the prompt, agent or rule files instead, or
  none. A library's `_files.md` is listed under every choice.
- `via`: any value but `mcp`, `extension` or `local` means `mcp`. `skills/list` lists skills
  only under `extension`, and there `resources/list` holds none unless you also send `listed`.
  Under `local` the listings hold none of the plugins' skills, prompts or agents, though
  `rules/list` still lists the rules in scope. Every skill, prompt and agent still reads by its
  address.
- `max`: a whole number of 1 or more, or `all`. Any other value is ignored. A skill left out of
  the listing still reads, and its library's `_index.md` still names it.
- `prefix`: a letter, then letters, digits, `+`, `-` or `.`, ending in `+`. With `kb+`, a
  skill address in text is written `skill://kb/…` and the other kinds `kb+prompt://…`. An invalid
  prefix is ignored. [Behind agentgateway](Agentgateway) is where you need it.
- `client`: `vscode` gets the two tools, as if it had sent `resources=off`. A client that names
  itself anything else is not treated as VS Code, whatever its `clientInfo` says.

---

See also: [Scoping](Scoping) · [Installing](Installing) · [Tools](Tools) · [Behind agentgateway](Agentgateway)

[MCP]: https://modelcontextprotocol.io/
[VS Code]: https://code.visualstudio.com/
